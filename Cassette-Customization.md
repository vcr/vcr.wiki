[[Cassettes]] are stored as simple plain text YAML files and can easily be edited to suit your needs.  One common need
is for a particular request to be stubbed using a regex rather than the raw URL.  This is handy for URLs that contain
non-deterministic portions (such as timestamps)--since the URL will be a bit different each time, the URL from the
recorded request will not match the URL for future requests.  You can simply change the URL to the YAML of the
appropriate regex.

Figure out the yaml in irb:

```irb
  >> require 'yaml'
  => true
  >> puts /example\.com\/\d+/.to_yaml
  --- !ruby/regexp /example\.com\/\d+/
```

Edit your cassette file:

```yaml
  request: !ruby/struct:VCR::Request 
    method: :get
    uri: !ruby/regexp /example\.com\/\d+/
    body: 
    headers: 
```

Note that it may be simpler (and better!) to use the [[:match_requests_on | Request Matching ]] cassette option with `:host` and/or `:path`,
as that gives you a a URL regex without the need to manually edit the cassette file.  If you do change a url to a regex
in a cassette file, VCR will use it, regardless of the `:match_requests_on` setting.
