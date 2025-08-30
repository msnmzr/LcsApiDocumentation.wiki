**Version:** 1.0  
---

## Table of Contents  
- [Base URL](#base-url)  
- [Authentication](#authentication)  
- [POST Get Cities](#get-cities)  
- [GET Track Booked Packet](#track-booked-packet)  
- [POST Book Packet](#book-packet)  
- [POST Bulk Book a Packet](#bulk-book-packet)  
- [POST Generate Loadsheet](#generate-loadsheet)  
---
## Base URL  
```
https://mrm.leopardscourier.com/api/
```
---
## Authentication  
- **GET requests**: Use `username` and `password` as URL parameters.  
- **POST requests**: Include `username` and `password` in the request body.  
- Merchants can get these keys by logging into the MRM portal.  
#### Example credentials:
- Username: test
- Password: test
---
## Get Cities
#### Method: POST
#### Description:
This resource retrieves the city list.
#### Production Link:
```
https://mrm.leopardscourier.com/api/new_mrm/city
```
#### Sample JSON Request:
```
{
  "username": "test",
  "password": "test"
}
```
#### Sample Response:
```
{
  "00000": "GPO",
  "00001": "ABBOTABAD",
  "00002": "KARACHI",
  "00003": "LAHORE",
  "00004": "ISLAMABAD"
}
```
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