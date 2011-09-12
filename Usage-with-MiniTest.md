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

It's possible to easily integrate VCR with MiniTest dynamically. This technique will produce a cassette for each test that makes one more HTTP requests. The functionality is achieved by using the `__name__` instance method provided by `MiniTest::Unit::TestCase`.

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

This will dynamically produce two cassettes, `test_0001_makes_first_http_request` and `test_0002_makes_some_more_http_requests` respectively. The HTTP requests that are made in the `before` and `after` block will also be included within these cassettes. Only tests that actually make HTTP requests will produce a cassette file with this solution. 

Since MiniTest will run tests in a random order, tests which would have otherwise been unaffected by order may now produce false failures due to VCR. This technique is especially useful if this is the case with your tests since each test will have it's own isolated cassette to work with.

While, this solution is somewhat verbose in the amount of cassettes that are generated, it's simplicity and ease may be a worthwhile trade off.