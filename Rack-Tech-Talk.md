# What is Rack?
  Ruby web server interface
  Wrapper for the NET::Http ruby library
  A set of convention for implementing a web server with minimal setup

# How do you implement a Rack Application?
  1. Install rack
  2. Put a config.ru file in the directory of your app
  3. Call `run` on an object that response to call
  4. Return from `call` a structure of
      [HTTP_STATUS, {headers}, [response_body]] (body must respond to each)
      OR
      Rack::Request, which also provides query string parsing and multipart handling.
      Rack::Response, for convenient generation of HTTP replies and cookie handling.
  5. Start the server with `rackup`

# What is Rack Middleware?
  1.  A convention defined within the Rack gem
  2. An interface into Request -> Response lifecycle of a Rack application

#How do you implement for Rack Middleware?

  1. Create a ruby class that that takes an `app` as the first arg in the `initialize` method
  2.  Class must respond to `call(env)`
  3. `call` method should return a modified version of the rack response array
        If not, it’s a noop
  5. `use` the middleware class within you Rack application. This can be done using several methods

# How does Rails use Rack Middleware?
  View current middleware with `bundle exec rake middleware`

# Anatomy of the Rails boot process
  1. Run bundler/setup against Gemfile
  1. Load and run 'rails/all' (all the Rails code)
  1. Bundler.require(*Rails.groups) #Require the gems listed in Gemfile
  1. Define YourApp::Application namespace, which inherited from Rails::Application
  1. Rails.application.initialize!
  1. run Rails.application

  https://github.com/rails/rails/blob/3fc489fff9f203e9937b06aec949042af0d45c29/railties/lib/rails/commands/server/server_command.rb#L124
Adding a custom Rack middleware to Rails

Some real life use cases for Rack


/Users/ahtunecore/.rbenv/versions/2.2.6/lib/ruby/gems/2.2.0/gems/rack-2.0.1/lib/rack/builder.rb
/Users/ahtunecore/.rbenv/versions/2.2.6/lib/ruby/gems/2.2.0/gems/rack-2.0.1/lib/rack/server.rb