Infinite Ez uses [openSUSE MicroOS](https://microos.opensuse.org/) as its base operating system. However, DigitalOcean, as many cloud vendors, does not provide MicroOS out of-the-box unfortunately.

In this article you'll learn how to upload openSUSE MicroOS to DigitalOcean, configure it with Droplet Console and then deploy Infinite Ez.

Don't worry, we'll soon have an image of Infinite Ez on the marketplace so you can deploy with a single click. :zap:

## Downloading the openSUSE MicroOS image

1. Navigate to openSUSE MicroOS [official site](https://en.opensuse.org/Portal:MicroOS/Downloads);

1. Get the download URL for the `x86_64` version of [QEMU image](https://download.opensuse.org/tumbleweed/appliances/openSUSE-MicroOS.x86_64-ContainerHost-kvm-and-xen.qcow2) from the **Base System + Container Runtime Environment** column;

    ![Get the download URL for the `x86_64` version of QEMU image](https://github.com/user-attachments/assets/3ad20d97-3a41-445b-9ecb-17866c162e3e)

## Uploading the openSUSE MicroOS image to DigitalOcean

1. Access the [DigitalOcean Console](https://cloud.digitalocean.com/);

1. Navigate to **Backups & Snapshots**;

1. Click on [**Custom Images**](https://cloud.digitalocean.com/images/custom_images) tab;

1. Click on **Import via URL**:

    ![Import QEMU image on DigitalOcean](https://github.com/user-attachments/assets/13a61b5b-877f-4c5b-9c9c-15b20cb7f93e)

1. Paste the download URL and click on **Next**;

    In the **Upload an Image** modal, search for **SUSE** or **openSUSE** on **Distribution** field, but if it doesn't exist, select **Unknown**.

    Don't forget to select the region you want to build the droplet in the **Choose a datacenter region** section.

1. Edit or fill up the other fields if you want;

    ![Upload an Image modal](https://github.com/user-attachments/assets/7c27c02b-ed3e-47b1-9ec7-9e9b8a661572)

>[!NOTE]
> You can add this image to another regions later

>[!TIP]
> This process will take long (more than 30 minutes)
>
> May be a good time to take a coffee :coffee:

>[!TIP]
> ... Or you can download the image to your machine and upload it using the **Upload Image** button, instead of **Import via URL**
>
> This way might be a little faster :zap:

## Creating a new droplet

> [!NOTE]
> Infinite Ez runs on `512MB` droplets, but we usually recommend `2GB RAM` for a basic deployment.

1. Navigate to [Create a new droplet](https://cloud.digitalocean.com/droplets/new)

1. Select the **Region** and **Datacenter** where you uploaded the MicroOS image

1. Click on the **Custom Images** tab to find the uploaded image:

    ![Choose the Region and Datacenter](https://github.com/user-attachments/assets/419aa8bf-451d-48e2-bc05-c2f3465b28b7)

1. Select a size for the droplet

1. Add an additional volume

    1. Choose at least `50GB`

    1. Select **Manually Format & Mount**

1. Select your preferred way of authentication, but we recommend you to use **SSH keys**

1. Give the droplet a name. Usually the hostname is used

1. After reviewing, hit the **Create Droplet** button

## Accessing the droplet to configure the MicroOS

1. Navigate to the droplet page

1. On the left menu, click on **Access** and click on **Lauch Recovery Console**

    ![Launch Recovery Console](https://github.com/user-attachments/assets/96fe7cb6-d19d-4de8-a1c5-e641fe25e83d)

1. When the connection is established you should see the setup wizard from MicroOS

    ![MicroOS Setup Wizard](https://github.com/user-attachments/assets/70c119c3-08bf-4d36-8593-df8af38f3578)

1. The setup wizard will request the following:

    - Keyboard layout
    - The timezone
    - A password for `root`
    - The option to create SSH keys, but we'll skip this for now
    - The creation of a user, which we'll also skip

    Once the wizard is finished, the droplet should reboot and you'll see just a login section:

    ![MicroOS Boot](https://github.com/user-attachments/assets/e830f880-0f51-45f6-b1f8-1d8609770a15)

1. Still on **Recovery Console**

    1. Log in as `root`

    1. Use `curl` to upload your SSH public key and save it as the `/root/.ssh/authorized_keys` file:

      ```bash
      curl -skL https://yoursite.com/your_public_key -o /root/.ssh/authorized_keys
      ```

1. Exit from your logged-in session and close the **Recovery Console**

> [!IMPORTANT]
> You can also use https://gist.github.com or https://pastebin.com to host your SSH public key.
>
> Just make sure you're saving the raw version of your SSH key, so there is no HTML tags in it.

## Infinite Ez installation

> [!IMPORTANT]
> You will now need to get the Public IPv4 address of your droplet
>
> As DigitalOcean droplets have ephemeral IPv4, you have the option to add a **Reserved Public IPv4**, but this is up to you

1. Open a terminal or PuTTY session in your computer

1. Attempt to connect via SSH as `root` with the public IP address of the droplet and the private key matching the public key you uploaded to `root` user

    ```bash
    ssh root@your_public_ip -i /path/to/your/private_key
    ```

1. Once connected, set your hostname;

    ```bash
    hostnamectl set-hostname myhostname
    ```

    Replace `myhostname` with your desired hostname (Fully Qualified Domain Name).

1. Create the `/var/infinite/` directory

    ```bash
    mkdir /var/infinite
    ```

1. Upload the Infinite Ez zipped binary to it, unzip it and set the **execute** permission

    ```bash
    curl -skL https://github.com/goinfinite/ez-issue-tracker/releases/download/v0.1.3/ez_0-1-3_x86_64.tar.gz -o /var/infinite/ez.tar.gz
    tar -xzf /var/infinite/ez.tar.gz -C /var/infinite/
    chmod +x /var/infinite/ez
    ```
    _Note: This `curl` command is using a fixed version of Ez release. We encourage you to get the latest release version at the [Releases](https://github.com/goinfinite/ez-issue-tracker/releases/) page._

1. Run the install command

    ```bash
    /var/infinite/ez sys-install
    ```

    The droplet will reboot twice, don't worry, it's expected.

1. Check if the service is running fine

    ```bash
    systemctl status ez
    ```

    If the service is not running, you can see what happened by checking this command:

    ```bash
    systemctl status sys-install-continue
    ```

    This command will tell you if there was any error during the installation process. After fixing the error, you can run the `sys-install` command again.

1. Create the first user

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
