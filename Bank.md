# Bank Service

# Overview

This is a REST API that provides bank account management and transaction services. The API supports account creation and management, as well as transaction operations such as payments and refunds.

# How to set up the project

Please refer to the [README](https://github.sydney.edu.au/COMP5348-projects/Practice-06-Group-01) `How to set up the project` section

# API

**Base URL**: [http://localhost:6888](http://localhost:6888/)

## API Endpoints
You can find detailed endpoint information via access [http://localhost:6888/swagger-ui/index.html#/](http://localhost:6888/swagger-ui/index.html#/)

### 1. Create an Account

Create an account.

**Endpoint: POST /comp5348/bank/account/create**

**Request:**

> **Content-Type**: `application/json`

> **Body Parameters**:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| userName | string | Yes | Customer's name |
| email | string | Yes | Customer's email address |

> **Request Body**:

```json
{
    "userName": "String",
    "email": "{userEmail}"
}
```

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
{
    "result": {
        "message": "Account created successfully",
        "responseCode": "SUCCESS"
    },
    "account": {
        "accountNumber": "String",
        "userName": "String",
        "email": "{userEmail}",
        "balance": 0.00
    }
}
```

### 2. Query Account

Query account details by account ID.

**Endpoint: GET /comp5348/bank/account/{accountId}**

**Request:**

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| accountId | integer | ID of the account |

> **Request Body**: Without

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
{
    "result": {
        "message": "Account retrieved successfully",
        "responseCode": "SUCCESS"
    },
    "account": {
        "accountNumber": "String",
        "userName": "String",
        "email": "{userEmail}",
        "balance": 1000.00
    }
}
```

### 3. Account Top-up

Modify the amount by specifying the account ID.

**Endpoint: PUT /comp5348/bank/account/topUp/{accountId}**

**Request:**

> **Content-Type**: `application/json`

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| accountId | integer | ID of the account |

> **Body Parameters**:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| amount | integer| Yes | Amount of the account |

> **Request Body**:

```json
{
    "amount": 1000.00
}
```

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
{
    "result": {
        "message": "Top up successful",
        "responseCode": "SUCCESS"
    },
    "account": {
        "accountNumber": "String",
        "userName": "String",
        "email": "{userEmail}",
        "balance": 2000.00
    }
}
```

### 4. Create a Transaction

Create a transaction between the payer and the receiver.

**Endpoint: POST /comp5348/bank/transaction/create**

**Request:**

> **Content-Type**: `application/json`

> **Body Parameters**:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| amount | integer| Yes | Amount of the account |
| fromAccount | String | Yes | The account number of the payer |
| toAccount | String | Yes | The account number of the recipient |

> **Request Body**:

```json
{
    "amount": 100.00,
    "fromAccount": "String1",
    "toAccount": "String2"
}
```

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
{
    "result": {
        "message": "Transaction created successfully",
        "responseCode": "SUCCESS"
    },
    "transaction": {
        "transactionId": 1001,
        "fromAccount": "String1",
        "toAccount": "String2",
        "amount": 100.00,
        "transactionType": "Payment",
        "transactionStatus": "Accepted",
        "originalTransactionId": null
    }
}
```

### 5. Refund Transaction

Create a refund transaction with the transaction ID.

**Endpoint: POST /comp5348/bank/transaction/refund/{transactionId}**

**Request:**

> **Content-Type**: `application/json`

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| transactionId | integer | ID of the original transaction |

**Response:**

> **Response Body**:

```json
{
    "result": {
        "message": "Refund processed successfully",
        "responseCode": "SUCCESS"
    },
    "transaction": {
        "transactionId": 1002,
        "fromAccount": "String1",
        "toAccount": "String2",
        "amount": 100.00,
        "transactionType": "Refund",
        "transactionStatus": "Accepted",
        "originalTransactionId": 1001
    }
}
```

### 6. Perform a Refund Operation

Refund the account according to the refund transaction ID.

**Endpoint: POST /comp5348/bank/transaction/charge-back/{refundId}**

**Request:**

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| refundId | integer | ID of the refund transaction |

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
{
    "result": {
        "message": "Charge back processed successfully",
        "responseCode": "SUCCESS"
    },
    "transaction": {
        "transactionId": 1003,
        "fromAccount": "String1",
        "toAccount": "Stirn2",
        "amount": 100.00,
        "transactionType": "ChargeBack",
        "transactionStatus": "Accepted",
        "originalTransactionId": 1002
    }
}
```

### 7. Query a Single Transaction

Query single transaction details by transaction ID.

**Endpoint: GET /comp5348/bank/transaction/{transactionId}**

**Request:**

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| transactionId | integer | ID of the transaction |

> **Request Body**: Without

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
{
    "result": {
        "message": "Transaction retrieved successfully",
        "responseCode": "SUCCESS"
    },
    "transaction": {
        "transactionId": 1001,
        "fromAccount": "String1",
        "toAccount": "String2",
        "amount": 100.00,
        "transactionType": "Payment",
        "transactionStatus": "Accepted",
        "originalTransactionId": null
    }
}
```

### 8. Query All Transactions on an Account

Query all transactions of the account via a account email.

**Endpoint: GET /comp5348/bank/transaction/all/{fromAccountEmail}**

**Request:**

> **Path Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| fromAccountEmail | String| Email of the account |

> **Request Body**: Without

**Response:**

> **Content-Type**: `application/json`

> **Response Body**:

```json
{
    "result": {
        "message": "Transactions retrieved successfully",
        "responseCode": "SUCCESS"
    },
    "transactions": [
        {
            "transactionId": 1001,
            "fromAccount": "String1",
            "toAccount": "String1",
            "amount": 100.00,
            "transactionType": "Payment",
            "transactionStatus": "Accepted",
            "originalTransactionId": null
        },
        {
            "transactionId": 1002,
            "fromAccount": "String1",
            "toAccount": "String2",
            "amount": 200.00,
            "transactionType": "Payment",
            "transactionStatus": "Accepted",
            "originalTransactionId": null
        }
    ]
}
```

## Data Model

### TransactionType

- `Payment`: Payment transaction
- `Refund`: Refund transaction
- `ChargeBack`: Return transaction

### TransactionStatus

- `Accepted`: Successful transaction
- `Failed`: Deal failed
- `Refunded`: Have been refunded
- `InsufficientBalance`: Insufficient account balance