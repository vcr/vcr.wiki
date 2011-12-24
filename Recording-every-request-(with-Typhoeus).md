**Note**: this is only necessary on VCR 1.x.  With VCR 2, you can use the new [around\_http\_request](https://www.relishapp.com/myronmarston/vcr/docs/hooks/around-http-request-hook) to get the same behavior, without needing to monkey patch anything.

If you would like to record every request that is made without needing wrapping each request in a VCR cassette you will most probably have to monkey patch the HTTP library you are using within your application.

Here is an example Ruby on Rails patch that can be used with Typhoeus to record each request.

``` ruby
    module Typhoeus
      class Request
        class << self
          def run_with_cassette(url, params)
            # Determine the name of the cassette file to record the API into.
            cassette = case url
            when /people/ then "people"
            when /posts/ then "post"
            else
              "default"
            end
            VCR.use_cassette(cassette) do
              run_without_cassette(url, params)
            end
          end
          alias_method_chain :run, :cassette
        end
      end 
    end
```

If you aren't a big fan of monkey patching your HTTP library you might want to look into switching to [Faraday](https://github.com/technoweenie/faraday) which provides some nice hooks so you can wrap each request. Check out the [Faraday cucumber steps](http://relishapp.com/myronmarston/vcr/v/1-7-0/dir/middleware/faraday-middleware) to get more information on how to implement this