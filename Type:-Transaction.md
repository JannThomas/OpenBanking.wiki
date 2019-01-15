# Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| amount | [[MoneyAmount \|Type:-MoneyAmount]] | The amount. | no |
| otherParty | [[Account \|Type:-Account]] | The other account involved in this transaction. | no |
| reason | String | The reason of the transaction. | yes |
| date | [[Date \|Type:-Date]] | The date of the transaction. | yes |
| valueDate | [[Date \|Type:-Date]] | The value date of the transaction. | yes |
| additionalInformation | Dictionary<String, String> | Storage for additional information. | yes |