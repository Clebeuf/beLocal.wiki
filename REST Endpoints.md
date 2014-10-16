# Rest Endpoints
BeLocal utilizes a REST API to interface between the database server and the client. This page contains the REST enpoints available. 

## Adding Vendors
Request Types: `POST`

URL: `vendor/add/`

JSON/Serializer Fields: `{user, company_name, webpage, country_code, phone, extension, adress}`

## Modifying, Editing or Deleting Current Vendor
Request Types: `GET, POST, DELETE`

URL: `vendor/`

JSON/Serializer Fields: `{user, company_name, webpage, country_code, phone, extension, address}`

## Adding Seller Locations
Request Types: `POST`

URL: `vendor/location/add/`

JSON/Serializer Fields: `{id, address, name, start_time, end+time, vendor, email, phone, description}`

## Get Seller Locations
List all the locations for the current user
Request Types: `GET`

URL: `vendor/location/list/$`

## Get Location Details and Modify Locations

Request Types: `PATCH, GET`

URL: `vendor/location/<location_id>/`

## Add Product
Request Types: `POST`

URL: `vendor/products/add/`

JSON/Serializer Fields: `{id, name, description, vendor, photo, stock}`

## Edit Product
Request Types: `GET, PATCH`

URL: `vendor/products/<product_id>/`

JSON/Serializer Fields: `{id, name, description, vendor, photo, stock}`

## Get Current Vendor's Products
Request Types:`GET`

URL: `vendor/products/list/`

## Get Trending Products
Request Types:`GET`

URL: `products/trending/`

## Get Markets
Request Types: `GET`

URL: `markets/`

## View Market Info of Given ID
Request Types:
`GET`

URL: `markets/<market_id>`

## Get Vendors
Request Types: `GET`

URL: `vendors/`
