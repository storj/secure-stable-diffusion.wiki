## Prerequisites

* [[Launch the Stable Diffusion Web UI|VALDI: Launch the Stable Diffusion Web UI]]

## Find the external port number of Stable Studio

The Stable Diffusion Web UI runs on port 3000. This is the port number inside the Docker container, and it is not directly accessible. In the [[Launch the Docker container in inference mode|VALDI: Launch the Docker container in inference mode]] step, this port was mapped to the host's HTTP port 80. This port is not directly accessible too. The VM forwards it to an external port through the firewall. You can connect to this external port number.

You can find the external port number on the VM info page.

![image](https://github.com/storj/secure-stable-diffusion/assets/468091/0f9cadca-d58b-48d8-94fc-3146b719fed3)

## Connect to the Stable Studio

Open your web browser at the following URL:
```
http://<ip-address>:<external-port-number>
```

Replace `<ip-address>` with the actual IP address of your VM and `<external-port-number>` with the port number identified in the previous step.

## Configure the Stable Diffusion Web UI address

The Stable Studio is launched with the Stable Diffusion Web UI plugin. Enter the address of the Stable Diffusion Web UI backend in the Host URL. Follow the instructions in [[Launch the Stable Diffusion Web UI|VALDI: Launch the Stable Diffusion Web UI]] to find the address of the Stable Diffusion Web UI backend.

_Note: Remove any trailing slash `/` from the address as Stable Studio if there is one._

If you see a status message "Ready without history plugin", you are good to go. Click on the "Generate" button in the top left corner to return to the main screen.

![image](https://github.com/storj/secure-stable-diffusion/assets/468091/e5dd9d0b-66f1-41ef-a5b2-2cc72c7a19b1)

## Select the model and sampler

Expand the Advanced section in the left sidebar.

Click on the "Select a model" drop-down and select a model. 

Click on the "Select a sampler" drop-down and select a sampler.

Note: If you see a drop-down displaying "Loading samplers..." like on the screenshot below and they never load, try refreshing your web browser and repeat the steps.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/3afdf1a7-c370-4d66-84ad-12c3f14daf6d)

## Start dreaming

You are now set to start dreaming in Stable Studio.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/3f304f70-643a-43cd-a5a8-77b9a7ddf1f8)

## Next step

[[Train your model and upload it to Storj|VALDI: Train your model and upload it to Storj]].