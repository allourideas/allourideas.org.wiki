If you haven't completed the [[Installing]] instructions do, complete those first.

* Setup test database: <code>RAILS_ENV=test ./bin/rake db:create; ./bin/rake db:test:load; ./bin/rake db:test:prepare</code>
* You'll need a pairwise server running on port 4000.  In pairwise directory, <code>bundle exec ./script/server -p 4000</code>
* The test pairwise server, should have the authorized user that the tests use (see above for the command to create that).  Check PAIRWISE_USERNAME and PAIRWISE_PASSWORD in config/config.yml to see which user / pass that the tests user.  In pairwise directory, <code>./bin/rake util:useradd[testing@example.com,wheatthins]</code>
* Running tests all: <code>./bin/cucumber --no-profile</code>
* Running a specific feature: <code>./bin/cucumber --no-profile --require features --require lib features/voting/voting.feature</code>