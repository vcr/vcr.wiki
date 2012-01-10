To "magically" add VCR to all your remote calls, you can add the following code to your spec configuration:

``` ruby
RSpec.configure do |config|
  # Add VCR to all tests
  config.around(:each) do |example|
    options = example.metadata[:vcr] || {}
    if options[:record] == :skip 
      VCR.turned_off(&example)
    else
      name = example.metadata[:full_description].split(/\s+/, 2).join("/").underscore.gsub(/[^\w\/]+/, "_")
      VCR.use_cassette(name, options, &example)
    end
  end
end 
```

This approach only VCR creates cassettes to the tests with remote calls and you won't have to manually create cassettes but this approach have the following drawbacks:

* This adds some extra processing (i.e. inserting the cassette before, and ejecting the cassette after) to each and every example. I don't think it's super slow, but it does add up.
* There's no simple way to prevent VCR from being used for a single example here.
* This is very implicit.
* This uses a different cassette for each and every example (since it's based on the example description). Many (most?) times you can use one cassette for multiple examples, which saves hard drive space and keeps your git repository from growing unnecessarily large (which affects, among other things, the time it takes to clone it, and thus may affect your deploy times).