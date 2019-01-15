# Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| account | [[Account \|Type:-Account]] | The account. | no |
| balance | [[MoneyAmount \|Type:-MoneyAmount]] | The current balance. | yes |
| overdraftFacility | [[MoneyAmount \|Type:-MoneyAmount]] | The overdraft facility. | yes |
| notedSales | [[MoneyAmount \|Type:-MoneyAmount]] | The noted sales. | yes |
| availableAmount | [[MoneyAmount \|Type:-MoneyAmount]] | The amount currently available. | yes |
| transactions | [[MoneyAmount \|Type:-MoneyAmount]] | The amount currently available. | yes |

## transactions
This might not be all transactions. Do not completely overwrite already fetched transactions with this.