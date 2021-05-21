# Table of Contents
- [Send Invoice](<https://github.com/Puh00/finman-api/wiki/API-Documentation#send-invoice>)
  - [POST](https://github.com/Puh00/finman-api/wiki/API-Documentation#post)
- [Invoices](https://github.com/Puh00/finman-api/wiki/API-Documentation#invoices)
  - [POST](https://github.com/Puh00/finman-api/wiki/API-Documentation#post-1)
  - [GET](https://github.com/Puh00/finman-api/wiki/API-Documentation#get)
- [Customer](https://github.com/Puh00/finman-api/wiki/API-Documentation#customer)
  - [POST](https://github.com/Puh00/finman-api/wiki/API-Documentation#post-2)
  - [GET](https://github.com/Puh00/finman-api/wiki/API-Documentation#get-1)
- [Products](https://github.com/Puh00/finman-api/wiki/API-Documentation#products)
  - [POST](https://github.com/Puh00/finman-api/wiki/API-Documentation#post-3)
  - [GET](https://github.com/Puh00/finman-api/wiki/API-Documentation#get-2)
  - [PUT](https://github.com/Puh00/finman-api/wiki/API-Documentation#put)
  - [DELETE](https://github.com/Puh00/finman-api/wiki/API-Documentation#delete)

# Send Invoice

Endpoint: `BASE_URL/api/send-invoice`

## POST

Sends a PDF file to a given address.

### HTTP Status responses

- OK (200)
  - If the mail was successfully sent
- BAD_REQUEST (400)
  - If the mail failed to send

### Request body

The request body expects to be a form-data with two key-value pairs.

| Key  | Value                           |
|:----:|:-------------------------------:|
| file | The PDF file                    |
| to   | The address to send the mail to |

***
# Invoices

```javascript
import axios from "axios";

const INVOICE_API_BASE_URL = "https://finman-api.herokuapp.com/api/invoices/";

class InvoiceService {
  createInvoice(invoiceJson, pdfBlob, email) {
    let formData = new FormData();

    // Convert JSON to File
    const jsn = JSON.stringify(invoiceData);
    const blob = new Blob([jsn], { type: "application/json" });
    console.log("json size: " + blob.size);
    const invoiceFile = new File([blob], "file.json");

    // Append to form data
    formData.append("file", pdfBlob);
    formData.append("to", email);
    formData.append("invoice", invoiceFile);

    axios({
      url: INVOICE_API_BASE_URL,
      method: "POST",
      data: formData,
    }).then(
      (res) => {
        console.log("Success" + JSON.stringify(res));
      },
      (err) => {
        console.log("Failed" + JSON.stringify(err));
      }
    );
  }

  getInvoice(email) {
    return axios.get(INVOICE_API_BASE_URL + email);
  }
}

export default new InvoiceService();
```

## POST

Creates a new invoice and sends the PDF file to the specified mail address.

### HTTP Status responses

- CREATED (201)
  - If an invoice was created successfully
- BAD_REQUEST (400)
  - Many error can occur here so see the details in the error message

### Request body

The request body is expected to be a form-data with following key-value pairs:

| Key     | Value                                     |
|:-------:|:-----------------------------------------:|
| invoice | The JSON file containing the invoice JSON |
| file    | The PDF file                              |
| to      | The address to send the mail to           |


### The JSON schema

The minimum you need for the invoice JSON:

- The mail address of the account that creates this invoice.
- The invoice creation date and expiry date.
- The seller's mail address.
- The customer's info in a JSON object.
- The items in a JSON array.

```json
{
  "source": "berti@hotmail.se",
  "invoiceDate": "2021-04-16",
  "expiryDate": "2021-04-25",
  "seller": "finman@block.chain",
  "customer": {
    "name": "Alex",
    "address": "Noob Road 69",
    "zipCode": "42069",
    "city": "Gamer Town",
    "country": "Sweden",
    "telephone": "0760473396",
    "email": "appa@gmail.se"
  },
  "items": [
    {
      "name": "Mayonnaise",
      "price": 54,
      "amount": 2
    },
    {
      "name": "Premium Handcrafted Special Omega Deluxe Edition Lard",
      "price": 169,
      "amount": 2
    }
  ]
}

```

## GET

Given a account email, find all emails related to that account.

### PathVariables

- {source} =: the email of an account

### HTTP Status responses

- OK (200)
  - If found at least one invoice
- NOT_FOUND (404)
  - If the account has no invoice

### Example response body

The GET-method fetches both all sent invoices and all received invoices as it shows below.

```json
[
  {
    "source": "appa@gmail.se",
    "serialNumber": "8ada6be8-a81c-4275-9bec-514ba37c1d7d",
    "vat": 25,
    "ocr": "893247921",
    "invoiceDate": "1999-08-29",
    "expiryDate": "1999-09-13",
    "bankgiro": "03333337",
    "seller": "finman@block.chain",
    "customer": {
      "name": "Dante",
      "address": "Hell District 678",
      "zipCode": "666666",
      "city": "Heaven",
      "country": "Hell",
      "telephone": "7012356671",
      "email": "berti@hotmail.se"
    },
    "isPaid": false,
    "items": [
      {
        "owner": "berti@hotmail.se",
        "name": "Mayonnaise",
        "price": 54,
        "amount": 2
      },
      {
        "owner": "berti@hotmail.se",
        "name": "Premium Handcrafted Special Omega Deluxe Edition Lard",
        "price": 169,
        "amount": 2
      }
    ]
  },
  {
    "source": "berti@hotmail.se",
    "serialNumber": "74645d1c-9d33-417f-bce7-ba3bc7079776",
    "vat": 25,
    "ocr": "432133392",
    "invoiceDate": "1988-03-23",
    "expiryDate": "1995-04-01",
    "bankgiro": "05352567",
    "seller": "finman@block.chain",
    "customer": {
      "name": "Alex",
      "address": "Noob Road 69",
      "zipCode": "42069",
      "city": "Gamer Town",
      "country": "Sweden",
      "telephone": "0760473396",
      "email": "appa@gmail.se"
    },
    "isPaid": false,
    "items": [
      {
        "owner": "appa@gmail.se",
        "name": "Booba Tea",
        "price": 25,
        "amount": 50
      }
    ]
  }
]
```

***
# Customer

```javascript
import axios from "axios";

const CUSTOMER_API_BASE_URL = "https://finman-api.herokuapp.com/api/customer/";

class CustomerService {
  createCustomer(product) {
    return axios.post(CUSTOMER_API_BASE_URL, product);
  }

  getCustomers(email) {
    return axios.get(CUSTOMER_API_BASE_URL + email, {
      validateStatus: function (status) {
        return status < 400; // Resolve only if the status code is less than 400
      },
    });
  }
}

export default new CustomerService();
```

## POST

Creates a customer for the specified account

### HTTP Status responses

- CREATED (201)
  - If the customer was created successfully
- BAD_REQUEST (400)
  - See details in the error message

### Example request body

```json
{
  "owner":"appa@gmail.se",
  "customer":{
    "name":"My dude",
    "address":"Frogroad 69",
    "zipCode":"42069",
    "city":"Frogger City",
    "country":"Frogger Land",
    "telephone":"0725778484",
    "email":"frogger@wednesday.com"
  }
}
```
## GET

Retrieves all of the customers created by the specified account

### PathVariables

- {email} =: the mail address of the account

### HTTP Status responses

- OK (200)
  - If the backend managed to retrieve the customers
- NOT_FOUND (404)
  - If the account has no customer
- BAD_REQUEST (400)
  - See details in the error message

### Example response body

```json
[
  {
    "email":"appa@gmail.se",
    "customer":{
      "name":"Elizabeth Elizabethson",
      "address":"England Road P 201",
      "zipCode":"4422",
      "city":"London",
      "country":"LITTLE AMERICA",
      "telephone":"7025263243",
      "email":"brexit@london.uk"
    }
  },
  {
    "email":"appa@gmail.se",
    "customer":{
      "name":"Dante",
      "address":"Hell District 678",
      "zipCode":"666666",
      "city":"Heaven",
      "country":"Hell",
      "telephone":"7012356671",
      "email":"berti@hotmail.se"
    }
  }
]
```

***
# Products

```javascript
import axios from "axios";

const PRODUCT_API_BASE_URL = "https://finman-api.herokuapp.com/api/products/";

class ProductService {
  createProduct(product) {
    return axios.post(PRODUCT_API_BASE_URL, product);
  }

  getProducts(owner) {
    return axios.get(PRODUCT_API_BASE_URL + owner);
  }

  updateProduct(owner, name, product) {
    return axios.put(PRODUCT_API_BASE_URL + owner + "/" + name, product);
  }

  deleteProduct(owner, name) {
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
  "owner": "appa@gmail.se",
  "name": "Tamako 16 pack",
  "price": 57
}
```

## GET

Retrieves all of the products belonging to the specified account

### PathVariables

- {owner} =: the mail address of the account

### HTTP Status responses

- OK (200)
  - If the account had some items
- NOT_FOUND (404)
  - If the account has no items
- BAD_REQUEST (400)
  - See details in the error message

### Example response body

```json
[
  {
    "owner": "appa@gmail.se",
    "name": "Bacon strips",
    "price": 35,
    "amount": 0
  },
  {
    "owner": "appa@gmail.se",
    "name": "Booba Tea",
    "price": 25,
    "amount": 0
  },
  {
    "owner": "appa@gmail.se",
    "name": "Hot dog",
    "price": 45,
    "amount": 0
  }
]
```

## PUT

Updates a product

### PathVariables

- {owner} =: the mail address of the account
- {name} =: the name of the product to be updated

### Example request body

```json
{
  "owner": "appa@gmail.se",
  "name": "Tamako 20 pack",
  "price": 69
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

- {owner}  =: the mail address of the account
- {name} =: the name of the product to be deleted

### HTTP Status responses

- NO_CONTENT (204)
  - If a product was successfully deleted
- NOT_FOUND (404)
  - If the product doesn't exist
- BAD_REQUEST (400)
  - See details in the error message
