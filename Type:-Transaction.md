# Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| amount | [[MoneyAmount \|Type:-MoneyAmount]] | The amount. | no |
| otherParty | [[Account \|Type:-Account]] | The other account involved in this transaction. | no |
| reason | String | The reason. | yes |
| type | String | The type (e.g. 'transfer'). | yes |
| date | [[Date \|Type:-Date]] | The date. | no |
| isBooked | Bool | Whether the transaction is already booked or only expected. Default value is `true`. | yes |
| valueDate | [[Date \|Type:-Date]] | The value date. | yes |
| additionalInformation | Dictionary<String, String> | Storage for additional information. | yes |

## additionalInformation
This might be displayed to the user and should be in human-readable format.