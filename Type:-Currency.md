# Type: Currency

## Structure
A currency can be represented in 2 ways:
1. An [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217) String, if it is representable by it (mandatory)
2. The following structure, in the case it's not:

| Key | Type | Description | Optional |
| :---: | :---: | :---: | :---: |
| name | String | The name. | no |
| symbol | String | The symbol. | no |
| conversionRate | Double | The rate for the conversion. | yes |
| conversionBasis | [[Currency \|Type:-Currency]] | The basis for the conversion. | yes |