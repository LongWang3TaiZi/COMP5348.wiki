# DeliveryCo Service

# Overview

This is a REST API service for managing delivery orders. API provides the ability to create and query delivery orders.

# How to set up the project

Please refer to the [README](https://github.sydney.edu.au/COMP5348-projects/Practice-06-Group-01) `How to set up the project` section

# API

**Base URL**: [http://localhost:1888](http://localhost:1888/)

## API Endpoints
You can find detailed endpoint information via access [http://localhost:1888/swagger-ui/index.html#/](http://localhost:1888/swagger-ui/index.html#/)

### 1. Create a Delivery Order

Create a single delivery order.

**Endpoint: POST /comp5348/deliveryCo/create**

**Request:**

> **Content-Type**: `application/json`

> **Body Parameters**:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| email | string | Yes | Customer's email address |
| userName | string | Yes | Customer's name|
| toAddress | string | Yes | Delivery address |
| fromAddress | string[] | Yes | List of pick-up address |
| productName | string | Yes | Product's name |
| quantity | integer | Yes | Quantity of product |
| webhookUrl | string | Yes | The address of the callback notification |

> **Request Body**:

```json
{
    "email": "{userEmail}",
    "userName": "String",
    "toAddress": "String",
    "fromAddress": ["String1", "String2"],
    "productName": "String",
    "quantity": 1,
    "webhookUrl": "http://user-webhook-url.com"
}
```

**Response:**

> **Content-Type**: `application/json`

| Parameter | Type | Description |
| --- | --- | --- |
| id | integer | ID of delivery order |
| productName | string | Product's name |
| quantity | integer | Quantity of product |
| email | string | Customer's email address |
| deliveryStatus | enum | Status of delivery order |
| creationTime | datetime | The time to create the delivery order |
| updateTime | datetime | The time to update the delivery order |
| toAddress | string | Delivery address |
| fromAddress | string[] | List of pick-up address |

> **Possible Status Values**:

- `CREATE`: Delivery order has been created
- `PICKED_UP`: Delivery order has been collected
- `DELIVERING`: Delivery order is being delivered
- `DELIVERED`: Delivery order has been delivered
- `LOST`: Loss of goods

> **Response Body**:

```json
{
    "id": 123,
    "productName": "String",
    "quantity": 1,
    "email": "{userEmail}",
    "deliveryStatus": "CREATED",
    "creationTime": "2024-10-25T10:30:00Z",
    "updateTime": "2024-10-25T10:30:00Z",
    "toAddress": "String",
    "fromAddress": ["String1", "String2"]
}
```

### 2. Create batch Delivery Orders

Create multiple delivery orders in batches.

**Endpoint: POST /comp5348/deliveryCo/create/batch**

**Request:**

> **Content-Type**: `application/json`

> **Request Body**: Accept an array of orders, each in the same format as the request body that created a single delivery order.

**Response:**

> **Content-Type**: `application/json`

> **Response Body**: Returns an array of orders with each order in the same format as the response body that created a single delivery order.

### 3. Query Individual Delivery Order

Query details for a specific order by order ID.

**Endpoint: GET /comp5348/deliveryCo/{deliveryOrderId}**

**Request:**

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| deliveryOrderId | integer | ID of the delivery order |

> **Request Body**: Without

**Response:**

> **Content-Type**: `application/json`

| Parameter | Type | Description |
| --- | --- | --- |
| id | integer | ID of delivery order |
| productName | string | Product's name |
| quantity | integer | Quantity of product |
| email | string | Customer's email address |
| deliveryStatus | enum | Status of delivery order |
| creationTime | datetime | The time to create the delivery order |
| updateTime | datetime | The time to update the delivery order |
| toAddress | string | Delivery address |
| fromAddress | string[] | List of pick-up address |

> **Response Body**:

```json
{
    "id": 123,
    "productName": "String",
    "quantity": 1,
    "email": "{userEmail}",
    "deliveryStatus": "CREATED",
    "creationTime": "2024-10-25T10:30:00Z",
    "updateTime": "2024-10-25T10:30:00Z",
    "toAddress": "String",
    "fromAddress": ["String1", "String2"]
}
```

### 4. Query All Delivery Orders of the User

Query all delivery orders of the user through the user's email.

**Endpoint: GET /comp5348/deliveryCo/all/{email}**

**Request:**

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| email | String | User's email |

> **Request Body**: Without

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
[
    {
        "id": 123,
        "productName": "String",
        "quantity": 1,
        "email": "{userEmail}",
        "deliveryStatus": "DELIVERED",
        "creationTime": "2024-10-25T10:30:00Z",
        "updateTime": "2024-10-25T15:30:00Z",
        "toAddress": "String",
        "fromAddress": ["Strng"]
    },
    {
        "id": 125,
        "productName": "String",
        "quantity": 1,
        "email": "{userEmail}",
        "deliveryStatus": "CREATED",
        "creationTime": "2024-10-25T16:30:00Z",
        "updateTime": "2024-10-25T16:30:00Z",
        "toAddress": "String",
        "fromAddress": ["String1", "String2"]
    }
]
```
