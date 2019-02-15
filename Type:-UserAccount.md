# Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| account | [[Account \|Type:-Account]] | The account. | no |
| currency | [[Currency \|Type:-Currency]] | The currency. | no |
| balance | [[MoneyAmount \|Type:-MoneyAmount]] | The current balance. | yes |
| notedSales | [[MoneyAmount \|Type:-MoneyAmount]] | The noted sales. | yes |
| overdraftFacility | [[MoneyAmount \|Type:-MoneyAmount]] | The overdraft facility. | yes |
| availableAmount | [[MoneyAmount \|Type:-MoneyAmount]] | The amount currently available. | yes |
| transactions | Array<[[Transaction \|Type:-Transaction]]> | The transactions. | yes |
| supportedActions | Array<[[Action \|Type:-Action]]> | The supported actions. | yes |

## transactions
This might not be all transactions. Do not completely overwrite already fetched transactions with this.