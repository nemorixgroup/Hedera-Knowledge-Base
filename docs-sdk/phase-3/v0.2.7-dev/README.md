# v0.2.7-dev: Custom Fees 

Status: ✅  Done  

## Summary

Phase 3 continues with custom fees: the fees a Hedera Token Service (HTS)
token charges on every transfer. A token can now be created with fixed,
fractional and royalty fees, and the fee schedule can be replaced or
cleared later with a new transaction.

The feature is verified live on Hedera testnet: a token with a 1%
fractional fee and a 1 HBAR fixed fee charged the expected amounts, and
the schedule was read back, replaced and cleared.

## Files Added / Modified

### Added

- `lib/src/models/custom_fee.dart`: `CustomFee` (sealed),
  `CustomFixedFee`, `CustomFractionalFee`, `CustomRoyaltyFee` and
  `FeeAssessmentMethod`
- `lib/src/transactions/tokens/token_fee_schedule_update_transaction.dart`:
  `TokenFeeScheduleUpdateTransaction`
- `example/phase3/token_custom_fees_example.dart`: end-to-end testnet
  example
- `test/unit/models/custom_fee_test.dart`
- `test/unit/transactions/tokens/token_create_custom_fees_test.dart`
- `test/unit/transactions/tokens/token_fee_schedule_update_transaction_test.dart`

### Modified

- `lib/src/transactions/tokens/token_create_transaction.dart`:
  `setCustomFees()`, `addCustomFee()`, `customFees`, and documentation
  of the signing and cost requirements
- `lib/src/core/hedera_status_code.dart`: 8 new constants
- `lib/hedera_flutter_sdk.dart`: exports for the two new files
- `test/unit/core/hedera_status_code_test.dart`: new constants
- `example/hedera_flutter_sdk_example.dart`: wiring of the new example
- `pubspec.yaml`, `CHANGELOG.md`, `README.md`

## Official References

- Custom token fees:
  https://docs.hedera.com/hedera/sdks-and-apis/sdks/token-service/custom-token-fees
- Update a fee schedule:
  https://docs.hedera.com/hedera/sdks-and-apis/sdks/token-service/update-a-fee-schedule
- Create a token:
  https://docs.hedera.com/hedera/sdks-and-apis/sdks/token-service/define-a-token
- HIP-18, Custom Hedera Token Service Fees:
  https://hips.hedera.com/HIP/hip-18
- HIP-573, exempting fee collectors: https://hips.hedera.com/hip/hip-573
- TokenFeeScheduleUpdate protobuf:
  https://docs.hedera.com/reference/protobuf/token/tokenfeescheduleupdate
- `token_fee_schedule_update.proto`:
  https://github.com/hashgraph/hedera-protobufs/blob/main/services/token_fee_schedule_update.proto
- `custom_fees.proto` (package `@hashgraph/proto` 2.25.0):
  https://cdn.jsdelivr.net/npm/@hashgraph/proto@2.25.0/src/proto/services_custom_fees.proto
- Network responses: https://docs.hedera.com/reference/network-responses
- Fees: https://docs.hedera.com/networks/fees

## Key Decisions

### 1. A sealed class with three subclasses, and setters that return their own type

`CustomFee` is a sealed class; `CustomFixedFee`, `CustomFractionalFee` and
`CustomRoyaltyFee` extend it. Each subclass defines its own setters, so a
chain like `CustomFractionalFee().setFeeCollectorAccountId(...).setNumerator(1)`
keeps its type without generics. A `switch` over a `CustomFee` is
exhaustive. The three kinds are the ones HTS defines: fixed, fractional
and royalty.

### 2. Names that do not collide with the Mirror Node read models

The fees you set are `CustomFixedFee`, `CustomFractionalFee` and
`CustomRoyaltyFee`; the fees you read back are `MirrorNodeFixedFee`,
`MirrorNodeFractionalFee` and `MirrorNodeRoyaltyFee` (v0.2.6-dev). The
generated protobuf classes `CustomFee`, `FixedFee`, `FractionalFee` and
`RoyaltyFee` are always imported with a prefix so the public names stay
free.

### 3. Fixed fee: HBAR by default, a token when a denomination is set

If no denominating token is set the fee is charged in HBAR.
`setHbarAmount(Hbar)` stores tinybars and clears any denominating token.
The sender pays a fixed fee. It applies to fungible and non-fungible
tokens, and an NFT cannot be its denomination. Source: HTS custom token
fees documentation.

### 4. Fractional fee: the receiver pays by default

`FeeAssessmentMethod.receiverPays` is the default (`net_of_transfers`
false): the fee is deducted from what arrives. `senderPays` maps to
`net_of_transfers` true. A maximum of 0 means no maximum. Fractional fees
apply only to fungible tokens. Source: HTS custom token fees
documentation and `custom_fees.proto`.

### 5. Royalty fee: the fallback fee carries no collector

The protobuf `FixedFee` used as a royalty fallback has only an amount and
a denominating token, so `CustomFixedFee.toFixedFeeProto()` validates the
amount alone and the royalty collector receives the fallback. A royalty
fee applies to NFTs only and needs one `CryptoTransfer` signed by both
parties. Source: `custom_fees.proto` and the generated Dart code.

### 6. What is validated locally and what is left to the network

Locally (`ArgumentError`): the fee collector, the amount, the numerator
and the denominator are required; the denominator cannot be zero; no
value can be negative. Left to the network, which answers with a status:
the limit of 10 fees, fractional fees on a non-fungible token, royalty
fees on a fungible token, a maximum below the minimum and zero amounts.
The reason is that the network is the authority on those rules and a
local copy could drift from it.

