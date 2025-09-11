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

Each API requires an authentication token in the request headers, passed as `Authorization: Bearer {token}`.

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
This endpoint retrieves city information from the MRM (Mail Room Management) system.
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
#### Description:
This endpoint allows users to track the status of a book packet using a unique identifier. It retrieves the current status and relevant details of the specified book packet.
### Request
* **Method: POST**
* **URL:** `https://mrm.leopardscourier.com/api/client/trackBookPacket`
* **Request Body:** The request body must be in JSON format and include the following parameters:

    `track_number`: The unique identifier for the book packet that you wish to track. This parameter is required to fetch the tracking information.

### Request Body
```
{
  "track_number": [
        "KI480000001", 
        "KI480000002"
    ]
}
```
#### Sample Response:
```
{
  "status": 1,
  "message": "",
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
---
## Book Packets
#### Description:
This endpoint is used to create batch bookings for shipments. It allows users to submit maximum 250 shipment bookings in a single API call, streamlining the booking process for logistics and shipping operations.
### Request
* **Method: POST**
* **URL:** `https://mrm.leopardscourier.com/api/client/batch_booking_api`
* **Request Body:** The request body must be in JSON format and include the following parameters:

    `track_number`: The unique identifier for the book packet that you wish to track. This parameter is required to fetch the tracking information.

### Request Body
The request body must be a JSON object containing an array of packets. Each packet should include the following parameters:
reference_no (integer): A unique identifier for the booking.
* `customer_name (string)`: The name of the customer making the booking.
* `product_name (string)`: The name of the product being shipped.
* `address (string)`: The address from which the product will be shipped.
* `dest_city_id (string)`: The identifier for the destination city.
* `station_id (string)`: The identifier for the station handling the shipment.
* `booking_type (string)`: The type of booking (e.g., GENERAL).
* `pcs (string)`: The number of pieces being shipped.
* `weight (string)`: The total weight of the shipment.
* `cell1 (string)`: A contact cell number for the customer.
* `email (string)`: The email address of the customer.
* `contact_no (string)`: A contact number for the customer.
* `client_id (string)`: The identifier for the client making the booking.
* `cour_id (string)`: The identifier for the courier service.
* `insurance (integer)`: Indicates whether insurance is included (0 for no, 1 for yes).
* `shipper_name (string)`: The name of the shipper.
* `shipper_phone (string)`: The phone number of the shipper.
* `shipment_type_id (integer)`: The identifier for the type of shipment.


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