# Type: Transaction

## Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| amount | MoneyAmount | The amount. | no |
| otherParty | Account | The other account involved in this transaction. | no |
| date | Date | The date of the transaction. | yes |
| valueDate | Date | The value date of the transaction. | yes |
| reference | String | The reference identifier. | yes |
| reason | String | The reason. | yes |