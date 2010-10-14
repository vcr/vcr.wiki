## Cassettes

Cassettes are the medium to which VCR records HTTP interactions, and the medium from which it replays them.
While a cassette is in use, new HTTP requests (or "new episodes", as VCR calls them) either get
recorded, or an error will be raised, depending on the cassette's `:record` mode (see below).  When you use
a cassette that contains previously recorded HTTP interactions, it registers them with the http stubbing
library of your choice (i.e. FakeWeb or WebMock) so that HTTP requests get the recorded response.  Between test
runs, cassettes are stored on disk as YAML files in your configured cassette library directory.

Each cassette acts a bit like a sandbox: it has an effect on HTTP requests during the current test while it
is inserted, but has no effect on the rest of your test suite.

Cassettes can be configured with a few options:

* `:record`: Specifies a [[record mode|Record Modes]] for this cassette.
* `:erb`: Used for dynamic cassettes (see below for more details).
* `:match_requests_on`: An array of request attributes to match on (see below for more details).
* `:re_record_interval`: Controls automatic re-recording of the cassette (see below for more details).
