# Prerequisits

* Vagrant version >=1.8.0
* Docker version >=1.11.0

# Steps for creating clone of Vagrant VM with docker provider (not a Vagrant plugin implementation)

1. Create image of container you need with command: `docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]`
2. Copy old directory with Vagrantfile to new location
3. Change Vagrantfile so it'l use your newly created container.
4. Bring machine(s) up with: `vagrant up`