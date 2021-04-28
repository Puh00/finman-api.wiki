# API Documention

- The code snippets shows how to send requests to the api with **axios**
  - Functions in code snippets are explained in the same order below
- Whitespaces in a string must be replaced with "%20" (If sent as a **PathVariable**)
  - i.e [itemName](https://github.com/Puh00/finman-api/wiki/_new#products) in ```deleteProduct(...)```  and [oldName](https://github.com/Puh00/finman-api/wiki/_new#products) in ```updateProduct(...)```

```java
String item_name_1 = "Gustav Adolf"   // invalid
String item_name_2 = "Gustav%20Adolf" // valid
```

# Table of Contents
- [Invoices](https://github.com/Puh00/finman-api/wiki/API-Documentation#invoices)
  - [POST](https://github.com/Puh00/finman-api/wiki/API-Documentation#post)
- [Products](https://github.com/Puh00/finman-api/wiki/API-Documentation#products)
  - [POST](https://github.com/Puh00/finman-api/wiki/API-Documentation#post-1)
  - [GET](https://github.com/Puh00/finman-api/wiki/API-Documentation#get)
  - [PUT](https://github.com/Puh00/finman-api/wiki/API-Documentation#put)
  - [DELETE](https://github.com/Puh00/finman-api/wiki/API-Documentation#delete)

# Invoices

```javascript
import axios from "axios";

const INVOICE_API_BASE_URL = "https://finman-api.herokuapp.com/api/invoices/";

class InvoiceService {
  createInvoice(invoice) {
    return axios.post(INVOICE_API_BASE_URL, invoice);
  }
}
export default new InvoiceService();
```

## POST

Creates a new invoice, along with its items

### HTTP Status responses

- CREATED (201)
  - if an invoice was created successfully
- BAD_REQUEST (400)
  - See details in the error message

### Example request body

```json
{
  "ocr": "426523684",
  "invoiceDate": "2021-04-16",
  "expiryDate": "2021-04-25",
  "bankgiro": "",
  "seller": 3,
  "buyer": 2,
  "items": [
    {
      "owner": 1,
      "name": "Booba Tea",
      "price": 25,
      "amount": 3
    },
    {
      "owner": 1,
      "name": "Hot Dog",
      "price": 45,
      "amount": 5
    }
  ]
}
```

# Products

```javascript
import axios from "axios";

const PRODUCT_API_BASE_URL = "https://finman-api.herokuapp.com/api/products/";

class ProductService {
  createProduct(product) {
    return axios.post(PRODUCT_API_BASE_URL, product);
  }

  getProducts(ownerId) {
    return axios.get(PRODUCT_API_BASE_URL + ownerId);
  }

  updateProduct(oldName, product) {
    return axios.put(PRODUCT_API_BASE_URL + product.owner + "/" + oldName, product);
  }

  deleteProduct(ownerId, itemName) {
    return axios.delete(PRODUCT_API_BASE_URL + ownerId + "/" + itemName);
  }
}
export default new ProductService();
```

## POST

Creates a product for the specified account

### HTTP Status responses

- CREATED (201)
  - If a product was created successfully
- BAD_REQUEST (400)
  - See details in the error message

### Example request body

```json
{
  "owner": 3,
  "name": "Eggs",
  "price": 32
}
```

## GET

Retrieves all of the products belonging to the specified account

### PathVariables

- {ownerId} =: the id of the account

### HTTP Status responses

- FOUND (302)
  - If the account had some items
- NOT_FOUND (404)
  - If the account has no items
- BAD_REQUEST (400)
  - See details in the error message

### Example **_response_** body

```json
[
  {
    "owner": 1,
    "name": "Booba Tea",
    "price": 25,
    "amount": 0
  },
  {
    "owner": 1,
    "name": "Hot dog",
    "price": 45,
    "amount": 0
  }
]
```

## PUT

Updates a product

### PathVariables

- {product.owner} =: the id of the account
- {oldName}       =: the previous name of the product

### Example request body

```json
{
  "owner": 3,
  "name": "Eggs",
  "price": 32
}
```

### HTTP Status responses

- NO_CONTENT (204)
  - If a product was successfully updated
- NOT_FOUND (404)
  - If the product doesn't exist
- BAD_REQUEST (400)
  - See details in the error message

## DELETE

Deletes a product

### PathVariables

- {ownerId}  =: the id of the account
- {itemName} =: the name of the product

### HTTP Status responses

- NO_CONTENT (204)
  - If a product was successfully deleted
- NOT_FOUND (404)
  - If the product doesn't exist
- BAD_REQUEST (400)
  - See details in the error message
