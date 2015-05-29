# Chef Provisioning

chef-provisioning is a set of resources that you can use to provision a variety of resources that:

1. are, look like, simulate, or (Docker/lxc) are closely related to entire computers.
2. do not yet run Chef on them.

These resources are external to core Chef resources and are available through the chef-provisioning gem and its drivers. You have to install and use at least one driver; because every driver requires either additional tools installed on the originating host (like Docker or Vagrant), or configuration to reach external services (like AWS or OpenStack), there's no default driver.

## Documentation

Documentation lives in a few places, depending on what you're looking for.

- The [official Chef docs](https://docs.chef.io/provisioning.html) are the reference for the top-level generic resources, like `machine` and `machine_batch`.

- The main [`chef-provisioning` README](https://github.com/chef/chef-provisioning-aws/blob/master/README.md) is the place to start, for getting up and running as a user or developer. 

- The second place to look, though the amount of information varies somewhat, is the README for your chosen driver, linked below.

**Cloud:**
- [AWS](https://github.com/chef/chef-provisioning-aws/blob/master/README.md)
- [Azure](https://github.com/chef/chef-provisioning-azure/blob/master/README.md)
- [FOG: EC2, DigitalOcean, OpenStack, etc.](https://github.com/chef/chef-provisioning-fog/blob/master/README.md)

**Virtualization:**
- [Vagrant: VirtualBox, VMWare Fusion, etc.](https://github.com/chef/chef-provisioning-vagrant/blob/master/README.md)
- [VSphere](https://github.com/RallySoftware-cookbooks/chef-metal-vsphere/blob/master/README.md) (not yet up to date with 0.11) *(not maintained by Chef Software)*

**Containers:**
- [Docker](https://github.com/chef/chef-provisioning-docker/blob/master/README.md)
- [LXC](https://github.com/chef/chef-provisioning-lxc/blob/master/README.md)

**Bare Metal:**
- [Hanlon](https://github.com/chef/chef-provisioning-hanlon/blob/master/README.md)
- [OpenCrowbar](https://github.com/newgoliath/chef-provisioning-crowbar/blob/master/README.md) OpenCrowbar controls your real metal.  It discovers, inventories, configs RAID & BIOS and networks, and installs your OS.  [OpenCrowbar website](http://www.opencrowbar.org) [OpenCrowbar github](https://github.com/opencrowbar/core) *(not maintained by Chef Software)*
- [SSH (no PXE)](https://github.com/double-z/chef-metal-ssh/blob/master/README.md) (not yet up to date with 0.11) *(not maintained by Chef Software)*



