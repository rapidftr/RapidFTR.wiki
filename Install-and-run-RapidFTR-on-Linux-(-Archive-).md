To get RapidFTR running on your machine while it's in a dev environment, you'll need to install the following:

CouchDB 
Ruby 1.8.6 / 1.8.7
Rubygems
ImageMagick
Java
Git

You'll also need to clone the main GitHub Repository (or if you plan to collaborate, fork the repo and then clone your fork): http://github.com/rapidftr/RapidFTR.

* Once you've got the code and RubyGems going, you need to *gem install bundler*. Bundler will fetch the other gems.
* Move to the root of the RapidFTR project directory, and run the following.
 * `bundle install` to retrieve gems based on the *Gemfile*
 * `bundle exec rake couchdb:create` to create dev databases
 * `bundle exec rake couchdb:create RAILS_ENV=cucumber` to create cucumber databases
 * `bundle exec rake db:seed` to create a default admin user, rapidftr/rapidftr, in the dev environment
* Note that each time a new database is added to the application (this won't happen often) you'll have to rerun the `rake couchdb:create` command.

***

Troubleshooting

You may get an error (likely on Ubuntu 11.x) when bundler tries to build native extensions in gherkin. To get around this, you can temporarily repoint your /usr/bin/gcc symlink from gcc-4.6 to gcc-4.5.

You may run into issues with zlib, openssl, or readline during setup/first run. To resolve this, you may need to install these packages with rvm, remove ruby through rvm, and then re-install ruby through rvm with these command line options: --with-zlib-dir=$rvm_path/usr --with-openssl-dir=$HOME/.rvm/usr --with-readline-dir=$rvm_path/usr

You should also ensure that you are running rubygems version 1.4.2 (1.6.2 may be the default). Do this by running rvm rubygems 1.4.2

The above command may give an error regarding setting the GEM_PATH variable. However, this does not seem to cause issues.

Finally, if you try running rake app:run, and it results in:
rake aborted!
Connection refused - connect(2)

this probably results from a failure in starting sunspot, which likely is a result of a lack of the Java runtime environment. Install this and the problem will likely go away.
