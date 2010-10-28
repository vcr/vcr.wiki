VCR works fine with either [FakeWeb](http://github.com/chrisk/fakeweb) or [WebMock](http://github.com/bblimke/webmock).  Overall, WebMock has more features, and you'll need to use
WebMock if you want to use VCR with an HTTP library besides Net::HTTP.  However, FakeWeb is currently
about three times faster than WebMock, so you may want to stick with FakeWeb if you don't need WebMock's
additional features.  You can see the
[benchmarks](http://github.com/myronmarston/vcr/blob/master/benchmarks/http_stubbing_libraries.rb) for
more details.

You do not need to directly interact with either FakeWeb or WebMock.  VCR will take care of disallowing
http connections when no cassette is inserted, and it will clean up all stubs/registrations when a cassette
is ejected.  If you ever decide to switch HTTP stubbing libraries, you'll just have to update the VCR config
setting.
