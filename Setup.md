# Setup
To setup the working environment use the following steps:

1. Clone the RIOT-OS git repository.
2. Clone this repository.
3. Add a shared folder entry to the Vagrantfile provided by the RIOT-OS repo as follows:

```
config.vm.synced_folder ".", "/home/vagrant/RIOT"
config.vm.synced_folder "../smart-environment", "/home/vagrant/smart-environment"
```

This assumes that you have cloned RIOT and the smart-environment project into the same base directory.

Now run your vagrant machine with vagrant up, wait and ssh in. You may encounter an error while trying to boot the machine for the first time. This is most likely caused by the missing "Oracle VM VirtualBox Extension Pack", which can be downloaded [here](https://www.virtualbox.org/wiki/Downloads).

Once the machine is up and running, you can cd into the smart-environment folder and compile the application using make!