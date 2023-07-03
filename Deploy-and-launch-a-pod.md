## Prerequisites

* Create a [RunPod](https://runpod.io?ref=se98m3j8) account
* [Add credits](https://www.runpod.io/console/user/billing) to your RunPod account

## Select the template

You need to select the [Secure Stable Diffusion by Storj](https://runpod.io/gsc?template=3jgnr4mriw&ref=se98m3j8) template. The easiest way to do it is by opening the below link in your web browser:

https://runpod.io/gsc?template=3jgnr4mriw&ref=se98m3j8

This will open the RunPod dashboard and select the "Secure Stable Diffusion by Storj" template.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/76237749-4675-468e-93ab-a15ea4a42a85)

## Secure Cloud vs. Community Cloud

As this RunPod template is focused on security, we recommend deploying it on a VM provided by the Secure Cloud. As an additional benefit, these servers usually have better network speeds than the VMs from the Community Cloud, which saves you time and money when loading the Docker image and AI models during startup.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/12a91c73-1d31-4b72-9d85-d40d7c5157d0)

## Select the VM

There are plenty of VMs to select from. The RTX A5000 GPU is good enough for training and inference with this template. But feel free to experiment with other GPUs.

Click on the Deploy button of the selected VM.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/5dab2eb4-8838-4dbe-8b9c-12b7509df850)

## Customize the deployment

By default, the Docker container will have 10GB of Container Disk (Temporary) storage and 20GB of Volume Disk (Persistent) storage. This should be enough for basic scenarios. If you want to load a large number of AI models and train a lot of checkpoints, consider increasing the size of the Volume Disk. This is done with the Customize Deployment button.

As this RunPod template is focused on security, we recommend turning the Encrypted Volume checkbox on.

You can choose between On Demand (Non-Interruptible) and Spot (Interruptible) deployment. The Spot option is a good way to save money if you don't mind your VM being accidentally stopped. It would be easy to start it up again. All data will be preserved on the Volume Disk.

Optionally, [configure the pod to download your AI models from Storj automatically](https://github.com/storj/secure-stable-diffusion-runpod/wiki/Configure-the-pod-to-download-your-AI-models-from-Storj-automatically).

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/5b5cd8a2-c886-4bd6-a836-69cd0eac619f)

## Deploy the pod

Review your selection and deploy the pod using the Deploy button.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/bda332c7-059d-4b49-b973-2b430e0e948f)

## Wait for the pod to start

The pod is now starting. You can observe the logs using the Logs button.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/042248a7-a695-4caa-8930-e6fd6d3e772d)

## Next step

[Launch the Stable Diffusion Web UI](https://github.com/storj/secure-stable-diffusion-runpod/wiki/Launch-the-Stable-Diffusion-Web-UI).