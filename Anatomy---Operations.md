It is easy to bind user input events in Components.  For example, let's allow the user to select from different cities and add those WorldClocks to the UI dynamically.  

First, we will need a simple static class to return a sample list of locations:

```ruby
class Location
  LOCATIONS = {
    'New York' =>      [40.7128,  -74.0059, 5.hours],
    'London' =>        [51.5074,  -0.1278, 0],
    'Mumbai' =>        [19.0760,  72.8777, 5.hours+30.minutes],
    'Bangkok' =>       [13.7563,  100.5018, 7.hours],
    'Sydney' =>        [-33.8688, 151.2093, 11.hours],
    'San Francisco' => [37.7749,  122.4194, -8],
    'Buenos Aires' =>  [-34.6037, -58.3816, -3]
  ]
  def self.all 
    LOCATIONS
  end
end
```

```ruby
class AddClock < Operation
  param :name
  def execute 
    WorldClock.new params.name, *Locations.all[params.name]
  end
end
```

Now let's define our application:

```ruby
class App < React::Component::Base

  def remaining_locations
    Location.all.keys.select do |location|
      WordClock.all.detect { |clock| clock.name == location }
    end
  end

  def add_clock(name)
    
  end

  def build_select 
    SELECT do
      remaining_locations do |name|
        OPTION(value: name) { name }
      end
    end.on(:change) { |e| add_clock e.value }
  end
    
  render(DIV)
    build_select unless @locations.empty?
    WorldClock.all.each { |clock| DisplayTime clock: clock }
  end
end
```

When we generate the SELECT we bind the change event to the block 
```ruby
{ |e| add_clock e.value }
```
which will remove the selected clock from the `@locations` list, and create a new clock.  WorldClock's `all` method will be updated causing a re-render with the new clock being displayed.