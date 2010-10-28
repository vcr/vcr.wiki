To use VCR with Test::Unit, simply wrap the code in your test method in a `VCR.use_cassette` block:

```ruby
VCR.use_cassette('the name of your cassette', :record => :new_episodes) do
  # do something that makes an HTTP request
end
```

Here's a complete Test::Unit example:

```ruby
require 'test/unit'
require 'vcr'

VCR.config do |c|
  c.cassette_library_dir = 'fixtures/vcr_cassettes'
  c.http_stubbing_library = :fakeweb # or :webmock
end

class VCRTest < Test::Unit::TestCase
  def test_example_dot_com
    VCR.use_cassette('example', :record => :new_episodes) do
      response = Net::HTTP.get_response(URI.parse('http://example.com/'))
      assert_match /You have reached this web page by typing.*example\.com/, response.body
    end
  end
end
```