### 7. `all_collectors_are_exempt` is field 5

The text of the HIP-18 proposal numbers a field 4 twice. The generated
Dart code, read from the repository, uses 5 for
`all_collectors_are_exempt` and 4 for `royalty_fee`, and the SDK follows
the generated code.

### 8. The fee schedule update replaces the list

`TokenFeeScheduleUpdateTransaction` replaces the whole schedule; it does
not merge. An empty list is valid and clears it. Clearing a schedule that
is already empty answers `CUSTOM_SCHEDULE_ALREADY_HAS_NO_FEES`. Without a
fee schedule key the answer is `TOKEN_HAS_NO_FEE_SCHEDULE_KEY`, and an
update signed with another key answers `INVALID_SIGNATURE`. It needs the
fee schedule key and the fee payer to sign. Source: update a fee schedule
documentation and the protobuf reference.

### 9. At token creation the fee collector must sign (found live)

The official signing list for `TokenCreate` names only the treasury, the
admin key (if set) and the fee payer. Creating a token with custom fees
signed that way answered `INVALID_SIGNATURE` on testnet. Adding the
signature of the fee collector account made the same transaction succeed;
Hedera's own tutorial on exempting accounts from custom fees also says to
sign the `TokenCreate` with every fee collector. The SDK documents this
in `TokenCreateTransaction`. The later fee schedule update did not need
the collector's signature.

### 10. Creating a token with custom fees costs about twice as much

The official fee table lists TokenCreate at USD 1.00 and TokenCreate with
custom fees at USD 2.00. With a maximum transaction fee of 30 HBAR the
network answered `INSUFFICIENT_TX_FEE` (code 9, not a balance problem);
the example uses 60 HBAR as the cap. The cap is not the price: only the
real fee is charged. Source: Hedera fees table and the network responses
reference.

### 11. A collector of a fee in the new token is associated automatically

Live on testnet, associating the fee collector with the token right after
creation answered `TOKEN_ALREADY_ASSOCIATED_TO_ACCOUNT`: the network had
already associated it, because the fractional fee is charged in the same
token. A collector of a fee charged in another token must be associated
with that token first. The second statement comes from Hedera's own NFT
fee tutorial, which shows `TOKEN_NOT_ASSOCIATED_TO_FEE_COLLECTOR`; it was
not exercised live in this version.

### 12. New status codes and a guard test

Eight named constants were added: `fractionDividesByZero` (230),
`customFeesListTooLong` (232), `invalidCustomFeeCollector` (233),
`customFeeMustBePositive` (239), `tokenHasNoFeeScheduleKey` (240),
`customScheduleAlreadyHasNoFees` (244),
`customFractionalFeeOnlyAllowedForFungibleCommon` (246) and
`customRoyaltyFeeOnlyAllowedForNonFungibleUnique` (261). The existing
test that compares every named constant with the generated
`ResponseCodeEnum` covers them, so a wrong number or name fails the
tests. Any other code still resolves through `fromCode()`.

## Verified

Live on Hedera testnet (`example/phase3/token_custom_fees_example.dart`):

| Check | Result |
|:------|:-------|
| Token created with a fee schedule key, a 1% fractional fee (minimum 1, maximum 100, receiver pays) and a fixed fee of 1 HBAR | Success, collector signature required |
| Treasury sends 20.00 tokens to Alice | No fees (the treasury is exempt) |
| Alice sends 10.00 tokens to Bob | Bob received 9.90; the collector earned 0.10 tokens and 1 HBAR; Alice kept 10.00 |
| Fee schedule read with `MirrorNodeTokenInfoQuery` | One fixed fee and one fractional fee, as set |
| Schedule replaced with a fixed fee of 2 HBAR | Success; the fractional fee disappeared |
| Update signed without the fee schedule key | `INVALID_SIGNATURE` |
| Schedule cleared with an empty list | Success |
| Schedule cleared again | `CUSTOM_SCHEDULE_ALREADY_HAS_NO_FEES` |

The successful update also confirms that `tokenFeeScheduleUpdate` is
field 45 of `TransactionBody` in the generated code. The Mirror Node
reflected each change about 2 seconds after consensus.

## Tests

- 120 new unit tests; 1070 passing in total, with 4 integration tests
  skipped when no credentials are set
- `custom_fee_test.dart`: defaults, setters, validation and protobuf
  encoding of the three fee classes, and an exhaustive `switch`
- `token_create_custom_fees_test.dart`: the setters, the unmodifiable
  list, encoding of fixed, fractional and royalty fees, the fee schedule
  key, and validation errors through `toBytes()` and `buildBody()`
- `token_fee_schedule_update_transaction_test.dart`: defaults, setters,
  validation, an empty list, encoding, `tokenFeeScheduleUpdate` routing
  and signing
- `hedera_status_code_test.dart`: the eight new codes, including the
  check against `ResponseCodeEnum`

## Out of Scope for v0.2.7-dev

- Assessed custom fees in `TransactionRecord`
- Live verification of royalty fees, of fees charged in another token,
  of `senderPays` and of exempt collectors
- Reorganization of the token transaction classes (v0.2.8-dev)
- Consensus query execution (v0.3.0-dev)

## Related

- Previous version: [v0.2.6-dev](https://github.com/nemorixgroup/Hedera-Knowledge-Base/blob/main/docs-sdk/phase-3/v0.2.6-dev/README.md)
