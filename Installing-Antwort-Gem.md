Antwort works as a ruby gem. To get started, ensure you have [ruby](https://www.ruby-lang.org/en/) and [bundler](http://bundler.io) setup.

## Setup Ruby

We recommend installing a ruby version manager to use project specific versions of ruby and to avoid version conflicts across projects.

* #### On Windows
  The easiest way to install Ruby on a Windows machine is to use **[RubyInstaller](http://rubyinstaller.org/)**. After installing ruby, skip to [Install Bundler](#install-bundler) if you are on a Windows machine.

* #### On a Mac
  We recommend installing a ruby version manager like **[rbenv](https://github.com/sstephenson/rbenv)** or **[rvm](https://rvm.io/)**, to manage ruby versions. The pre-installed ruby on Mac uses an outdated ~1.9 version.


### 1. Install rbenv

For the purpose of this tutorial, we will use [rbenv](https://github.com/sstephenson/rbenv). The easiest way to install rbenv is via [Homebrew](http://brew.sh/), the OS X Package Manager.

```bash
$ brew update
$ brew install rbenv ruby-build
```

Don't have Homebrew? See [full rbenv installation instructions on GitHub](https://github.com/sstephenson/rbenv#installation).


### 2. Setup rbenv

Per the rbenv GitHub project page, "at a high level, rbenv intercepts Ruby commands using shim executables injected into your PATH", which  means we need to setup our `.bash_profile` to do this.

Add the following to your `.bash_profile`:

```
# default PATH
export PATH="/usr/local/bin:$PATH"

# rbenv
if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi

# export PATH after initializing rbenv to prioritize project binstubs
export PATH="./bin:$PATH"
```

Note: this code differs slightly from the official rbenv documentation, so that any local project bin stubs (for example Rails 4+) are prioritized higher.


### 3. Install Bundler

We will use [Bundler](http://bundler.io/) to manage ruby gem dependencies. To install bundler, open a terminal window and just type:

```bash
$ gem install bundler
```

Bundler lets us manage our ruby dependencies via two files:

* __`Gemfile`__  
   specifies the dependencies and optionally versions.

* __`Gemfile.lock`__  
    similar to Gemfile but expended to include your dependencies' dependencies and speficies their version numbers, hence the *lock* exentesion.


### 4. Specify ruby version

*(Note: this step is __optional__ but recommended.)*

We want be install all our ruby gems and dependencies including [Bundler](http://bundler.io) to a specific version of ruby, which we will use for our project.

The easiest way to specify a ruby version is to use a [`.ruby-version`](https://github.com/sstephenson/rbenv#choosing-the-ruby-version) file:


1. Open a new terminal.

2. Create a new project folder wherever you choose. `cd` to that folder. For example:

    ```bash
        $ mkdir email-projects
        $ cd email-projects
    ``` 

3. Create a new file named `.ruby-version` and specify a ruby version, for example `2.2.2`.

4. After saving the file, verify that rbenv works and you're using the specified ruby version, for example:
    
    ```bash
        $ ruby -v
        ruby 2.2.2p95 (2015-04-13 revision 50295) [x86_64-darwin13]
    ```

5. Done! Ruby setup complete. Continue to install the Antwort Gem.

## Install Antwort

Because Antwort is a private gem, need to install it via Bundler using your credentials. 

### 1. Add Gemfile

Inside the project folder you created above, create a file named `Gemfile` (no file extension) with the following contents:

```ruby
source 'https://<USER>:<PASSWORD>@offsides-gems.herokuapp.com/'
source 'https://rubygems.org'

gem 'antwort'
```

where `<USER>` and `<PASSWORD>` are your credentials. If you've forgotten your credentials, please contact [support@antwort.co](mailto:support@antwort.co).

### 2. Install Gems with Bundler

Run the `bundle install` command. Bundler will automatically install Antwort and all its dependencies for you.

```bash
$ bundle install
Fetching gem metadata from https://offsides-gems.herokuapp.com/..
Fetching gem metadata from https://rubygems.org/..
Resolving dependencies...
Using rake 10.3.2
Using addressable 2.3.6
Using dotenv 1.0.2
...
Your bundle is complete!
Use `bundle show [gemname]` to see where a bundled gem is installed.
```

### 3. Initialize Antwort Project

Test the antwort install by initializing a new project with `bundle exec antwort init {NAME}`, e.g.:

```bash
$ bundle exec antwort init foo
      create  foo
      create  foo/.env.sample
      create  foo/.gitignore
      create  foo/.ruby-version
      create  foo/Gemfile
      …
      create  foo/views/server.erb
         run  git init . from "./foo"
Initialized empty Git repository in ~/foo/.git/
         run  bundle from "./foo"
Using rake 10.4.2
Using CFPropertyList 2.3.0
Using addressable 2.3.6
Using dotenv 1.0.2
Using builder 3.2.2
…
Using thin 1.6.3
Using antwort 0.0.8
Using bundler 1.6.5
Your bundle is complete!
Use `bundle show [gemname]` to see where a bundled gem is installed.
New project initialized in: ./foo/
```

Hurrah! Now you have Antwort installed and running.

To test out your test project, go into the `foo` folder and type `bundle exec antwort help` to learn about the commands available to you.

### 4. Install binstubs

_(Optional step, but recommended)_

Constantly having to type `bundle exec` before every `antwort` command is tiring. We use <a href="http://blunder.io">Bundler</a>'s `bundle exec` command to ensure we are executing the proper versions of the gems we need. Luckily Bundler also lets us use project specific binstubs to skip that prefix.

First, Make sure you've [setup rbenv exactly as described above](#2-setup-rbenv).

Then inside your project folder, for example `foo` above, type:

```bash
$ bundle binstubs antwort    
```

This will create a `./bin/antwort` file, which will load the proper Antwort version and dependencies as specified in your `Gemfile`.

Now instead of running `bundle exec antwort server`, you can just type `antwort server`.

To learn more about binstubs and how this works, check out <a href="https://github.com/sstephenson/rbenv/wiki/Understanding-binstubs" target="_blank">"Understanding binstubs" on the rbenv wiki</a>.

