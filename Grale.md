
((* What is Grape?*))

Grape is a REST-like API framework for Ruby. It's designed to run on Rack or complement existing web application frameworks such as Rails and Sinatra by providing a simple DSL to easily develop RESTful APIs. It has built-in support for common conventions, including multiple formats, subdomain/prefix restriction, content negotiation, versioning and much more.
 
## Benefits of using Grape

Starting off with the positives: grape is great a creating and maintaining documentation. Since the documentation is generated, all of the code is self-documenting and you don’t have to maintain separate API documentation files.
Because grape has its own DSL, it makes creating APIs easy to read and understand. This makes the code base easier to maintain for future improvements. 
Grape gives you a uniform way to control API HTTP Headers. Rather than having to roll your own classes to manage the response headers, grape makes it easy to set them.
 
 
## Cons of using Grape

Because grape is independent of rails, it takes a bit of finagling for it to play well with rails. You have to manually include rails libraries like ActiveRecord or ActiveSupport. Since there is no ActiveSupport, it makes caching responses more difficult than it should be.
Because grape has its own DSL, there is a bit of a learning curve to understand how it wants you to create an API. If you have a firm understanding of ruby, it shouldn’t be that difficult for you to pick up, but it definitely takes a bit of getting used to.
 
## Installation

Ruby 2.4 or newer is required.
Grape is available as a gem, to install it just install the gem:
gem install grape

If you're using Bundler, add the gem to Gemfile.
gem 'grape'

Run bundle install.
 
Basic Usage

Grape APIs are Rack applications that are created by subclassing Grape::API. Below is a simple example showing some of the more common features of Grape.
 
```module Badi
   Class API < Grape::API
    format :json
    content_type :json,

    include Badi::V1::ExceptionsHandler

    mount Badi::Health
    mount Badi::V1::Rooms
    mount Badi::V1::Locations
  end
end```

