Cassettes are the medium to which VCR records HTTP interactions, and the medium from which it replays them.  

Between test runs, cassettes are stored on disk as YAML files in the [[configured | Configuration]] cassette library directory.  The YAML files contain all of the request and response data and look like this:

```yaml
--- 
- !ruby/struct:VCR::HTTPInteraction 
  request: !ruby/struct:VCR::Request 
    method: :get
    uri: http://some-domain.com:80/path/to/something?query=params
    body: 
    headers: 
      accept: 
      - "*/*"
  response: !ruby/struct:VCR::Response 
    status: !ruby/struct:VCR::ResponseStatus 
      code: 200
      message: OK
    headers: 
      content-type: 
      - text/html; charset=UTF-8
      content-length: 
      - "16"
    body: <some>xml</some>
    http_version: "1.1"
```

To use a cassette, simply insert it into VCR, and eject it at some later point:

```ruby
VCR.insert_cassette('my_cassette', :cassette => :options)
# ... make an HTTP request
VCR.eject_cassette # you _must_ eject every cassette.
```

In most cases, you can simply use the block form, which takes care of ejecting the cassette for you:

```ruby
VCR.use_cassette('my_cassette', :cassette => :options) do
  # ... make an HTTP request
end
```

The first argument specifies the cassette name, and maps directly to the cassette's file name on disk.  The last, optional argument is a hash of cassette options (described below).

While a cassette is in use, new HTTP requests (or "new episodes", as VCR calls them) either get
recorded, or an error will be raised, depending on the cassette's [[record mode | Record Modes]].  When you use
a cassette that contains previously recorded HTTP interactions, it registers them with the http stubbing
library of your choice (i.e. [[FakeWeb or WebMock | FakeWeb or WebMock?]]) so that HTTP requests get the recorded response.

Each cassette acts a bit like a sandbox: it has an effect on HTTP requests during the current test while it
is inserted, but has no effect on the rest of your test suite.

Cassettes can be configured with a few options:

* `:record`: Specifies a [[record mode|Record Modes]] for this cassette.
* `:erb`: Used for [[dynamic cassettes]].
* `:match_requests_on`: An array of [[request attributes to match on | Request Matching]].
* `:re_record_interval`: Controls [[automatic re-recording]] of the cassette.
