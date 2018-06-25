* [Creating a Virtual Machine](#creating-a-virtual-machine)
  * [Using the web interface](#using-the-web-interface)
  * [Using the command line interface](#using-the-command-line-interface)
  * [Using the Python wrapper](#using-the-python-wrapper)
* [Quotas](#quotas)
* [Disk Images](#disk-images)
* [Additional Links](#additional-links)

# Creating a Virtual Machine
A virtual machine (or "instance") is the main compute node provided by Compute Engine. The user is able to choose the compute capabilities of the instance (CPU/TPU cores, RAM, etc). When creating instances, be aware of quotas (see below).
Create an instance using the [web interface](https://cloud.google.com/compute/docs/quickstart-linux), the [command line interface](https://cloud.google.com/compute/docs/instances/create-start-instance), or using the [python bindings](https://cloud.google.com/compute/docs/instances/create-start-instance).

*NOTE*: GCP charges the usage of a VM on an hourly rate that is computed based on the resources available to the machine. For example, at the time of writing, using a VM with 8 vCPUs and 30 GB of RAM cost $0.267 per hour ($194.58 per month). This cost is applied for as long the VM is on and REGARDLESS of the actual usage of the resources, e.g., it costs the same to create a VM and not use it at all as to create it and use it to its fullest capabilities for the same amount of time. Therefore, when choosing the type of machine to use, make sure you can maximize the resources available to it at all times. Also make sure to turn off the machine as soon as it's not needed any more.

# Quotas
Compute Engine has restrictions for the amount of resources an account may use at any given time. For example, a user can only use a certain number of CPU cores at any given time. Therefore, one must be aware of quotas whenever one creates a new Compute Engine instance. For more on quotas, including how to ask for expansions, visit [this link](https://cloud.google.com/compute/quotas).

# Disk Images
A disk image is a file that can be loaded into memory to simulate a virtual hard disk drive. Images are a versatile way of storing disk stage and sharing it across Compute Engine instances. A common use case is to manually create an instance with a fresh drive, install any utilities and software one might need, and then save the disk image. In the future, one may create any number of Compute Engine instances that use a copy of the same image. In this way, we don't need to install the same software every time we create a new instance.

A table of the default disk images can be found [here](https://cloud.google.com/compute/docs/images). Custom images can either be [imported](https://cloud.google.com/compute/docs/images/import-existing-image) or [created](https://cloud.google.com/compute/docs/images/create-delete-deprecate-private-images).

# Additional Links