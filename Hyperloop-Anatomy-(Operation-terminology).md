#### Stores...

+ are where the state of your App lives. [*more](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Anatomy-Store#state-lives-in-stores)  
+ are the like [**Flux stores**](http://blog.andrewray.me/flux-for-stupid-people/).  
+ should be kept simple and synchronous! [*more](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Anatomy-Store#keep-stores-synchronous-and-simple)

#### Components...

+ are React components written in [**Ruby**](https://www.ruby-lang.org/en/about/)!
+ display the state of the [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores)!
+ also bind user input events to [**Actions**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#actions)!

![](https://docs.google.com/a/catprint.com/drawings/d/1mdRZjCesiRV1i7MZz-tqrgr8Jx6wjRgDzJZM26o8EoM/pub?w=1440&h=1080)

#### Actions...

+ are like [**Flux Actions**](http://blog.andrewray.me/flux-for-stupid-people/) but with the power of [**Trailblazer Operations**](http://trailblazer.to/)
+ update the [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores).
+ can connect to external APIs!
+ can be automatically dispatched or ...
+ can execute complex business logic!
+ can run on the client or server!

#### Models...

+ are **ActiveRecord**(http://guides.rubyonrails.org/active_record_basics.html) models accessible on client and server.
+ are built on [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores) and [**Actions**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#actions).
+ like [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores), should be kept simple and sweet!

#### Policies

+ Protect [**Remote Actions**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#actions) and [**Models**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#models) from unauthorized Access
+ Should be grouped in separate policy files