# Type: Account

## Structure
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| name | String | The name. | yes |
| iban | IBAN | The IBAN. | yes |
| bic | BIC | The BIC. | yes |
| balance | MoneyAmount | The current balance. | yes |
| overdraftFacility | MoneyAmount | The overdraft facility. | yes |
| notedSales | MoneyAmount | The noted sales. | yes |
| availableAmount | MoneyAmount | The amount currently available. | yes |