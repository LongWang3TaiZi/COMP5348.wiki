# Email Service

# Overview

This service provides email sending capabilities through a RESTful interface. 

# How to set up the project

Please refer to the [README](https://github.sydney.edu.au/COMP5348-projects/Practice-06-Group-01) `How to set up the project` section

# API

**Base URL**: [http://localhost:5888](http://localhost:5888/)

## API Endpoints
You can find detailed endpoint information via access [http://localhost:5888/swagger-ui/index.html#/](http://localhost:5888/swagger-ui/index.html#/)

### Send Email

Sends an email message to the specified recipient.

**Endpoint: POST /comp5348/email/send**

**Request:**

> **Content-Type**: `application/json`

> **Body Parameters**:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| emailAddress | string | Yes | Recipient's email address |
| message | string | Yes | Content of the email message |

> **Request Body**:

```json
{
  "emailAddress": "{userEmail}",
  "message": "{String}"
}
```

**Response:**

> **Content-Type**: `application/json`

| Parameter | Type | Description |
| --- | --- | --- |
| sendingStatus | enum | Status of the email sending operation |

> **Possible Status Values**:

- `Send`: Email was successfully sent
- `Pending`: Email is queued for sending
- `Failed`: Email sending operation failed

> **Response Body**:

```json
{
  "sendingStatus": "Failed"
}
```