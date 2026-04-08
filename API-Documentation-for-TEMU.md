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
---

## Shipment Types

| System ID        | Description                  |
|------------------|------------------------------|
| 1                | Overnight                    |
| 2                | Detain                       |
| 3                | Overland                     |
| 10               | Flyer                        |

## Base URL 
### For Staging
```
https://merchantapistaging.leopardscourier.com/api/temu/
```
### For Production
```
https://merchantapi.leopardscourier.com/api/temu/
```

---
## GET & POST Track Booked Packet

### Description:
This endpoint allows users to track the status of a book packet using a unique identifier. It retrieves the current status and relevant details of the specified book packet.

### REQUEST:
* **Method: POST & GET**
* **URL:** 
```
{BASE_URL}/trackBookedPacket/format/xml/ For 'XML' format
{BASE_URL}/trackBookedPacket/format/json/ For 'JSON' format
```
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
### API Response:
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

The following is a JSON response with Error(s). 
```
{
  "status": 0,
  "error": "string",
  "packet_list": null
}
```
The following is a XML response with Error(s). 
```
<?xml version="1.0" encoding="utf-8"?>
<xml>
	<status>0</status>
	<error>string</error>
	<packet_list/>
</xml>
```

The following is a JSON response without Error(s). 
```
{
  "status": 1,
  "error": 0,
  "packet_list": [
    {
      "booking_date": "dd/mm/YY",
      "track_number": "string",
      "track_number_short": "int",
      "booked_packet_weight": "int",
      "booked_packet_vol_weight_w": "int",
      "booked_packet_vol_weight_h": "int",
      "booked_packet_vol_weight_l": "int",
      "booked_packet_no_piece": "int",
      "booked_packet_collect_amount": "int",
      "booked_packet_order_id": "string",
      "origin_city_name": "string",
      "destination_city_name": "string",
      "invoice_number": "string",
      "invoice_date": "string",
      "shipment_name_eng": "string",
      "shipment_email": "string",
      "shipment_phone": "int",
      "shipment_address": "string",
      "consignment_name_eng": "string",
      "consignment_email": "string",
      "consignment_phone": "int",
      "consignment_phone_two": "int",
      "consignment_phone_three": "int",
      "consignment_address": "string",
      "special_instructions": "string",
      "booked_packet_status": "string",
      "activity_date": "string",
      "status_reamrks": "string",
      /*it will show the receiver name in case of packet delivery and reason if packet is pending/return with any reason*/
      "reverseCN": "string(KI000000001)",
      /*if the tracked numbers is VPC CN, else this will not appear*/
      /*Tracking detail will be in loop*/
      "Tracking Detail": [
        {
          "Status";: "string",
          "Reciever Name": "string",
          "Activity Date": "yyyy-mm-dd",
          "Reason": "string"
        }
      ]
    } /*For more than One Track Numbers below section will be repeated*/,
    {
      "booking_date": "dd/mm/YY",
      "track_number": "string",
      "track_number_short": "int",
      "booked_packet_weight": "int",
      "booked_packet_vol_weight_w": "int",
      "booked_packet_vol_weight_h": "int",
      "booked_packet_vol_weight_l": "int",
      "booked_packet_no_piece": "int",
      "booked_packet_collect_amount": "int",
      "booked_packet_order_id": "string",
      "origin_city_name": "string",
      "destination_city_name": "string",
      "invoice_number": "string",
      "invoice_date": "string",
      "shipment_name_eng": "string",
      "shipment_email": "string",
      "shipment_phone": "int",
      "shipment_address": "string",
      "consignment_name_eng": "string",
      "consignment_email": "string",
      "consignment_phone": "int",
      "consignment_phone_two": "int",
      "consignment_phone_three": "int",
      "consignment_address": "string",
      "special_instructions": "string",
      "booked_packet_status": "string",
      "activity_date": "string",
      "status_remarks": "string",
      /*it will show the receiver name in case of packet delivery and reason, if packet is pending/return with any reason */
      "reverseCN": "string(KI000000001)",
      /*if the tracked numbers is VPC CN, else this will not appear*/
      /*Tracking detail will be shown in loop*/
      "Tracking Detail": [
        {
          "Staus": "string",
          "Reciever Name": "string",
          "Activity Date": "yyyy-mm-dd",
          "Reason": "string"
        }
      ]
    }
  ]
}
```
 
