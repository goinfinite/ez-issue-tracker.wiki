Infinite Ez uses [openSUSE MicroOS](https://microos.opensuse.org/) as its base operating system. However, Oracle Cloud, as many cloud vendors, does not provide MicroOS out of-the-box unfortunately.

In this article you'll learn how to upload openSUSE MicroOS to Oracle Cloud, configure it with Cloud Shell and then deploy Infinite Ez.

Don't worry, we'll soon have an image of Infinite Ez on the marketplace so you can deploy with a single click :zap:

## Downloading the openSUSE MicroOS image

1. Navigate to openSUSE MicroOS [official site](https://en.opensuse.org/Portal:MicroOS/Downloads);

1. Download the `x86_64` version of [QEMU image](https://download.opensuse.org/tumbleweed/appliances/openSUSE-MicroOS.x86_64-ContainerHost-kvm-and-xen.qcow2) from the **Base System + Container Runtime Environment** column:

    ![Get the download URL for the `x86_64` version of QEMU image](https://github.com/user-attachments/assets/3ad20d97-3a41-445b-9ecb-17866c162e3e)

## Uploading the openSUSE MicroOS image to Oracle Cloud

1. Access the [Oracle Cloud Console](https://cloud.oracle.com);

1. Create an [object storage bucket](https://cloud.oracle.com/object-storage/buckets);

    Make sure you're on the region you want to deploy the instance.

    In the example below we named the bucket "**custom-images**":

    ![Object storage bucket](https://github.com/user-attachments/assets/b0e55210-8b0a-48fa-9ce3-92ff787a1f97)

1. Upload the copy of openSUSE MicroOS you just downloaded to the bucket;

    Since you may have multiple copies, we recommend adding the date to the name of the file.

    In the example we selected the storage tier of **Infrequent Access** but this is optional.

    ![Upload image](https://github.com/user-attachments/assets/308cafec-608c-4138-8adc-5d2c6aa9dcaf)

1. Go to the [Custom images](https://cloud.oracle.com/compute/images) section at the Compute page on Oracle Cloud console and click **Import image**:

    1. Select the compartment you want to use;

    1. On **Name**, give the image the same name of the file - without the extension;

    1. Select **SUSE** as **Operating system**;

    1. Select the bucket you created on **Bucket**;

    1. Select the image you uploaded on the **Object name**;

    1. Select **QCOW2** as **Image type**;

    1. Click on **Import image** button;

    ![Custom image](https://github.com/user-attachments/assets/d282ef77-bcc7-4c43-ba12-443d4890cbd6)

>[!NOTE]
> The upload process takes a couple minutes.

## Creating a new instance

1. Once the image state is **Available**, go to the [Instances tab](https://cloud.oracle.com/compute/instances);

1. Click on [Create instance](https://cloud.oracle.com/compute/instances/create);

1. Give the instance a name - usually the hostname is used;

1. Select the **Availability Domain** at the **Placement** section - don't forget which one you selected, you will use it again later;

1. On the **Image and shape** section, click on **Change image**;

1. Click on **My images** and select the custom image;

    ![My images](https://github.com/user-attachments/assets/2a424a3c-09da-4d3d-b510-d6c8a3f1331e)

1. Choose a shape - Infinite Ez runs on 512MB instances, but we usually recommend 2GB RAM for a basic deployment;

1. Usually we disable the **Automatically assign public IPv4 address** option and add the public IPv4 manually after the instance is deployed so we can select as a reserved IP, but this is up to you;

1. The **SSH keys** section isn't very helpful cause in our tests Oracle Cloud is unable to upload the ssh key to the root user correctly, so you leave the default options set;

1. Select the **Specify a custom boot volume size**, the default values is more than enough;

1. Click on **Create** at the bottom of the page;

## Creating a block volume

1. Once the instance is created, go to the [Block Volumes page](https://cloud.oracle.com/block-storage/volumes) and click on **Create Block Volume**;

1. Give the block volume a name, i.e. `data-disk-name-of-your-instance`;

    Make sure the **Availability Domain** is the same as the **Placement** you selected when creating the instance.

1. Select **Custom** at the volume size and set to at least `50 GB`;

1. Click on **Create Block Volume**;

    ![Create Block Volume](https://github.com/user-attachments/assets/53786f81-654d-423f-93e8-f42175c5d4c0)

1. Return to the instance details page and at the bottom you'll find a **Resources** tab;

1. Select **Attached block volumes** and click on **Attach block volume**;

1. On the modal, select the volume you just created and click on **Attach**;

    Ensure **Paravirtualized** is the selected **Attachment Type**.

    ![Attach volume](https://github.com/user-attachments/assets/29bad34e-3cbd-4eb1-93b2-a1db8e8ddee8)

## Accessing the instance

1. Still on the **Resources** tab on the instance details page, go to **Console Connection** and click on **Launch Cloud Shell** connection;

    The **Cloud Shell** will appear at the bottom, click to **Maximize Cloud Shell** (the middle icon on the right).

    It will take a few minutes so the connection is established and you should see the setup wizard from MicroOS.

1. The setup wizard will request the following:

    - Keyboard layout;
    - The timezone;
    - A password for `root`;
    - The option to create SSH keys, but we'll skip this for now;
    - The creation of an user, which we'll also skip;

    Once the wizard is finished, the instance should reboot and you'll see the login prompt.

1. Still on **Cloud Shell**;

    1. Log in as `root`;

    1. Use `curl` to upload your SSH public key and save it as the `/root/.ssh/authorized_keys` file:

      ```bash
      curl -skL https://yoursite.com/your_public_key -o /root/.ssh/authorized_keys
      ```

1. Exit from your logged-in session and close the **Cloud Shell**;

> [!IMPORTANT]
> You can also use <https://gist.github.com> or <https://pastebin.com> to host your SSH public key.
>
> Just make sure you're saving the raw version of your SSH key, so there is no HTML tags in it.

## Infinite Ez installation

> [!IMPORTANT]
> You will now need to get the Public IPv4 address of your instance.

Get the Public IPv4 address from the **Primary VNIC** section still on the **Instance details** page.

Usually the default security rules for Oracle Cloud allows for SSH connection (on port 22) on public subnets.

If you want to have any custom rules added, you may choose a custom **Network security group** to be attached to the instance.

The **Network security groups** is a section inside the **VCN** section.

We won't explore the **Network security groups** setup in this article, but you may [check the Oracle documentation](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/create-nsg.htm#create-nsg) to know how to create one.

We recommend creating one allowing traffic to the ports you intent to expose to the internet, such as tcp ports 80 (http), 443 (https), 1618 (infinite os) and 3141 (infinite ez).

![Security rules](https://github.com/user-attachments/assets/9625ded1-c90b-41b2-bf70-957cca0d21bb)

1. Open a terminal or PuTTY session in your computer;

1. Attempt to connect via SSH as `root` with the public IP address of the instance and the private key matching the public key you uploaded to `root` user:

    ```bash
    ssh root@your_public_ip -i /path/to/your/private_key
    ```

1. Once connected, set your hostname:

    ```bash
    hostnamectl set-hostname myhostname --static
    ```

    Replace `myhostname` with your desired hostname (Fully Qualified Domain Name).

1. Create the `/var/infinite/` directory:

    ```bash
    mkdir /var/infinite
    ```

1. Upload the Infinite Ez zipped binary to it, unzip it and set the **execute** permission:

    ```bash
    curl -skL https://github.com/goinfinite/ez-issue-tracker/releases/download/v0.1.1/ez_0-1-1_x86_64.tar.gz -o /var/infinite/ez.tar.gz
    tar -xzf /var/infinite/ez.tar.gz -C /var/infinite/
    chmod +x /var/infinite/ez
    ```
    _Note: This `curl` command is using a fixed version of Ez release. We encourage you to get the latest release version at the [Releases](https://github.com/goinfinite/ez-issue-tracker/releases/) page._

1. Run the install command:

    ```bash
    /var/infinite/ez sys-install
    ```

    The instance will reboot twice, don't worry, it's expected.

1. Check if the service is running fine:

    ```bash
    systemctl status ez
    ```

    If the service is not running, you can see what happened by checking this command:

    ```bash
    systemctl status sys-install-continue
    ```

    This command will tell you if there was any error during the installation process. After fixing the error, you can run the `sys-install` command again.

1. Create the first user:

    ```bash
    ez account create -u yourUser -p passwordHere
    ```

1. And it's done!

> [!TIP]
> You can set the log level to `debug` by running:
>
> `echo 'LOG_LEVEL=debug' >>/var/infinite/.env`

## Accessing the Infinite Ez dashboard
  
You should be able to access the Infinite Ez dashboard now at `https://yourpublicip:3141`.

Don't forget to ignore the SSL warning as there is no valid SSL issued yet :wink:

## Know issues

### AddDiskNotFound

If you see the error `AddDiskNotFound` during the installation process, it means the block volume was not attached correctly.

```bash
ez:~ # systemctl status sys-install-continue
× sys-install-continue.service - sys-install-continue
     Loaded: loaded (/etc/systemd/system/sys-install-continue.service; static)
     Active: failed (Result: exit-code) since Fri 2024-12-06 17:36:06 UTC; 3min 25s ago
 Invocation: 40925decaf644b3b9668a98ac5614ac7
TriggeredBy: ● sys-install-continue.timer
    Process: 1676 ExecStart=/var/infinite/ez sys-install (code=exited, status=1/FAILURE)
   Main PID: 1676 (code=exited, status=1/FAILURE)
        CPU: 37ms

Dec 06 17:36:06 ez.demo.goinfinite.net systemd[1]: Starting sys-install-continue...
Dec 06 17:36:06 ez.demo.goinfinite.net sys-install-continue[1676]: {"level":"info","time":"2024-12-06T17:36:06Z","message":"Formatting data disk..."}
Dec 06 17:36:06 ez.demo.goinfinite.net sys-install-continue[1676]: {"level":"error","time":"2024-12-06T17:36:06Z","message":"AddDiskNotFound"}
Dec 06 17:36:06 ez.demo.goinfinite.net sys-install-continue[1676]: {
Dec 06 17:36:06 ez.demo.goinfinite.net sys-install-continue[1676]:   "status": false,
Dec 06 17:36:06 ez.demo.goinfinite.net sys-install-continue[1676]:   "body": "AddDiskNotFound"
Dec 06 17:36:06 ez.demo.goinfinite.net sys-install-continue[1676]: }
Dec 06 17:36:06 ez.demo.goinfinite.net systemd[1]: sys-install-continue.service: Main process exited, code=exited, status=1/FAILURE
Dec 06 17:36:06 ez.demo.goinfinite.net systemd[1]: sys-install-continue.service: Failed with result 'exit-code'.
Dec 06 17:36:06 ez.demo.goinfinite.net systemd[1]: Failed to start sys-install-continue.
```

Make sure the block volume is attached to the instance and the **Availability Domain** is the same as the **Placement** you selected when creating the instance. Also, confirm it is a **Paravirtualized** attachment type.
