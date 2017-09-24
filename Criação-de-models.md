**Propriedade "id"**

Por default, o Loopback adiciona uma propriedade "id" a todo model herdado da classe "PersistedModel". Para desabilitar este recurso é necessário:

* Setar a propriedade "idInjection" para "false";

* Na propriedade que irá substituir o "id", adicione a propriedade "id" = "true.



```json

{
  "name": "country",
  "plural": "countries",
  "base": "PersistedModel",
  "idInjection": false,
  "options": {
    "validateUpsert": true
  },
  "properties": {
    "id_country": {
      "type": "number",
      "required": true,
      "id": true
    },
    "desc_country": {
      "type": "string",
      "required": true
    }
  },
  "validations": [],
  "relations": {},
  "acls": [],
  "methods": {}
}
```
