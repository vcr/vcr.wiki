Usage with [MiniTest](https://github.com/seattlerb/minitest) is very similar to using VCR with [[Shoulda | Usage-with-Shoulda]]. You can insert and eject individual cassettes within `before` and `after` calls. 

    describe 'Something' do
      before do
        VCR.insert_cassette 'something'
      end

      after do
        VCR.eject_cassette
      end

      it "makes an HTTP request" do
         # ...
      end
    end

MiniTest by default will run tests in a random order. Tests which would have otherwise been unaffected by order may now produce false failures due to VCR. If this is the case, it maybe useful to give each test that makes one more HTTP requests their own cassette. This functionality can be achieved with ease using the `__name__` instance method provided by `MiniTest::Unit::TestCase`

    describe 'SomethingElse' do
      before do
        VCR.insert_cassette __name__
        # make HTTP request in before
      end

      after do
        # make HTTP request in after
        VCR.eject_cassette
      end

      it "makes first HTTP request" do
        # ...
      end

      it "makes some more HTTP requests" do
        # ...
      end
    end

This will dynamically produce two cassettes, `test_0001_makes_first_http_request` and `test_0002_makes_some_more_http_requests` respectively. The HTTP requests that are made in the `before` and `after` block will be included within these cassettes. Only tests that actually make HTTP requests will produce a cassette file with this solution. 

While, this solution is somewhat verbose in the amount of cassettes that are generated, it's simplicity and ease may be a worthwhile trade off.