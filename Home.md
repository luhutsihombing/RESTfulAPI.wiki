Welcome to the RESTfulAPI wiki!
- develop with Laravel Framework 5.5.19
- clone from https://github.com/luhutsihombing/RESTfulAPI.git
- clone to local server. if use os windows and xampp server clone to .../path/xampp/htdocs/
- Run CMD and active in path file result clone : .../path/xampp/htdocs/
- type in the CMD : "php artisan serve --port=8080"
- Laravel development server started: <http://127.0.0.1:8080>
- now open browser : http://127.0.0.1:8080 (only GET)
- http://127.0.0.1:8080/api/distance/calc (POST) ==> get Distance and Duration
- to test method POST use Postman, post parameter example : 
 
{"origin":[{
"latitude":"-6.2017815",
"longitude":"106.79848359"
}
],"destionation":[{
"latitude":"-6.23408989",
"longitude":"106.8241852"
}
], "vehicle": [
     {
         "type":"motorcycle",
         "distance_per_litre":25,
         "price_per_litre":6500         
    }      
   ]
}