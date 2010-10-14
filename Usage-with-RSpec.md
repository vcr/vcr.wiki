If you're using RSpec, you can use a special macro provided by VCR:

```ruby
  describe MyApiClient do
    context "create" do
      # Pass use_vcr_cassette the same args you would pass VCR.use_cassette.
      use_vcr_cassette "my_api_client/create", :record => :new_episodes

      it "makes an HTTP request"
      it "makes another HTTP request"
    end

    context "destroy" do
      # You can leave off the cassette name and it will be inferred from the example group
      # descriptions--in this case "MyApiClient/destroy".
      # You can also leave off the options hash--the configured default options will be used.
      use_vcr_cassette :record => :new_episodes, :match_requests_on => [:uri, :method, :body]

      it "makes an HTTP request"
      it "makes another HTTP request"
    end
  end
```

To use this, you need to configure RSpec to make `use_vcr_cassette` available as a macro.

For RSpec 1:


```ruby
  require 'vcr'

  Spec::Runner.configure do |c|
    c.extend VCR::RSpec::Macros
  end
```

For RSpec 2:

```ruby
  require 'vcr'

  RSpec.configure do |c|
    c.extend VCR::RSpec::Macros
  end
```