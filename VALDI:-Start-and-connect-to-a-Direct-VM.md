## Prerequisites

* Create a [VALDI](https://valdi.ai/signup?ref=LdwHNPBZ) account
* [Add credits](https://valdi.ai/dashboard/account) to your account

## Go to the Direct services

Log in to the [VALDI dashboard](https://valdi.ai/dashboard) and select the "Direct" button from the VALDI Services section.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/e2d44f42-fd1c-4d14-a834-a46381626c10)

## Select a GPU

While under the Virtual Machines section, look at the available VMs. Select a GPU with 16 GB RAM or more.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/edbfceab-29b0-4713-b63b-713206151d54)

## Configure the VM

Recommended specification:

* Number of vCPUs: `8`
* Amount of RAM (GB): `16`
* Number of GPUs: `1`
* Local Storage Size (GB): `50` or more
* Operating System: Ubuntu
* Select the checkboxes for all ports

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/a1751dd7-74ba-498c-8c2b-07db645a3851)

## Launch the VM

Click the Launch Virtual Machine button.

Review the price on the confirmation dialog and click the Launch Virtual Machine button again.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/3bbfcafc-c274-4b55-bbcf-9a379c4203df)

Copy the connect info for the VM to a safe place. You will need this info to connect to the VM in the next step. The first line is the SSH command to execute in the Terminal. The second line is the password to authenticate with.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/2aa8297a-175b-4fa6-b718-cacc31548c80)

Click the Okay button. You will be redirected to the Your Session section.

## Connect to the VM

The Your Session section should show the VM status as Running. Click it.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/7462c203-5fb5-4c25-ac4c-94a2e404d5d1)

This opens the VM info. Look at the SSH Port field. If it displays the SSH port number (e.g. 10001), you can continue with the next step and connect to the VM.

If the SSH port number is not displayed yet, the SSH agent is still starting. Wait a little bit and refresh the page until the SSH port number is displayed.

![image](https://github.com/storj/secure-stable-diffusion/assets/468091/0f978c5f-e493-4916-a68f-a56744492217)

Open the command terminal of your operating system and execute the command from the previous step to connect to the VM via SSH.

```
ssh -p <ssh-port> user@<ip-address>
```

Replace `<ssh-port>` and `<ip-address>` with the actual SSH port and IP address of your VM.

Respond with `yes` if prompted to accept a key fingerprint.

When prompted, enter the password (again, you should have it from the previous step).

You should see a `Welcome to your VALDI Direct server.` message and system information.

![image](https://github.com/storj/secure-stable-diffusion/assets/468091/904e37e5-7b2f-4f89-8112-9f719437bf41)

You are now connected to the VM.

## Next step

[[Launch the Docker container in inference mode|VALDI: Launch the Docker container in inference mode]].