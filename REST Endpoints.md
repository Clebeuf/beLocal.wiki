# Rest Endpoints
BeLocal utilizes a REST API to interface between the database server and the client. This page contains the REST enpoints available. 

## Adding Vendors
Request Types: `POST`

URL: `/vendor/add/`

Serializer Fields
`{user, company_name, webpage, country_code, phone, extension, adress}`

## Modifying, Editing or Deleting Current Vendor
Request Types: 
`GET, POST, DELETE`

URL: 
`vendor/`

JSON/Serializer Fields
`{user, company_name, webpage, country_code, phone, extension, address}`

## Adding Seller Locations
Request Types: 
`POST`

URL: 
`vendor/location/add/`

JSON/Serializer Fields
`{id, address, name, start_time, end+time, vendor, email, phone, description}`

## List Seller Locations
List all the locations for the current user
Request Types:
`GET`

URL:
`vendor/location/list/$`

## Get Location Details and Modify/Delete Locations

Request Types: 
`PATCH, GET`

URL:
`vendor/location/<location_id>/`







