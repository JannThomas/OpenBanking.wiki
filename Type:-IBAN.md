# Type: IBAN

## Structure
An IBAN is a `String`. It consists of up to 34 alphanumeric characters:
* [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) (2 letters)
* check digits (2 digits)
* Basic Bank Account Number (BBAN) (up to 30 alphanumeric characters)

The String representing it does not contain spaces or any other characters that are not part of it's explicit structure.