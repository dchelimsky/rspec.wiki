Issues related to configuring rspec gems in rails 2.2 (see "Check the configuration" section below for NOTES:) and 2.3 have been substantially resolved in the rspec-rails1.2.0 release.

Here are the steps to upgrade to the 1.2.0 gems on a Mac.

h3. Install the 1.2 gems

<pre>
[sudo] gem install rspec
[sudo] gem install rspec-rails
</pre>

h3. Remove the old rspec libs from the app

If you've got rspec, rspec-rails, dchelimsky-rspec, or dchelimsky-rspec-rails installed in vendor/gems or vendor/plugins, get rid of them (or set them aside in case you need to roll back this process).

h3. Remove the old rspec.rake file

<pre>
rm lib/tasks/rspec.rake
</pre>

The old rspec.rake file is the source of most of the problems that people have experienced with configuring rspec gems in the past. It depended on rspec, so we had a catch 22 that manifested itself in numerous ways. For example, if the project didn't bundle the gems, and you cloned the project to a new environment with no rspec installed, none of the rake tasks would work because rake would load up rspec.rake and errors would follow. That's just one of many. Trust me - get rid of it.

h3. Configure the gems

<pre>
# in config/environments/test.rb
config.gem "rspec", :lib => false, :version => ">= 1.2.0"
config.gem "rspec-rails", :lib => false, :version => ">= 1.2.0"
</pre>

NOTES:
* use :lib => false, as we don't need rails to ever load the libs for you (it's managed by the rake tasks)

h3. Check the configuration

<pre>
$ rake gems RAILS_ENV=test
 - [I] rspec = 1.2.0
 - [I] rspec-rails = 1.2.0
</pre>

NOTES: 
* Some people have reported to receive an error relating to dependencies (something that looks like "this":error_gist) when using rails 2.2. If you have the option, use rails >= 2.3, which should resolve the problem. If you do not have the option to use rails >= 2.3, then one solution is patching your lib/rails/gem_dependency.rb dependencies function with something like return [] if nil.

[error_gist]http://gist.github.com/104607

h3. Bundle the gems

This part is entirely optional. If you want to bundle the gems in the app (in vendor/gems) as well, do this:

<pre>
$ sudo rake gems:unpack RAILS_ENV=test
$ sudo rake gems:unpack:dependencies RAILS_ENV=test
</pre>

h3. IMPORTANT: Regenerate the rspec files

<pre>
$ script/generate rspec
</pre>

In Rails >= 3

<pre>
$ rails g rspec:install
</pre>

You MUST allow this to update the following generated files:

* lib/tasks/rspec.rake
* script/spec

You need not allow this to update spec/spec_helper.rb if you have any customizations, but if you do, change the line that reads:

<pre>
require 'spec'
</pre>

to

<pre>
require 'spec/autorun'
</pre>
