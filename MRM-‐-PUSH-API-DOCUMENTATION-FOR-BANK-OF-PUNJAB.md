**Version:** 1.0  
---

## Table of Contents  
- [Introduction](#introduction)
- [Request Format](#request)
- [Response Format](#response)
  - [Success Response](#success-response)
  - [Error Responses](#error-responses)
- [Shipment Journey](#shipment-journey) 
---

## API Method: Push Consignment Status

### Introduction

This document describes the push consignment status API. The API will push status updates when new status is updated on any of your consignments on the MRM Portal via provided callback URL.

Because the Leopards API is based on open standards, you can use any web development language to implement this on your end.

To implement this, you have to create a callback URL. And it will be the standard HTTP method like POST.

Please provide the following details:
- API callback URL, which accepts POST requests
- API Credentials including `API_key & API_secret_key`, `Authorization Token`, `Bearer Token` etc., if any (will be sent in request headers)
- Custom request headers, if any

### Request

We will post data in JSON format:

```
{
  "data": [
    {
      "cn_number": "string",
      "status": "string",
      "customer_phone": "string",
      "receiver_name": "string",
      "cnic": "string",
      "card_number": "string",
      "reason": "string",
      "activity_date": "yyyy-mm-dd H:is"
    },
    {
      "cn_number": "string",
      "status": "string",
      "customer_phone": "string",
      "receiver_name": "string",
      "cnic": "string",
      "card_number": "string",
      "reason": "string",
      "activity_date": "yyyy-mm-dd H:is"
    }
  ]
}
```
## Response
### Success Response
#### Status Code: 202
```
{
  "status": 1,
  "errors": []
}
```
## Error Responses
### Unauthorized Request
#### Status Code: 401

### Bad/Invalid or Unprocessable Request
#### Status Code: 400
```
{
  "status": 0,
  "errors": [
    "String"
  ]
}
```

## Shipment Journey
#### Following statuses will be pushed from LCS to the web hook:
| Serial No. | Status Name                                           | Status Short Code |
|------------|-------------------------------------------------------|-------------------|
| 1          | Consignment Booked (Shipment Scanned In LCS Facility) | RC                |
| 2          | Assigned To Courier (Out For Delivery)                | AC                |
| 3          | Delivered (Terminal Status)                           | DV                |
| 4          | First Attempt In Forward Leg                          | PN1               |
| 5          | Second Attempt In Forward Leg                         | PN2               |
| 6          | Being Return                                          | RO                |
| 7          | First Attempt In Reverse Leg                          | RN1               |
| 8          | Second Attempt In Reverse Leg                         | RN2               |
| 9          | Returned to Warehouse (Terminal Status)               | RW                |
| 10         | Delivered to Warehouse (Terminal Status)              | DW                |
| 11         | Returned to Shipper (Terminal Status)                 | RS                |
| 12         | Delivered to Vendor (Terminal Status)                 | DR                |
| 13         | Arrived At Station                                    | AR                |
| 14         | Dispatched                                            | DP                |
| 15         | Ready for Return                                      | NR                |
| 16         | Shipment Picked                                       | SP                |
