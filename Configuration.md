```ruby
  require 'vcr'

  VCR.config do |c|
    c.cassette_library_dir     = 'fixtures/cassette_library'
    c.stub_with                :webmock
    c.ignore_localhost         = true
    c.default_cassette_options = { :record => :none }
  end
```

This can go pretty much wherever, as long as this code is run before your tests, specs or scenarios.  I tend
to put it in `spec/support/vcr.rb`, `test/support/vcr.rb` or `features/support/vcr.rb`.  You can set the following
configuration options:

* `cassette_library_dir`: VCR will save the [[cassette|Cassettes]] YAML files to this directory.  If you are using Rails 3 and
  ActiveRecord YAML fixtures, you will probably want to avoid putting VCR cassettes in a sub-directory of
  `#{Rails.root}/test/fixtures`.  Rails will assume your cassette YAML files are ActiveRecord fixtures and raise an
  error when the content doesn't conform to its expectations.
* `stub_with`: Which http stubbing library to use.  Currently `:typhoeus`, `:fakeweb` and `:webmock` are supported.
  VCR will automatically configure FakeWeb/WebMock for you; all you need to do is specify it here.  In fact, this is one of the benefits of VCR: it makes it easy to switch to a different HTTP stubbing library by abstracting away the interface.  You can use `:typhoeus` standalone or together with `:fakeweb` or `:webmock`.  Note that earlier versions of VCR automatically detected which stubbing library to use - this is no longer done and this option must be specified.
* `ignore_localhost`: Defaults to false.  This is particularly useful for using VCR with [[Capybara | Usage with Capybara]].  Setting it true does the following:
    * Localhost requests will proceed as normal.  The "Real HTTP connections are disabled" error will not occur.
    * Localhost requests will not be recorded.
    * Previously recorded localhost requests will not be replayed.
* `default_cassette_options`: The default options for your [[cassettes]].  These will be overridden by any options you
  set on each individual cassette.
