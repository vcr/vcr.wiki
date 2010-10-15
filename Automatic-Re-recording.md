Over time, your [[cassettes]] may get out-of-date.  APIs change and sites you scrape get updated.  VCR provides
a facility to automatically re-record your cassettes.  You enable re-recording using the
`:re_record_interval` option:

```ruby
  A_WEEK = 7 * 24 * 60 * 60 # or use 7.days if you're using ActiveSupport

  VCR.use_cassette('my_cassette', :re_record_interval => A_WEEK) do
    # make an HTTP request
  end
```

If the cassette file was last modified more than 7 days ago, VCR will use the `:all` [[record mode | record modes]] (regardless
of the configured record mode) to allow new HTTP requests and record them.  VCR will check to make sure you
have an internet connection before doing this, so if you are running the tests without one, the automatic
re-recording will not kick in.