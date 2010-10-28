Install [[bundler | http://gembundler.com/]] and use it to install all the development dependencies:

```console
  gem install bundler
  bundle install
```

You should be able to run the tests now:

```console
  rake
```

VCR uses [[RSpec 2 | http://github.com/rspec/rspec]] for unit tests.  The specs are written in a very "focused" style, where each spec is concerned only with exercising the object under test, using mocks as necessary.  You can run the specs using `rake spec`.

[[Cucumber | http://cukes.info/]] is used for end-to-end full stack integration tests.  VCR has a single cucumber suite that can be run with different HTTP stubbing libraries and different HTTP libraries.  Here are a few of the tasks (use `rake -T` to view a full list):

```console
   rake features:webmock:httpclient # run the cukes using WebMock and HTTPClient
   rake features:webmock # run the cukes using WebMock and each of the HTTP libraries supported by WebMock
   rake features:fakeweb  # run the cukes using FakeWeb
```

Note that even though test suites generally shouldn't have dependencies on external HTTP requests, VCR does...because it needs to test that it's HTTP functionality works :).  However, HTTP requests are limited to example.com since that's unlikely to change and, as a static page, will probably not go down.