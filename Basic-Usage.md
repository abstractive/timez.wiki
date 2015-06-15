#Welcome to the timez wiki!

##Basic Usage

First of all Register on [timezonedb](http://timezonedb.com/register) to get your key to access the API.

**Get Time by time zone,**
```ruby
time = Timez.get_time('Asia/Colombo', 'YOUR_API_KEY')
```

Here is the time zone list, [time zone list](http://timezonedb.com/time-zones)

**Get Time by location,**
```ruby
time = Timez::Location.get_time('LATITUDE', 'LONGITUDE', 'YOUR_API_KEY')
```

**Get Time as XML,**
```ruby
time = Timez::XML.get_time('Asia/Colombo', 'YOUR_API_KEY')
```