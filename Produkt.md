## Produkt
Krótki opis

```json
  {
    "UUID": "469777b5-01ec-46a5-a207-d49602b58ddb",
    "name": "Marchewka",
    "description": "Piękna marchewka, a jaka pyszna",
    "owner": "0ff957a2-b6a7-48bc-bb5a-b9bd9a3aca26",
    "photoUrl": "/products/marchew.png",
    "categories": [
       "fc621116-2ccd-41fa-8dc7-34c44a039d02"
     ],
    "quantityUnit": "szt"
  }
```

### Validation
* **UUID** - generowane przez Firebase ID
* **name** - niepuste string
* **owner** - identyfikator konta, właściciela produktu
* **description** - nullable, string
* **photoUrl** - nullable, path do storage
* **categories** - tablica zawierająca **doc id** kategorii
* **quantityUnit** - niepusty string




