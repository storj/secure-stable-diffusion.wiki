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

Wait until the VM status turns to Running.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/7462c203-5fb5-4c25-ac4c-94a2e404d5d1)

## Connect to the VM

Open the command terminal of your operating system and execute the command from the previous step to connect to the VM via SSH.

When prompted, enter the password (again, you should have it from the previous step).

TODO

## Next step

Launch the Docker container in inference mode.