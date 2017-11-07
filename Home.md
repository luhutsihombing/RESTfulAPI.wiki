Welcome to the RESTfulAPI wiki!
- develop with Laravel Framework 5.5.19
- clone from https://github.com/luhutsihombing/RESTfulAPI.git
- clone to local server. if use os windows and xampp server clone to .../path/xampp/htdocs/
- Run CMD and active in path file result clone : .../path/xampp/htdocs/
- type in the CMD : "php artisan serve --port=8080"
- Laravel development server started: <http://127.0.0.1:8080>
- now open browser : http://127.0.0.1:8080
- to test method POST use Postman, post parameter example : 
 
_{"origin":[{_
_"latitude":"-6.2017815",_
_"longitude":"106.79848359"_
_}_
_],"destionation":[{_
_"latitude":"-6.23408989",_
_"longitude":"106.8241852"_
_}_
_], "vehicle": [_
     _{_
         _"type":"motorcycle",_
         _"distance_per_litre":25,_
         _"price_per_litre":6500         _
    _}      _
   _]_
_}_