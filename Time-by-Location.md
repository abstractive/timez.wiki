#Time by Location

**Get JSON response as a JSON Dictionary**

_Request_
```ruby
time = Timez::Location.get_time('LATITUDE', 'LONGITUDE', 'YOUR_API_KEY')
```
_Response_
```ruby
{"status"=>"OK", "message"=>"", "countryCode"=>"BJ", "zoneName"=>"Africa/Porto-Novo", "abbreviation"=>"WAT", "gmtOffset"=>"3600", "dst"=>"0", "timestamp"=>1434391632}
```
---
**Get UTC time**

_Request_
```ruby
time = Timez::Location.get_time_utc('LATITUDE', 'LONGITUDE', 'YOUR_API_KEY')
```
_Response_
```ruby
2015-06-15 18:09:16 UTC
```
---
**Get time from timestamp**

_Request_
```ruby
time = Timez::Location.get_time_zone('LATITUDE', 'LONGITUDE', 'YOUR_API_KEY')
```
_Response_
```ruby
2015-06-15 23:40:22 +0530
```
---
**Get timestamp**

_Request_
```ruby
time = Timez::Location.get_time_zone('LATITUDE', 'LONGITUDE', 'YOUR_API_KEY')
```
_Response_
```ruby
1434391952
```
---