The following is a XML response without Error(s). 
```
<?xml version="1.0" encoding="utf-8"?>
<xml>
	<status>1</status>
	<error>0</error>
	<packetList>
		<item>
			<booking_date>dd/mm/YY</booking_date>
			<track_number>int</track_number>
			<track_number_short>int</track_number_short>
			<booked_packet_weight>int</booked_packet_weight>
			<booked_packet_vol_weight_w>int</booked_packet_vol_weight_w> /* If no value found it will <booked_packet_vol_weight_w/> */ 
 
			<booked_packet_vol_weight_h>int</booked_packet_vol_weight_h> /* If no value found it will <booked_packet_vol_weight_h/> */ 

			<booked_packet_vol_weight_l>int</booked_packet_vol_weight_l> /* If no value found it will <booked_packet_vol_weight_l/> */ 

			<booked_packet_no_piece>int</booked_packet_no_piece>
			<booked_packet_collect_amount>int</booked_packet_collect_amount>
			<booked_packet_order_id>string</booked_packet_order_id> /* If no value found it will <booked_packet_order_id/> */ 

			<origin_city_name>string</origin_city_name>
			<destination_city_name>string</destination_city_name>
			<invoice_number>string</invoice_number>
			<invoice_date>string</invoice_date>
			<shipment_name_eng>string</shipment_name_eng>
			<shipment_email>string</shipment_email>
			<shipment_phone>int</shipment_phone>
			<shipment_address>string</shipment_address>
			<consignment_name_eng>string</consignment_name_eng>
			<consignment_email>string</consignment_email>
			<consignment_phone>int</consignment_phone>
			<consignment_phone_two>int
			</consignment_phone>
			<consignment_phone_three>int
			</consignment_phone>
			<consignment_address>string</consignment_address>
			<special_instructions>string</special_instructions>
			<booked_packet_status>string</booked_packet_status>
			<acitivity_date>string</acitivity_date>
			<status_remarks>string</status_remarks> /* It will show the receiver name in case of packet delivery and reason if packet is pending/return with any reason */ 

			<reverseCN>string(KI000000001)</reverseCN> /* if the tracked numbers is VPC CN, else this will not appear */ 

			<TrackingDetail> /* Tracking detail will be shown in loop */ 

				<item>
					<Status>string</Status>
					<Reciever_Name>string</Reciever_Name>
					<Activity_Date>Date
					</
					<Activity_Date>
						<Activity_Time>Time</Activity_Time>
						<Reason>string</Reason>
					</item>
				</TrackingDetail>
			</item> 
/* For more than One Track Numbers 'item' section will repeated */ 

			<item>
				<booking_date>dd/mm/YY</booking_date>
				<track_number>int</track_number>
				<track_number_short>int</track_number_short>
				<booked_packet_weight>int</booked_packet_weight>
				<booked_packet_vol_weight_w>int</booked_packet_vol_weight_w> /* If no value found it will <booked_packet_vol_weight_w/> */ 

				<booked_packet_vol_weight_h>int</booked_packet_vol_weight_h> /* If no value found it will <booked_packet_vol_weight_h/> */ 

				<booked_packet_vol_weight_l>int</booked_packet_vol_weight_l> /* If no value found it will <booked_packet_vol_weight_l/> */ 

				<booked_packet_no_piece>int</booked_packet_no_piece>
				<booked_packet_collect_amount>int</booked_packet_collect_amount>
				<booked_packet_order_id>string</booked_packet_order_id>
				<origin_city_name>string</origin_city_name>
				<destination_city_name>string</destination_city_name>
				<invoice_number>string</invoice_number>
				<invoice_date>string</invoice_date>
				<shipment_name_eng>string</shipment_name_eng>
				<shipment_email>string</shipment_email>
				<shipment_phone>int</shipment_phone>
				<shipment_address>string</shipment_address>
				<consignment_name_eng>string</consignment_name_eng>
				<consignment_email>string</consignment_email>
				<consignment_phone>int</consignment_phone>
				<consignment_phone_two>int
				</consignment_phone>
				<consignment_phone_three>int
				</consignment_phone>
				<consignment_address>string</consignment_address>
				<special_instructions>string</special_instructions>
				<booked_packet_status>string</booked_packet_status>
				<acitivity_date>string</acitivity_date>
				<stauts_remarks>string</stauts_remarks> /* It will show the receiver name in case of packet delivery and reason if packet is pending/return with any reason */ 

				<reverseCN>string(KI000000001)</reverseCN> /* if the tracked numbers is VPC CN, else this will not appear */ 

				<TrackingDetail> /* Tracking detail will be shown in loop */ 

					<item>
						<Status>string</Status>
						<Reciever_Name>string</Reciever_Name>
						<Activity_Date>Date
						</
						<Activity_Date>
							<Activity_Time>Time</Activity_Time>
							<Reason>string</Reason>
						</item>
					</TrackingDetail>
				</item>
			</packetList>
		</xml> 
```

