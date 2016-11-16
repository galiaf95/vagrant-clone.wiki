Origin: https://www.noppanit.com/create-simple-vagrant-plugin/

* Install RVM (http://rvm.io)
* Install bundler
```
#!bash

gem install bundler
```
* Start bundler environment
```
#!bash

rvm gemset create vagrant-clone
```
* Create directory structure with
```
#!bash

bundle gem vagrant-clone
```
* Remove usless files/folders
```
#!bash

rm -r vagrant-clone/bin vagrant-clone/lib
```
* Go to plugin directory 'vagrant-clone' (created on previous step)
* Edit 'Gemfile' as follows
```
#!ruby

source 'https://rubygems.org'

group :development do
  gem "vagrant", :git => "git://github.com/mitchellh/vagrant.git"
end

group :plugins do
  gem "vagrant-clone", path: "."
end
```
* Edit Rakefile
```
#!ruby

require 'rubygems'
require 'bundler/setup'

Bundler::GemHelper.install_tasks
```
* Edit 'vagrant-clone.gemspec' as follows

```
#!ruby

# coding: utf-8
require File.expand_path('../lib/vagrant-clone/version', __FILE__)

Gem::Specification.new do |spec|
  spec.name          = "vagrant-clone"
  spec.version       = VagrantClone::VERSION
  spec.authors       = ["galiaf95"]
  spec.email         = ["galiaf1995@gmail.com"]

  spec.summary       = %q{Plugin for creating and managing clones of VM(s)}
  spec.description   = %q{Plugin for creating and managing clones of VM(s)}
  spec.homepage      = "https://bitbucket.org/galiaf95/vagrant-clone"

  spec.files         = `git ls-files -z`.split("\x0").reject do |f|
    f.match(%r{^(test|spec|features)/})
  end
  spec.bindir        = "exe"
  spec.executables   = spec.files.grep(%r{^exe/}) { |f| File.basename(f) }
  spec.require_paths = ["lib"]

  spec.add_development_dependency "bundler", "~> 1.13"
  spec.add_development_dependency "rake", "~> 10.0"
end
```
* Create file with source for plugin
```
#!bash

mkdir -p lib/vagrant-clone
```
* And create cource files as follows
```
#!ruby

# lib/vagrant-clone.rb
module VagrantClone
  class Plugin < Vagrant.plugin("2")
    name 'vagrant-clone'
    command 'clone' do
        require_relative 'vagrant-clone/command'
        Command
    end
  end
end

```
```
#!ruby

# lib/vagrant-clone/version.rb
module VagrantClone
  VERSION = "0.0.1"
end

```
```
#!ruby

# lib/vagrant-clone/command.rb
module VagrantClone
  class Command < Vagrant.plugin("2", "command")
    def execute
      puts "Hello!"
      return 0
    end
  end
end
```

* After all set, execute (maybe password required for firsl command)
```
#!bash

bundle
bundle exec vagrant clone
```
Output should be like
```
#!bash

You appear to be running Vagrant outside of the official installers.
Note that the installers are what ensure that Vagrant has all required
dependencies, and Vagrant assumes that these dependencies exist. By
running outside of the installer environment, Vagrant may not function
properly. To remove this warning, install Vagrant using one of the
official packages from vagrantup.com.

Hello!

```