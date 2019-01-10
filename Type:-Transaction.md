# Type: Transaction

## Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| amount | MoneyAmount | The amount. | no |
| type | TransactionType | The type of the transaction. | yes |
| otherParty | RemoteAccount | The other account involved in this transaction. | yes |
| date | Date | The date of the transaction. | yes |
| valueDate | Date | The value date of the transaction. | yes |
| reference | String | The reference identifier. | yes |
| reason | String | The reason. | yes |