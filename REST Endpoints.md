# Rest Endpoints
BeLocal utilizes a REST API to interface between the database server and the client. This page contains the REST enpoints available. 

## Add Vendors
Request Types: `POST`

URL: `vendor/add/`

JSON/Serializer Fields: `{user, company_name, webpage, country_code, phone, extension, address, description}`

## Edit Current Vendor
Request Types: `PATCH`

URL: `vendor/`

JSON/Serializer Fields: `{user, company_name, webpage, country_code, phone, extension, photo, address, description}`

## Delete Current Vendor
Request Types: `DELETE`

URL: `vendor/`

## Get Current Vendor
Request Types: `GET`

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

## Get Vendors
Request Types: `GET`

URL: `vendors/`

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
Request Types: `PATCH`

URL: `vendor/products/<product_id>/`

JSON/Serializer Fields: `{id, name, description, vendor, photo, stock}`

## Delete Product
Request Types: `DELETE`

URL: `vendor/products/delete/`

JSON/Serializer Fields: `{id, action}`

## Get Product Details
Request Types: `GET`

URL: `vendor/products/<product_id>/`

JSON/Serializer Fields: `{id, name, description, vendor, photo, stock, total_likes, is_liked}`

## Update Product's stock
Request Types: `POST`

URL: `vendor/products/stock/`

JSON/Serializer Fields: `{product_id, value}`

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
Request Types:`GET`

URL: `markets/<market_id>`

## Join a Market
Request Types:`GET`

URL: `markets/join/`

JSON/Serializer Fields: `{market_id}`

## Leave a Market
Request Types:`GET`

URL: `markets/leave/`

JSON/Serializer Fields: `{market_id}`

## Like an item
Request Type: `POST`

URL: `like/<content_type>/<id>/`

JSON/Serializer Fields: `{total_likes}`

## Unlike an item
Request Type: `DELETE`

URL: `like/<content_type>/<id>/`

JSON/Serializer Fields: `{total_likes}`

## Search product
Request Type: `GET`

URL: `search/products`

JSON/Serializer Fields: `{q}`

## Search vendor
Request Type: `GET`

URL: `search/vendors`

JSON/Serializer Fields: `{q}`