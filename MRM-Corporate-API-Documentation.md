**Version:** 1.0  
---

## Table of Contents  
- [Shipment Types](#shipment-types)
- [Base URL](#base-url)  
- [Authentication](#authentication)  
- [POST Get Authentication Token](#get-authentication-token)
- [GET Get Cities](#get-cities)  
- [GET Track Booked Packet](#track-booked-packet)  
- [POST Book Packet](#book-packets)  
- [POST Generate Loadsheet](#generate-loadsheet)  
- [POST Cancel Booked Packet](#cancel-booked-packet)  
---

## Shipment Types

| System ID        | Description                  |
|------------------|------------------------------|
| 1                | Overnight                    |
| 2                | Detain                       |
| 3                | Overland                     |
| 10               | Flyer                        |

## Base URL  
```
https://mrm.leopardscourier.com/api/client/
```
---
## Authentication
### Description:
Our APIs are secured using signature-based authentication with temporary access tokens. To interact with the APIs, you must first obtain a token by submitting your API credentials.

Each API requires an authentication token in the request headers, passed as `Authorization: Bearer {token}`.

## Get Authentication Token
### Description:
This endpoint is used to authenticate a user and obtain an access token for subsequent API requests. It requires the user's API key and password to be sent in the request body. The API token will be valid for the next 1 hour.
### Request
* **Method: POST**
* **URL:** `https://mrm.leopardscourier.com/api/client/get_auth_token`
* **Request Body:** The request body must be in JSON format and include the following parameters:

    `api_key (string)`: The API key associated with the user account.

    `api_password (string)`: The password corresponding to the user account.

### Request Body
```
{
  "api_key": "your_api_key_here",
  "api_password": "your_api_password_here"
}
```
### Response
Upon a successful request, the server responds with a status code of 200 and a JSON object containing the following fields:

* `status (integer)`: Indicates the status of the request (0 for success).
* `message (string)`: A message providing additional information about the request.
* `access_token (string)`: The token that can be used for authenticating subsequent API requests.
* `token_type (string)`: The type of the access token.

#### Example Response:
```
{
  "status": 1,
  "message": "success",
  "access_token ": "{token}",
  "token_type": "Bearer"
}
```
### Notes
* Ensure that the API key and password are kept secure and not exposed in client-side code.
* The access token returned can be used for subsequent requests to access protected resources.

---
## Get Cities
### Description:
This endpoint retrieves city information from the MRM (Mail Room Management) system.
### Request
* **Method: GET**
* **URL:** `https://mrm.leopardscourier.com/api/client/city_list`

### Response:
```
{
  "status": 1,
  "message": "success",
  "data": [
        {
            "id": 1310,
            "label": "AADHA"
        },
        {
            "id": 505,
            "label": "AADHI KOT"
        },
        {
            "id": 1174,
            "label": "ABBASPUR  (A.K)"
        },
        {
            "id": 1,
            "label": "ABBOTABAD"
        }
    ]
}
```
### Notes
* Ensure that the Authorization token is valid to avoid authentication errors.
* This endpoint may return different status codes based on the request outcome, such as `200 OK` for a successful request or `401 Unauthorized` for failed authentication.
---
## Track Booked Packet  
### Description:
This endpoint allows users to track the status of a book packet using a unique identifier. It retrieves the current status and relevant details of the specified book packet.
### Request
* **Method: POST**
* **URL:** `https://mrm.leopardscourier.com/api/client/track_booked_packet`
* **Request Body:** The request body must be in JSON format and include the following parameters:

    `track_number`: The unique identifier for the book packet that you wish to track. This parameter is required* to fetch the tracking information.

### Request Body
```
{
  "track_number": [
        "KI480000001", 
        "KI480000002"
    ]
}
```
### Response:
```
{
  "status": 1,
  "message": "success",
  "data": [
    {
      "booking_details": {
        "Tracking_Number": "KI480000001",
        "Reference_No": "123456789",
        "Booking_Date": "2025-02-09",
        "Destination": "KARACHI"
        "Tracking_Details": [
            {
                "Activity_Date": "2025-02-10 18:10:53",
                "Status": "AR",
                "Description": "Arrived at Station"
            },
            {
                "Activity_Date": "2025-02-11 10:12:23",
                "Status": "AC",
                "Description": "Assign to Courier"
            },
            {
                "Activity_Date": "2025-02-11 14:50:41",
                "Status": "DV",
                "Description": "Delivered"
            }
        ]
      },
    }
  ]
}
```
### Notes
* Ensure that the `track_number` is valid to receive accurate tracking information.
* The response may vary based on the status of the book packet and the information available at the time of the request.


---
## Book Packets
### Description:
This endpoint is used to create batch bookings for shipments. It allows users to submit maximum 250 shipment bookings in a single API call, streamlining the booking process for logistics and shipping operations.

### Endpoint
**Method: POST**

**URL:** `https://mrm.leopardscourier.com/api/client/batch_booking_api`
### Request Headers
| **Header**       | **Value**                    |
|------------------|------------------------------|
| Content-Type     | application/json             |
| Authorization    | Bearer Token / API Key       |

### Request Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `reference_no` | string | No | A unique identifier for the booking. Example: `10DT0000001` |
| `customer_name` | string | **Yes** | The receiver’s name for the shipment. Example: `TEST CUSTOMER` |
| `product_name` | string | No | The name of the product being shipped. Example: `TEST PRODUCT` |
| `address` | string | **Yes** | The receiver’s address where the shipment will be delivered. Example: `TEST ADDRESS` |
| `dest_city_id` | string | **Yes** | The identifier for the destination city. Example: `00592` |
| `origin_city_id` | string | **Yes** | The identifier for the origin station handling the shipment. Example: `00592` |
| `booking_type` | string | **Yes** | The type of booking. Example: `GENERAL` |
| `pcs` | string | **Yes** | Total count of individual shipment pieces included in this booking. Each separately handled unit counts as one piece. Example: `1` |
| `weight` | string | **Yes** | The total weight of the shipment (in grams). Example: `250` |
| `cell1` | string | **Yes** | The receiver’s primary contact cell number. Example: `03421234567` |
| `email` | string | **Yes** | The receiver’s email address. Example: `test@gmail.com` |
| `contact_no` | string | **Yes** | An alternate contact number for the receiver. Example: `03421234567` |
| `insurance` | integer | No | Indicates whether insurance is included (0 for no, 1 for yes). Example: `0` |
| `shipper_name` | string | **Yes** | The name of the shipper/sender. Example: `GERRYS INTERNATIONAL EXPRESS (PRIVATE) LIMITED` |
| `shipper_phone` | string | **Yes** | The phone number of the shipper/sender. Example: `11445552266` |
| `shipper_address` | string | **Yes** | The address of the shipper/sender. Example: `TESTING ADDRESS` |
| `shipment_type_id` | string | **Yes** | The identifier for the type of shipment. Example: `1` |
| `client_id` | string | **Yes** | The identifier for the client account. Example: `999998` |
| `no_of_item` | integer | No | Number of individual items packed inside a single parcel. Example: `3` |
| `special_instruction` | string | No | Additional handling or delivery instructions for the parcel. This may include notes for fragile items, preferred delivery conditions, or specific handling requests. Example: `Handle with care` |


### Example Request Body
```
{
  "packets": [
    {
      "reference_no": "abcc-011",
      "client_id": "000029",
      "customer_name": "Ali Khan",
      "product_name": "Electronics Item",
      "address": "House 12, Block A, Karachi",
      "dest_city_id": "592",
      "origin_city_id": "592",
      "booking_type": "GENERAL",
      "pcs": 1,
      "weight": 1,
      "cell1": "+11111111111111111111111",
      "email": "ali1@gmail.com",
      "contact_no": "+923001111111",
      "insurance": 0,
      "shipper_name": "Test ac num name ",
      "shipper_phone": "061-111-775-533",
      "shipper_address": "Karachi 0",
      "shipment_type_id": "1",
      "booking_date": "2026-12-27",
      "no_of_item": "1",
      "special_instruction": "Handle with care"
    },
    
    {
      "reference_no": "abcc-012",
      "client_id": "000029",
      "customer_name": "Usman Ali",
      "product_name": "Clothing Parcel",
      "address": "House 45, Gulshan, Karachi",
      "dest_city_id": "592",
      "origin_city_id": "592",
      "booking_type": "GENERAL",
      "pcs": 1,
      "weight": 2,
      "cell1": "+11111111111111111111112",
      "email": "usman2@gmail.com",
      "contact_no": "+923002222222",
      "insurance": 0,
      "shipper_name": "Test ac num name",
      "shipper_phone": "061-111-775-533",
      "shipper_address": "Karachi Pakistan",
      "shipment_type_id": "1",
      "booking_date": "2026-12-27",
      "no_of_item": "1",
      "special_instruction": "Fragile items"
      
    },
    {
      "reference_no": "abcc-013",
      "client_id": "000029",
      "customer_name": "Hassan Raza",
      "product_name": "Documents",
      "address": "House 78, Malir, Karachi",
      "dest_city_id": "592",
      "origin_city_id": "592",
      "booking_type": "GENERAL",
      "pcs": 1,
      "weight": 3,
      "cell1": "+11111111111111111111113",
      "email": "hassan3@gmail.com",
      "contact_no": "+923003333333",
      "insurance": 0,
      "shipper_name": "Test ac num name",
      "shipper_phone": "061-111-775-533",
      "shipper_address": "Karachi Pakistan",
      "shipment_type_id": "1",
      "booking_date": "2026-12-27",
      "no_of_item": "1",
      "special_instruction": "Urgent delivery"
    },
    {
      "reference_no": "abcc-014",
      "client_id": "000029",
      "customer_name": "Ahmed Raza",
      "product_name": "Shoes Package",
      "address": "House 22, DHA, Karachi",
      "dest_city_id": "592",
      "origin_city_id": "592",
      "booking_type": "GENERAL",
      "pcs": 4,
      "weight": 4,
      "cell1": "+11111111111111111111114",
      "email": "ahmed4@gmail.com",
      "contact_no": "+923004444444",
      "insurance": 0,
      "shipper_name": "Test ac num name",
      "shipper_phone": "061-111-775-533",
      "shipper_address": "Karachi Pakistan",
      "shipment_type_id": "1",
      "booking_date": "2026-12-27",
      "no_of_item": "1",
      "special_instruction": "Do not bend"
    },
    {
      "reference_no": "abcc-015",
      "client_id": "000029",
      "customer_name": "Bilal Ahmed",
      "product_name": "Gift Items",
      "address": "House 99, Clifton, Karachi",
      "dest_city_id": "592",
      "origin_city_id": "592",
      "booking_type": "GENERAL",
      "pcs": 5,
      "weight": 5,
      "cell1": "+11111111111111111111115",
      "email": "bilal5@gmail.com",
      "contact_no": "+923005555555",
      "insurance": 0,
      "shipper_name": "Test ac num name",
      "shipper_phone": "061-111-775-533",
      "shipper_address": "Karachi Pakistan",
      "shipment_type_id": "1",
      "booking_date": "2026-12-27",
      "no_of_item": "1",
      "special_instruction": "Gift wrap required"
    }
  ]
}

```
### Response:
```
{
  "status": 1,
  "success": "success",
  "data": [
    {
      "cn_number": "KI0123456789",
      "reference_no": 1425520,
      "client_id": 110074,
      "customer_name": "TEST CUSTOMER",
      "product_name": "TEST PRODUCT",
      "address": "TEST ADDRESS",
      "dest_city_id": "00486",
      "origin_city_id": "00592",
      "booking_type": "GENERAL",
      "pcs": "1",
      "weight": "2500",
      "cell1": "031223222555",
      "email": "test@gmail.com",
      "contact_no": "03321212321",
      "cour_id": "1336",
      "insurance": 0,
      "shipper_name": "GERRYS INTERNATIONAL EXPRESS (PRIVATE) LIMITED",
      "shipper_phone": "11445552266",
      "shipper_address": "GERRYS INTERNATIONAL address",
      "booking_date": "2025-03-13",
      "shipment_type_id": "1"
    },
    {
      "cn_number": "KI0123456790",
      "reference_no": 1425521,
      "client_id": 110074,
      "customer_name": "TEST CUSTOMER",
      "product_name": "TEST PRODUCT",
      "address": "TEST ADDRESS",
      "dest_city_id": "00486",
      "origin_city_id": "00592",
      "booking_type": "GENERAL",
      "pcs": "1",
      "weight": "2500",
      "cell1": "031223222555",
      "email": "test@gmail.com",
      "contact_no": "03321212321",
      "cour_id": "1336",
      "insurance": 0,
      "shipper_name": "GERRYS INTERNATIONAL EXPRESS (PRIVATE) LIMITED",
      "shipper_phone": "11445552266",
      "shipper_address": "GERRYS INTERNATIONAL address",
      "booking_date": "2025-03-13",
      "shipment_type_id": "1"
    },
    {
      "cn_number": "KI0123456791",
      "reference_no": 1425522,
      "client_id": 110074,
      "customer_name": "TEST CUSTOMER",
      "product_name": "TEST PRODUCT",
      "address": "TEST ADDRESS",
      "dest_city_id": "00486",
      "origin_city_id": "00592",
      "booking_type": "GENERAL",
      "pcs": "1",
      "weight": "250",
      "cell1": "03451234567",
      "email": "test@gmail.com",
      "contact_no": "03451234567",
      "insurance": 0,
      "shipper_name": "ABC Shipper",
      "shipper_phone": "03451234567",
      "shipment_type_id": "1"
    }
  ]
}
```
---
## Generate Loadsheet
### Description:
This endpoint is designed to process load sheet data by accepting a POST request with specific parameters. It is primarily used for adding or updating load sheet information associated with a courier.
### Request
* **Method: POST**
* **URL:** `https://mrm.leopardscourier.com/api/client/generate_loadsheet`
* **Request Body:** The request body must be in JSON format and include the following parameters:

    `cour_id (string, required)`: The unique identifier for the courier.

    `cour_name (string, required)`: The name of the courier.

    `cn_numbers (array of strings, required)`: A list of consignment numbers associated with the courier.

#### Example JSON Request:
```
{
  "cour_id": "00215",
  "cour_name": "Jhon Doe",
  "cn_numbers": [
        "KI480000040",
        "KI480000090"
  ]
}
```
#### Example Response:
```
{
  "status": 1,
  "success": "success",
  "loadsheet_id": 99999
}
```
---
## Cancel Booked Packet  
### Description:
This API allows clients to cancel one or more shipments using their CN (Consignment Number).
A shipment can only be cancelled if its current status is Pickup Request Not Sent. If the shipment has already been cancelled, the API will return a successful response. Shipments that are already live in the logistics workflow cannot be cancelled.
### Endpoint
**Method: POST**

**URL:** `https://mrm.leopardscourier.com/api/client/shipments/cancel`
### Request Headers
| **Header**       | **Value**                    |
|------------------|------------------------------|
| Content-Type     | application/json             |
| Authorization    | Bearer Token / API Key       |

### Request Parameters
| **Parameter**       | **Type**           | **Required** | **Description**                    |
|---------------------|--------------------|--------------|------------------------------------|
| cn_numbers          | Array[String]      | Yes          | List of CN numbers to be cancelled |

### Sample Request
```
{
    "cn_numbers": [
        "LE0060993619", 
        "LE0060993620"
    ]
}
```
### Business Rules:
+ #### Cancellation Allowed
    If the shipment status is **Pickup Request Not Sent**, The shipment will be marked as Cancelled.

+ #### Already Cancelled
    If the shipment status is **Cancelled**, The API will return a successful response without making any changes.

+ #### Cancellation Not Allowed
    The shipment cannot be cancelled. If the shipment status is any of the following (or any other live status):
  * Pickup Request Sent
  * Booked
  * In Transit
  * Arrived
  * On Route
  * Delivered

### Success Response
**HTTP Status**: `200 OK`

### Sample Response
```
{ 
    "success": true,
    "data": [
        {
            "cn": "LE0060993619",
            "status": "success",
            "code": "SHIPMENT_CANCELLED",
            "message": "Shipment cancelled successfully"
        },
        {
            "cn": "LE0060993620",
            "status": "failed",
            "code": "SHIPMENT_ALREADY_LIVE",
            "message": "Shipment is already live and cannot be cancelled"
        } 
    ]
}
```
### Response Fields
| Field           | Type      | Description                                              |
|-----------------|-----------|----------------------------------------------------------|
| success         | Boolean   | Indicates whether the request was processed successfully |
| data            | Array     | List of cancellation results                             |
| cn              | String    | Shipment CN number                                       |
| status          | String    | success / failed                                         |
| code            | String    | System response code                                     |
| message         | String    | Human-readable response message                          |

### Response Codes
| Code                          |   Description                                         |
|-------------------------------|-------------------------------------------------------|
| SHIPMENT_CANCELLED            |  Shipment cancelled successfully                      |
| SHIPMENT_ALREADY_CANCELLED    |  Shipment already cancelled                           |
| SHIPMENT_ALREADY_LIVE         |  Shipment is already live and cannot be cancelled     |
| INVALID_CN                    |  CN does not exist in the system                      |


### Invalid CN Example
```
{
    "success": true,
    "data": [
        {
            "cn": "LE0000000000",
            "status": "failed",
            "code": "INVALID_CN",
            "message": "Invalid CN number"
        }
    ]
}
```

### Validation Errors

*HTTP Status:* `422 Unprocessable Entity`

#### Sample Response
```
{
    "success": false,
    "message": "Validation failed",
    "errors": {
        "cns": [
            "The cns field is required."
        ]
    }
}
```