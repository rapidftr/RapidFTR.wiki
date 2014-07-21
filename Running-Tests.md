# Running Tests

* Make sure Solr is running:

        rake sunspot:solr:start

* Unit tests:

        RAILS_ENV=test bundle exec rake spec

* Cucumber tests:

        # Prepare the cucumber environment to match production
        RAILS_ENV=cucumber bundle exec rake app:reset assets:precompile

        # Run headless tests
        RAILS_ENV=cucumber bundle exec rake cucumber:headless

        # Run browser tests
        RAILS_ENV=cucumber bundle exec rake cucumber:browser

        # Run all
        RAILS_ENV=cucumber bundle exec rake cucumber:all

* We're having a few minor problems documented in [rapidftr/tracker#99](https://github.com/rapidftr/tracker/issues/99), any help is welcome. Until then, to run individual tests, use the long syntax:

        RAILS_ENV=cucumber rake cucumber:<headless/browser> FEATURE=capybara_features/<xyz>.feature

## Test Organization

Tests are split into:

* RSpec - Unit Tests. Use these for testing all sorts of crazy combinations, all possible edge cases, and testing units of code (functions/methods)
  * Related gems: RSpec, FactoryGirl
  * Related folders: `spec/`
* Cucumber - Use these for testing User Flows - end to end scenarios that touch upon multiple functionality. Don't use these for trivial tests, try using the Unit tests instead.
  * Cucumber Headless - These are tests that don't involve any Javascript, so they can be run with simple HTTP GET/POST (curl-style) requests, and can be verified by inspecting the response.
  * Cucumber Browser - These tests run Javascript (such as dropdowns, dialogs, etc), and thus need a running browser environment, in our case Firefox.
  * API Tests - These test the public JSON API
  * Related gems: Cucumber, Capybara, json_spec
  * Related folders: `capybara_features/`
