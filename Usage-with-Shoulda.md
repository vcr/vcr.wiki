When you use VCR with a framework like [shoulda](http://github.com/thoughtbot/shoulda), you can insert and eject a
cassette with individual method calls from `setup` and `teardown`:

```ruby
context "Some object that makes an HTTP request" do
  setup do
    VCR.insert_cassette('geocoding/Seattle, WA', :record => :new_episodes)
  end

  should "make an HTTP request" do
    # ...
  end

  should "make another HTTP request" do
    # ...
  end

  teardown do
    VCR.eject_cassette
  end
end
```