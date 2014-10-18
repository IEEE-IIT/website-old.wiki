Getting started with developing the website is pretty easy. You can either follow the steps below, or skip all that and edit the site using the interface on GitHub.

## Step 1: Clone the repo

Run the command `git clone git@github.com:IEEE-IIT/website.git ieee-website` in a directory of your choice. Then `cd` into that directory for the rest of the commands.

## Step 2: Install the development tools

Jekyll has the following requirements:

* [Ruby](http://www.ruby-lang.org/en/downloads/) (including development headers)
* [RubyGems](http://rubygems.org/pages/download)
* Linux, Unix, or Mac OS X
* [NodeJS](http://nodejs.org/)

After you've installed these requirements, run `gem install jekyll` to install the Jekyll CLI. This will install the remaining gem requirements.

## Step 3: Run the server

Now that you have the necessary tools installed, inside the ieee-website folder, run `jekyll serve --watch` to start up a webserver which watches for changes to the codebase and regenerates automatically.

Other commands you can run are available on [the Jekyll documentation.](http://jekyllrb.com/docs/usage/)

### NOTE: If you are using Windows, please see [this detailed guide](http://jekyll-windows.juthilo.com/) on running Jekyll under Windows.