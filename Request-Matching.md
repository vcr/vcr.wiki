In order to properly replay previously recorded requests, VCR must match new HTTP requests to a previously
recorded one.  By default, it matches on HTTP method and URI, since that is usually deterministic and
fully identifies the resource and action for typical RESTful APIs.  In some cases (such as a SOAP webservice)
this may not work so well, and VCR allows you to customize how requests are matched.

[[Cassettes]] take a `:match_requests_on` option that expects an array of request attributes to match on.
Supported attributes are:

* `:method`: The HTTP method (i.e. GET, POST, PUT or DELETE) of the request.
* `:uri`: The full URI of the request.
* `:host`: The host of the URI.  You can use this (alone, or in combination with `:path`) as an alternative
  to `:uri` to cause VCR to match  the host specifcially (using an internally defined Regex).
* `:path`: The path of the URI.  You can use this (alone, or in combination with `:host`) as an alternative
  to `:uri` to cause VCR to match the path specifcially (using an internally defined Regex).
* `:body`: The body of the request.
* `:headers`: The request headers.

By default, VCR uses a `:match_requests_on` option like:

```ruby
  :match_requests_on => [:uri, :method]
```

If you want to match on another attribute, just add it to the array:

```ruby
  :match_requests_on => [:uri, :method, :body]
```
Note that FakeWeb cannot match on `:body` or `:headers`.  In general, it is recommended that you configure
your cassettes to match on the most specific set of attributes that is deterministic.

### Matching XML or JSON Requests by Body
When ActiveResource serializes models into XML or JSON, the order in which the attributes appear in the resulting document is not deterministic. This may result in false mismatches of request bodies. To prevent this problem from occurring, you can use a `before_playback` hook in your VCR configuration file to modify the body object used to stub HTTP requests. VCR by default will represent the body using a string. You can parse that string into a hash, which WebMock can correctly use to match XML and JSON bodies. This is an example of how to configure the `before_playback` hook:

```ruby
  VCR.config do |c|
    c.cassette_library_dir     = 'features/support/cassettes'
    c.stub_with                :webmock
    c.before_playback do |i|
      unless i.request.body.nil?
        hash = Hash.from_xml(i.request.body)
        i.request.body = hash
      end
    end
  end
```

For more information about VCR's hooks check [[http://relishapp.com/myronmarston/vcr/v/1-8-0/dir/configuration/hooks]]