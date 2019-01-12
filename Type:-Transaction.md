# Type: Transaction

## Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| amount | [[MoneyAmount \|Type:-MoneyAmount]] | The amount. | no |
| otherParty | [[Account \|Type:-Account]] | The other account involved in this transaction. | no |
| date | Date | The date of the transaction. | yes |
| valueDate | Date | The value date of the transaction. | yes |
| additionalInformation | Dictionary<String, String> | Storage for additional information. | yes |