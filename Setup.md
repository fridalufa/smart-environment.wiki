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

## Compilation hints
If you try to compile the code that has a dependency on the `microcoap` (or any package in the RIOT `pkg` directory) it is possible that compilation fails, with some gpg issues.
While the exact reason is unknown, it seems that Git somehow attaches the GPG key of the host key (if set for git) to the git repository. As the `pkg` in fact are git clones and the assignment of git patches to make them RIOT compatible, There are git patches executed, that git might try to sign. To resolve this: Export your GPG keys (with private key) and make them available in your VM (e.g. temporarily store them in the RIOT-directory, that is shared with your VM). Then execute

```
gpg --import the_key.asc
```

Afterwards try to `make` the project again and don't forget to delete the exported key file!