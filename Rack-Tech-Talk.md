# What is Rack?

1. Ruby web server interface (http://rack.github.io/)
2. Wrapper for the NET::Http ruby library (https://ruby-doc.org/stdlib-2.4.1/libdoc/net/http/rdoc/Net/HTTP.html)
3. A set of convention for implementing a web server with minimal setup

# How do you implement a Rack Application?

1. Install rack (`gem install rack`)
2. Put a config.ru file in a directory
3. Call `run` on an object that responds to the `call(env)`
4. Return a structure of: `[HTTP_STATUS, {headers}, [response_body]]` (headers and body must respond to `each(&block)`)
5. Start the server with `rackup`

# What is Rack Middleware?

1. A component that sits between the client and the server
2. A convention defined within **Rack**
3. An interface into Request -> Response lifecycle of a Rack application

# How do you implement for Rack Middleware?

1. Create a ruby class that that takes an `app` as the first arg in the `initialize` method
2. Class must respond to `call(env)`
3. `call` method should return a modified version of the rack response array. If not, it’s a **noop**
4. `use` the middleware class within you Rack application. This can be done using several methods

# How does Rails use Rack Middleware?
1. You can view current middleware with `bundle exec rake middleware`
2. Rails has a default set of middleware that is loaded into the application (https://github.com/rails/rails/blob/c861decd44198f8d7d774ee6a74194d1ac1a5a13/railties/lib/rails/application/default_middleware_stack.rb#L12)
3. 3rd party gems can inject middleware into the Rails request -> response cycle (Warden, OmniAuth do this)
https://github.com/arunagw/omniauth-twitter/blob/master/lib/omniauth/strategies/twitter.rb
https://github.com/omniauth/omniauth/blob/598bc62d96543f9649cdd7ed044c9318daf857f5/lib/omniauth/strategy.rb#L175

4. You can add your own custom middleware via the `config` interface in `application.rb` (or `environments/*`)

# Adding a custom Rack middleware to Rails

1. in your `application.rb` or `environments/*` you can call:
    1. `config.middleware.use "MiddlewareClass"`
    2. OR
    3. `config.middleware.insert_before 0, "MiddlewareClass"`
    4. OR
    5. `config.middleware.insert_after 0, "MiddlewareClass"`
    6. See example 

# Some real life use cases for Rack

1. Authentication header handling for internal API (See example code)
2. Injecting custom params into the params hash
3. Adding custom text into your response body


# Anatomy of the Rails boot process

1. Run bundler/setup against Gemfile
2. Load and run 'rails/all' (all the Rails code)
3. Bundler.require(*Rails.groups) #Require the gems listed in Gemfile
4. Define YourApp::Application namespace, which inherited from Rails::Application
5. Rails.application.initialize!
6. run Rails.application

# For Fun
Rack code that executes when you run `rails server`:
https://github.com/rails/rails/blob/3fc489fff9f203e9937b06aec949042af0d45c29/railties/lib/rails/commands/server/server_command.rb#L124