# POST Book a Packet
## Description:
This resource will be used to book single packet. 

### Staging Links:
```
https://merchantapistaging.leopardscourier.com/api/bookPacket/temu/format/xml/ For 'XML' format
https://merchantapistaging.leopardscourier.com/api/bookPacket/temu/format/json/ For 'JSON' format
```

### Production Links:
```
https://merchantapi.leopardscourier.com/api/bookPacket/temu/format/xml/ For 'XML' format
https://merchantapi.leopardscourier.com/api/bookPacket/temu/format/json/ For 'JSON' format
```
## API REQUEST:
The following is a sample API request using cURL in PHP. 
```
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => 'https://merchantapi.leopardscourier.com/api/bookPacket/temu/format/json',
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => '',
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => 'POST',
  CURLOPT_POSTFIELDS =>'{
    "api_key":"'your_api_key",
    "api_password":"'your_api_password",
    "booked_packet_weight":int, // Weight should in 'Grams' e.g. '2000'
    "booked_packet_no_piece":int, // No. of Pieces should an Integer Value
    "booked_packet_collect_amount": int, // Collection Amount on Delivery
    "booked_packet_order_id": 'string', // Optional Filed, (If any) Order ID of Given Product
    "origin_city": 'string', // 'self' or complete city name like 'Karachi'
    "destination_city": 'string', // 'self' or complete city name like 'Karachi'
    "shipment_type": 'string', // Optional Field (You can keep it empty so it will pick default value i.e. "overnight"), Type Shipment type name here 
    "shipment_id": int, // it must be zero or a specific shipper ID
    "shipper_name": 'string', // 'self' or 'Type any other Name here'. Max 50 characters allowed
    "shipment_email": 'string', // Params: 'self' or 'Type any other Email here'
    "shipment_phone": 'string', // Params: 'self' or 'Type any other Phone Number here', 
    "shipment_address": 'string', // Params: 'self' or 'Type any other Address here'
    "consignee_name": 'string', // Type Consignee Name here 
    "consignment_email": 'string', // Optional Field (You can keep it empty), Type Consignee Email here 
    "consignment_phone": 'string', // Type Consignee Phone Number here 
    "consignment_address": 'string', // Type Consignee Address here 
    "special_instructions": 'string', // Type any instruction here regarding booked packet 
    "return_address": 'string', // Optional Field (You can keep it empty) - If 'return_address' is empty, then the address of shipper will be added as return address
    "return_city" : 'string', // Optional Field (You can keep it empty) - If 'return_city' is empty, then shipper's origin city will be return city 
}',
  CURLOPT_HTTPHEADER => array(
    'Content-Type: application/json'
  ),
));

$response = curl_exec($curl);

curl_close($curl);
echo $response;

```

## API Response
The following is a JSON response with Error(s).
```
{
    "status": 0,
    "error": "string",
    "track_number": null,
    "slip_link": null
}
```
The following is a XML response with Error(s).
```
<?xml version="1.0" encoding="utf-8"?>
<xml>
	<status>0</status>
	<error>string</error>
	<track_number/>
	<slip_link/>
</xml> 
```
The following is a JSON response without Error(s). 
```
{
  "status": 1,
  "error": 0,
  "track_number": "string",
  "slip_link": "string" //Copy this URL in Browser to Get Slip
}
```
The following is a XML response without Error(s). 
```
<?xml version="1.0" encoding="utf-8"?>
<xml>
	<status>1</status>
	<error>0</error>
	<track_number>string</track_number>
	<slip_link>string</slip_link> /* Copy this URL in Browser to Get Slip */ 

</xml> 
```
