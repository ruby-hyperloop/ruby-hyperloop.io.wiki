# Hyperloop elevator pitch

Hyperloop is an Isomorphic Web Application Framework which allows developers to produce and maintain modern, interactive web applications quickly. Hyperloop includes full access to the entire Rails ecosystem as well as all front end JavaScript libraries including React - all using one language - Ruby. 

The goal of HyperLoop is to allow the developer to write code that is directed toward solving the user's needs in the most straight forward manner, without redundant code, unnecessary APIs, or artificial separation between client and server.

A Hyperloop application is a whole application framework where there is a clear architectural separation between the user interface, routing, models, business logic, policy and authorization. 

This guide will take you through all the main Hyperloop architectural layers.

## Components

We have a DSL which wraps Facebook's React and compiled to JavaScript by Opal. We also have access to the full universe of JavaScript libraries seamlessly from within our Ruby code. Our DSL looks like this:

```ruby
class BookList < React::Component::Base
  render(UL) do
    10.times do |i|
      LI { "Number #{i}" }.on(:click) do
          Alert "You clicked me!"
      end 
    end
  end
end
```

## Models

We have full access to the ActiveRecord models from the client or the server which means we can use the models directly within our Components:

```ruby
class BookList < React::Component::Base
  # Display each book in our catalog 
  render(UL) do
    Book.all.each do |book|
      LI { "Add #{book.name}" }.on(:click) do
           ...
        end
      end 
    end
  end
end
```
