## Open the Connect screen

When your Docker container starts, you can connect to the provided services using the Connect button.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/14cafa04-a937-405b-8211-dbfaa61c21b4)

## Connect to the Stable Studio

The Stable Studio runs on port 3000.

Click on the "Connect to HTTP Service [Port 3000]" button, and it will open in a separate tab in your web browser.

_Note: Don't get discouraged if the button is yellow instead of purple. For some reason, RunPod cannot detect that the Stable Studio is already running._

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/76836bce-3884-4f4d-9e31-4763ce1db266)

## Configure Stable Studio

Stable Studio requires a little configuration. Go ahead and click on the cogs button at the top right corner to open the Settings screen.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/284d7135-8de9-4b39-89e4-c99b952bdfa0)

## Configure the Stable Diffusion Web UI address

The Stable Studio is launched with the Stable Diffusion Web UI plugin. Enter the address of the Stable Diffusion Web UI backend in the Host URL. You can take the address from the web browser's address bar when you [launch the Stable Diffusion Web UI](https://github.com/storj/secure-stable-diffusion-runpod/wiki/Launch-the-Stable-Diffusion-Web-UI).

_Note: Remove any trailing slash `/` from the address as Stable Studio if there is one._

If you see a status message "Ready without history plugin", you are good to go. Click on the "Generate" button in the top left corner to return to the main screen.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/b9f9e213-5439-492f-a8c7-4e215e970149)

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

[Train your model and upload it to Storj](https://github.com/storj/secure-stable-diffusion-runpod/wiki/Train-your-model-and-upload-it-to-Storj).
