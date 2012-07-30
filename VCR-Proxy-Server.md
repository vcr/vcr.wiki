I've had the idea for a while to build a VCR proxy server, either as an extra gem that builds on top of VCR (e.g. `vcr-proxy`) or as an extra piece within the VCR gem itself.  There are a lot of different directions this could go, so I want to solicit feedback from VCR users before beginning any work on it.

For now, if you have any feedback on this, please add your thoughts at the bottom of this document.

## Problems the proxy server may solve

* As @jonleighton [has pointed out](https://twitter.com/jonleighton/status/227340874395295745), VCR relies pretty extensively on monkey patching to do its thing, at least if you use either FakeWeb or WebMock (as most people do). VCR can operate virtually monkey-patch free if you use it with Faraday, Excon or Typhoeus, as those libraries provide public APIs that VCR can use.  It'd be great to remove the dependency on monkey-patched code.
* VCR only works for ruby, and it only works for some HTTP libraries (although, at this point, it works for most ruby HTTP libraries). There have been [frequent](http://stackoverflow.com/questions/7802499/node-js-testing-with-vcr) [questions](http://stackoverflow.com/questions/7781881/java-alternative-for-rubys-vcr) asking about ports of VCR in other languages since it's such a useful tool for testing HTTP-dependent code.

I think a VCR proxy server is a promising potential way to solve both of these problems.  The proxy server could be used by any HTTP client, including those in other languages, and it wouldn't need any monkey patching at all.

Currently, VCR has some tooling that makes it possible to build your own proxy server (e.g. the VCR rack middleware), but that still takes a fair amount of work.  I'd like to make it trivial to use a VCR proxy server.

## Open Questions / Discussion

1. How should the proxy server know what cassette to use?  There are two basic ways we could do it here:
  1. **Internal** configuration -- when the proxy server receives a request it can select a cassette on the fly, based on some criteria or a callback or whatever.  This is similar to how you can use the [around_http_request hook](https://www.relishapp.com/myronmarston/vcr/v/2-2-4/docs/hooks/around-http-request-hook) to use a cassette for a particular HTTP request based on the HTTP request using a block callback.
  2. **External** configuration -- this is the typical way VCR is used: in your test suite, external from the HTTP request itself, you insert a cassette, and any HTTP requests that are made while the cassette is inserted use it.
2. What should the API to start the proxy server be?  Again, there's a couple possibilities here:
  1. **An executable** -- The gem could ship with an executable that starts the the proxy server. It would presumably accept options for things like what port to run on, as well as the path to a configuration file (which would probably be a simple be a ruby file).
  2. **A ruby class** -- Something like `VCR::ProxyServer.start(:port => 5000)`.
3. Should this be part of the VCR gem or a separate gem?
4. What HTTP server libraries should the proxy server use?  Just Rack/WeBrick? Thin? Something else?

I'm not sure which way the proxy server could work.  It seems to me that in the test suite of a ruby project, a developer would probably want to launch the proxy server in a separate thread, and control the cassettes it uses externally (similar to how VCR is used now). In the context of a non-ruby project, it would probably be more convenient to launch the proxy server in its own process using an executable, and pass the executable the path to a ruby file that configures cassettes based on a callback that receives the HTTP request as an argument.

Is one way more desirable than the other?  Or is there a way to meet both needs?  Are there other use cases I'm not thinking of here?

Please add your two cents below!

- - -

@jrochkind

* Hmm. This sounds cool, but also sounds potentially complicated. One of the nice things about VCR is how danged simple it's implementation is, for what it does. If something is going wrong, it's relatively easy to debug, even if it is a bug in VCR or in VCR's integration with the HTTP libraries. The one unpleasant part, as you note, is the monkey patching, but even still. The proxy idea could do some really cool stuff (esp for other languages), but at the cost of a lot more moving parts.
 * In the context of a ruby app, where VCR's monkey patching works properly (both big assumptions), the proxy method seems like it would take a lot of work to be as _easy_ to set up and use and current VCR.  Having to manually start a seperate proxy process and/or do VCR configuration and casette control somewhere _other_ than your inline testing code -- would def not be as good an experience as present. Part of why people want "something like VCR for other languages" is because of how darn easy to use and rock solid VCR is -- you just learn a couple API calls, add em to your test code, and everything JUST WORKS, it's awesome. So I would def vote for 'auto launch in a seperate thread without me even knowing it happened, plus cassette control similar to now inline with tests' continuing to be a possibility at least in ruby. But really I'm not sure I'd use the proxy method at all unless I had to (the old way of monkeypatch and/or hook into HTTP clients no longer being supported, which would make me sad). 
 *  So I guess I'd vote for it being a separate gem, with VCR still being supported in it's present manner of working too (which certainly could be done with the proxy being an option in the present gem too, but a seperate gem creates that psychological and code base seperation to make it more likely to stay entirely de-coupled).

- - -

<a name=mislav>@mislav</a>

It would definitely be interesting to have a proxy server because of reasons outlined above. However here are some drawbacks I can think of:

* starting/stopping the server: a separate thread in Ruby apps would not work for all HTTP adapters, namely Patron. So you'd have to use process management. But process management is a bit slower (wait times for web server to start up/shut down) and might not be perfectly portable to Windows (just guessing after not developing on Windows for years). Our test suites would require additional wrapper scripts to handle this. I'm in favor of wrapper scripts in general, but they do add complexity to a workflow that was more straightforward in the way we use VCR now.

* dynamic configuration/hooks: with VCR in Ruby we have access to all its configuration and can create hooks. If VCR was running in a separate process, we couldn't dynamically alter its configuration without some inter-process communication. Also, how would non-Ruby users write the hooks, which are for me the killer feature of VCR?