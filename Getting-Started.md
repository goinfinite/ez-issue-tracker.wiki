## Hardware Requirements

Infinite Ez is crafted using Go, relying solely on the standard dependencies that come with [MicroOS](https://microos.opensuse.org/) (such as [podman](https://podman.io/)). The operating system with Ez running should comfortably fit within 384-512 MiB of RAM. However, the hardware requirements for your virtual machine will largely depend on the number of containers you'll be running.

For example, a typical workload with a few containers should be fine with 2 to 4 GiB of RAM.

## Running on The Cloud

An one-click deployment option will soon be available. In the meantime, you can get started with Infinite Ez in just three simple steps:

1. Download the [openSUSE MicroOS image](https://download.opensuse.org/tumbleweed/appliances/openSUSE-MicroOS.x86_64-ContainerHost-kvm-and-xen.qcow2) and deploy it to your chosen data center, ensuring there is an unformatted secondary disk available for data storage.

1. Upload the [Infinite Ez binary](https://github.com/goinfinite/ez-issue-tracker/releases) to the `/var/infinite` directory on MicroOS. The releases are made available with `.zip` and `.tar.gz` files _(on the Assets section)_, thus you must extract the archives to get the `ez` binary file;

1. Execute `ez sys-install` in the MicroOS terminal. This command will set up everything needed to manage your applications efficiently;

1. Create an account with `ez account create -u username -p password` then login into the dashboard at `https://yourinstanceip:3141`.

## Running Locally

The setup process is identical to running on the cloud. However, for local execution, you'll need a software such as [VMWare Workstation Player](https://knowledge.broadcom.com/external/article?articleNumber=309355), [Oracle VM VirtualBox](https://www.virtualbox.org/wiki/Downloads) or a server management platform such as [Proxmox](https://proxmox.com/en/) _(for the more tech savvy)_.
