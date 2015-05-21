# Few examples
Please find below few examples of the output of json-diff lib.

## Flat json example
Left JSON
```json
{
  "firstName": "Peter",
  "lastName": "Parker",
  "createdBy": "Stan Lee"
}
```
Right JSON
```json
{
  "firstName": "Peter",
  "lastName": "Quill",
  "species": "Human/Spartoi"
}
```
Output
```json
{
  "type": "OBJECT",
  "diff": [
    {
      "key": "createdBy",
      "value": "Stan Lee",
      "op": "ADD",
      "valueType": "SCALAR"
    },
    {
      "key": "firstName",
      "value": "Peter",
      "op": "NONE",
      "valueType": "SCALAR"
    },
    {
      "key": "lastName",
      "value": "Parker",
      "op": "ADD",
      "valueType": "SCALAR"
    },
    {
      "key": "lastName",
      "value": "Quill",
      "op": "REMOVE",
      "valueType": "SCALAR"
    },
    {
      "key": "species",
      "value": "Human/Spartoi",
      "op": "REMOVE",
      "valueType": "SCALAR"
    }
  ]
}
```