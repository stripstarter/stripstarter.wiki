# Travis CI Suite

[Travis CI](http://travis-ci.org) is a continuous integration suite that we use to run our specs (tests).  You can visit our own [Travis page](http://travis-ci.org/stripstarter/stripstarter/) to view the status of our latest build.

We use [RSpec](https://github.com/rspec/rspec) to run our tests, and all features written should be accompanied by **tests**, time-permitting.  When you make a pull request, please make sure that it passes Travis build before merging in, unless it's a trivial fix.

All files require the `spec_helper.rb` and `rails_helper.rb` files, so any additional gems (`vcr`, `factory_girl`) should be added to those files.