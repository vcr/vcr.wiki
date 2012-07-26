I've had the idea for a while to build a VCR proxy server, either as an extra gem that builds on top of VCR (e.g. `vcr-proxy`) or as an extra piece within the VCR gem itself.  There are a lot of different directions this could go, so I want to solicit feedback from VCR users before beginning any work on it.

For now, if you have any feedback on this, please add your thoughts at the bottom of this document.

## Problems the proxy server may solve

* As @jonleighton [has pointed out](https://twitter.com/jonleighton/status/227340874395295745), VCR relies pretty extensively on monkey patching to do its thing, at least if you use either FakeWeb or WebMock (as most people do). VCR can operate virtually monkey-patch free if you use it with Faraday, Excon or Typhoeus, as those libraries provide public APIs that VCR can use.  It'd be great to remove the dependency on monkey-patched code.
* VCR only works for ruby, and it only works for some HTTP libraries (although, at this point, it works for most ruby HTTP libraries). There have been [frequent](http://stackoverflow.com/questions/7802499/node-js-testing-with-vcr) [questions](http://stackoverflow.com/questions/7781881/java-alternative-for-rubys-vcr) asking about ports of VCR in other languages since it's such a useful tool for testing HTTP-dependent code.

I think a VCR proxy server is a promising potential way to solve both of these problems.  The proxy server could be used by any HTTP client, including those in other languages, and it wouldn't need any monkey patching at all.

Currently, VCR has some tooling that makes it possible to build your own proxy server (e.g. the VCR rack middleware), but that still takes a fair amount of work.  I'd like to make it trivial to use a VCR proxy server.

## Open Questions / Discussion

(More to come...I'm just saving this for now to back it up).