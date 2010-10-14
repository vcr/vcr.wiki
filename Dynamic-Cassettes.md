VCR's default recording and replaying is static.  The exact response that is initially recorded will
be replayed for all future requests.  Usually this is fine, but in some cases you need something more
dynamic.  You can use [[ERB|http://www.ruby-doc.org/stdlib/libdoc/erb/rdoc/]] for this.

Enable ERB evaluation of a cassette using the `:erb` option:

    VCR.use_cassette('user-subscription', :erb => true) do
      # do something that makes an HTTP request
    end

You can use variables in your cassette's ERB by passing a hash:

  VCR.use_cassette('user-subscription', :erb => true) do
    # do something that makes an HTTP request
  end

You can use variables in your cassette's ERB by passing a hash:

  VCR.use_cassette('user-subscription', :erb => { :user => User.last }) do
    # do something that makes an HTTP request
  end

In your cassette:

  request: !ruby/struct:VCR::Request 
    method: :get
    uri: http://some-domain.com:80/users/<%= user.id %>
    body: 
    headers: 
    ...
  response: !ruby/struct:VCR::Response 
    ...
    body: Hello, <%= user.name %>!

