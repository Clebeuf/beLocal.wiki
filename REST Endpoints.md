# Rest Endpoints
BeLocal utilizes a REST API to interface between the database server and the client. This page contains the REST enpoints available. 

## Add Vendors
Request Types: `POST`

URL: `vendor/add/`

JSON/Serializer Fields: `{user, company_name, webpage, country_code, phone, extension, address, description}`

## Get, Edit or Delete Current Vendor
Request Types: `GET, PATCH, DELETE`

URL: `vendor/`

JSON/Serializer Fields: `{user, company_name, webpage, country_code, phone, extension, photo, address, description, total_likes, is_liked}`

## Get Vendor details
Request Types: `POST`

URL: `vendor/details/`

JSON/Serializer Fields: `{vendor, locations, markets, products}`

## Add Vendor's photo
Request Types: `POST`

URL: `vendor/photo/add`

JSON/Serializer Fields: `{image}`

## Add Seller Locations
Request Types: `POST`

URL: `vendor/location/add/`

JSON/Serializer Fields: `{id, address, name, date, vendor, email, phone, description}`

## Get Seller Locations
List all the locations for the current user
Request Types: `GET`

URL: `vendor/location/list/`

## Get Location Details and Modify Locations
Request Types: `PATCH, GET`

URL: `vendor/location/<location_id>/`

JSON/Serializer Fields: `{id, address, name, date, vendor, email, phone, description}`

## Delete Vendor Locations
Request Types: `POST`

URL: `vendor/location/delete/`

JSON/Serializer Fields: `{action}`

## View Vendor's market locations
Request Types: `GET`

URL: `vendor/markets/list/`

JSON/Serializer Fields: `{vendors, address, name, description}`

## View Available Vendor's market locations
Request Types: `GET`

URL: `vendor/markets/available/`

JSON/Serializer Fields: `{vendors, address, name, description}`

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
