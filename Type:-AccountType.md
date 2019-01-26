The AccountType is a `String`. It indicates the type of an [[Account |Type:-Account]].

# Types
The key value pairs of the types are added to the `details` of the containing Account.

## Generic
A type that has no parameters but the name of the account.

| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| name | String | The name. | no |

## IBAN
| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| iban | [[IBAN \|Type:-IBAN]] | The IBAN. | no |
| bic | [[BIC \|Type:-BIC]] | The BIC. | yes |