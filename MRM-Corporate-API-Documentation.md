**Version:** 1.0  
---

## Table of Contents  
- [Base URL](#base-url)  
- [Authentication](#authentication)  
- [POST Get Cities](#get-cities)  
- [GET Track Booked Packet](#track-booked-packet)  
- [POST Book Packet](#book-packet)  
- [POST Generate Loadsheet](#generate-loadsheet)  
---
## Base URL  
```
https://mrm.leopardscourier.com/api/client/
```
---
## Authentication
#### Description:
Our APIs are secured using signature-based authentication with temporary access tokens. To interact with the APIs, you must first obtain a token by submitting your API credentials.

## Get Authentication Token
### Description:
This endpoint is used to authenticate a user and obtain an access token for subsequent API requests. It requires the user's API key and password to be sent in the request body. The API token will be valid for the next 1 hour.
### Request
* **Method: POST**
* **URL:** `https://mrm.leopardscourier.com/api/client/getToken`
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
* `user (object)`: Contains user-related information, including:
  * `User_Id (integer)`: Unique identifier for the user.
  * `username (string)`: The username of the user.
  * `password (string)`: The user's password (may be masked).
  * `User_Type (string)`: The type of user.
  * `Role_Id (integer)`: Identifier for the user's role.
  * `Default_City_Id (integer)`: Identifier for the user's default city.
  * `First_Name (string)`: The user's first name.
  * `Last_Name (string)`: The user's last name.
  * `Email (string)`: The user's email address.
  * `Phone (string)`: The user's phone number.
  * `Mobile (string)`: The user's mobile number.
  * Additional fields for various points of contact and user details.

### Notes
* Ensure that the API key and password are kept secure and not exposed in client-side code.
* The access token returned can be used for subsequent requests to access protected resources.

---
## Get Cities
#### Description:
This endpoint retrieves city information from the MRM (Mail Room Management) system. It requires an authentication token in the request headers, passed as `Authorization: Bearer {token}`.
### Request
* **Method: GET**
* **URL:** `https://mrm.leopardscourier.com/api/client/city_list`

#### Sample Response:
```
[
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
```
### Notes
* Ensure that the Authorization token is valid to avoid authentication errors.
* This endpoint may return different status codes based on the request outcome, such as `200 OK` for a successful request or `401 Unauthorized` for failed authentication.
---
## Track Booked Packet  
#### Method: GET
#### Description:
This resource is used to track a packet.  
#### Production Link:
```
https://mrm.leopardscourier.com/api/trackBookPacket
```
#### Sample Request (PHP cURL)
```
<?php

$curl = curl_init();
curl_setopt_array($curl, [
    CURLOPT_URL => 'https://mrm.leopardscourier.com/api/trackBookPacket',
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_CUSTOMREQUEST => 'GET',
    CURLOPT_POSTFIELDS =>'{
        "username": "test",
        "password": "test",
        "track_number": ["KI480000001","KI480000002"]
    }',
    CURLOPT_HTTPHEADER => ['Content-Type: application/json'],
]);
$response = curl_exec($curl);

?>
```
#### Sample JSON Request:
```
{
  "username": "test",
  "password": "test",
  "track_number": ["KI480000001", "KI480000002"]
}
```
#### Sample Response:
```
{
  "status": 0,
  "message": "Successfully...!",
  "data": [
    {
      "booking_details": {
        "Customer_name": "TEST",
        "Reference_No": "123456789",
        "Booking_Date": "2025-02-13",
        "Destination": "KARACHI"
      },
      "Tracking_Details": [
        {
          "Cn_Number": "KI480000001",
          "Activity_Date": "2025-02-11",
          "Status": "AC",
          "Description": "Assign to Courier"
        }
      ]
    }
  ]
}
```
---
## Book Packet
### Method: POST
#### Description:
This resource is used to book a packet.
#### Production Link:
```
https://mrm.leopardscourier.com/api/batch_booking_api
```
#### Sample JSON Request:
```
{
  "username": "test",
  "password": "test",
  "packets": [
    {
      "cn_number": "KI480000042",
      "reference_no": 1425520,
      "customer_name": "TEST CUSTOMER",
      "product_name": "TEST PRODUCT",
      "address": "TEST ADDRESS",
      "dest_city_id": "00592",
      "station_id": "00592",
      "booking_type": "GENERAL",
      "pcs": "1",
      "weight": "2500",
      "cell1": "031223222555",
      "email": "test@gmail.com",
      "contact_no": "03321212321",
      "client_id": "045173",
      "cour_id": "1336",
      "insurance": 0,
      "shipper_name": "GERRYS INTERNATIONAL EXPRESS (PRIVATE) LIMITED",
      "shipper_phone": "11445552266",
      "booking_date": "2025-03-13",
      "shipment_type_id": "1"
    }
  ]
}
```
#### Sample Response:
```
{
  "status": 00,
  "success": "Successfully…!"
}
```
---
## Bulk Book Packet
#### Method: POST
#### Description:
Used to book multiple packets at once.
#### Production Link:
```
https://mrm.leopardscourier.com/api/batch_booking_api
```
#### Sample JSON Request:
```
{
  "username": "test",
  "password": "test",
  "packets": [
    {
      "reference_no": 1425520,
      "customer_name": "TEST CUSTOMER",
      "product_name": "TEST PRODUCT",
      "address": "TEST ADDRESS",
      "dest_city_id": "00592",
      "pcs": "1",
      "weight": "2500"
    },
    {
      "reference_no": 1425521,
      "customer_name": "TEST CUSTOMER",
      "product_name": "TEST PRODUCT",
      "address": "TEST ADDRESS",
      "dest_city_id": "00592",
      "pcs": "1",
      "weight": "2500"
    }
  ]
}
```
#### Sample Response:
```
{
  "status": 00,
  "success": "Successfully…!"
}
```
---
## Generate Loadsheet
#### Method: POST
#### Description:
This resource generates a loadsheet.
#### Production Link:
```
https://mrm.leopardscourier.com/api/new_mrm/loadsheet_process
```
#### Sample JSON Request:
```
{
  "username": "test",
  "password": "test",
  "cn_numbers": ["KI480000040", "KI480000042"]
}
```
#### Sample Response:
```
{
  "status": 1,
  "success": "Loadsheet Generated Successfully!",
  "loadsheet_id": 42469
}
```
---