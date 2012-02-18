This is a list of common matcher patterns that you might want to use.  Note that custom request matchers are only supported on VCR 2.0.0.beta1 and above.  See [this blog post](http://myronmars.to/n/dev-blog/2011/10/custom-request-matchers-in-vcr-2-0) for information about them.

Please feel free to add your own, if you feel others could use it.

# Body with ignored order

This matcher allows you to match against the body of your requests, but ignore the order in which the body-elements are sent.

This is useful if you use a HTTP library that accepts a Hash of body-elements, which would result in the body-part of the request becoming unpredictable and therefore might cause VCR to recognize it as a new request.

    VCR.configure do |c|
      c.register_request_matcher :body do |request1, request2|
        body1 = request1.body.split('&')
        body2 = request2.body.split('&')
        (body1 - body2).empty?
      end
    end