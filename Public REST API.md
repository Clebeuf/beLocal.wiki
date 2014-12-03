# Public REST API
beLocal utilizes a REST API to interface between the database server and the client. This page contains the REST endpoints available for public use. The live API is accessible from `http://belocalvictoria.me:8000/<endpointURL>`. If you are interested in using any of our other endpoints, please contact us at belocalvictoria@gmail.com

## List Markets
Description: Return a list of all markets currently listed on beLocalVictoria.me

Request Types: `GET`

URL: `markets/`

Response format:
```json{
   "id":53,
   "vendors":[  
      {  
         "id":5,
         "company_name":"BeLocal Test User",
         "webpage":"http://beLocalVictoria.me",
         "country_code":null,
         "phone":"(250) 000 - 0000",
         "extension":null,
         "photo":{  
            "id":8,
            "image_url":"http://belocalvictoria.me:80/static/media/vendors/Screen_Shot_2014-11-20_at_10.44.05_AM.png"
         }
      }
   ],
   "address":{  
      "id":55,
      "addr_line1":"1701 Douglas Street",
      "city":"Victoria",
      "zipcode":"V8W 0C1",
      "state":"BC",
      "country":"Canada",
      "latitude":48.429456,
      "longitude":-123.36448,
      "hours":[  
         {  
            "weekday":3,
            "from_hour":"11:00AM",
            "to_hour":"03:00PM"
         }
      ]
   },
   "name":"Victoria Public Market - Indoor Farmers' Market",
   "description":"As a subset of the Victoria Public Market at the Hudson, the year-round weekly indoor farmers' market shows off some of the best local farmers and foodmakers that Victoria has to offer.",
   "total_likes":3,
   "is_liked":null,
   "photo":{  
      "id":53,
      "image_url":"http://belocalvictoria.me:80/static/media/markets/VPMI_G1eileY.jpg"
   },
   "webpage":"http://victoriapublicmarket.com/"
}
```