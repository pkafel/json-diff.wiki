## Flat JSON example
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

## JSON with array example
Left JSON
```json
{
  "nickName": "Spiderman",
  "abilities": [
    "superhuman strength",
    "superhuman agility",
    "ability to cling to most surfaces"
    ]
}
```
Right JSON
```json
{
  "nickName": "Star Lord",
  "abilities": [
    "superhuman strength",
    "master strategist",
    "problem solver"
    ]
}
```
Output
```json
{
  "type": "OBJECT",
  "diff": [
    {
      "key": "abilities",
      "value": [
        {
          "key": null,
          "value": "superhuman strength",
          "op": "NONE",
          "valueType": "SCALAR"
        },
        {
          "key": null,
          "value": "superhuman agility",
          "op": "ADD",
          "valueType": "SCALAR"
        },
        {
          "key": null,
          "value": "master strategist",
          "op": "REMOVE",
          "valueType": "SCALAR"
        },
        {
          "key": null,
          "value": "ability to cling to most surfaces",
          "op": "ADD",
          "valueType": "SCALAR"
        },
        {
          "key": null,
          "value": "problem solver",
          "op": "REMOVE",
          "valueType": "SCALAR"
        }
      ],
      "op": "NONE",
      "valueType": "ARRAY"
    },
    {
      "key": "nickName",
      "value": "Spiderman",
      "op": "ADD",
      "valueType": "SCALAR"
    },
    {
      "key": "nickName",
      "value": "Star Lord",
      "op": "REMOVE",
      "valueType": "SCALAR"
    }
  ]
}
```