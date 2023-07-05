Playing with the stock Stable Diffusion models is fun, but eventually, you will want to train your own model. The template has a Jupyter notebook to guide you in fine-tuning a Stable Diffusion model with [DreamBooth](https://dreambooth.github.io/).

## Find your token for JupyterLab

JupyterLab is deployed with secure access enabled. It requires an access token, which RunPod generated for you when creating the Docker container.

To get to the access token, click on the hamburger button of your pod and select the Edit Pod menu item.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/53761b72-4a6f-4609-aa79-47d0a3567862)

Expand the Environment Variables sections, find the JUPYTER_PASSWORD variable, and copy its value to the clipboard.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/b309d47f-d57b-4d98-86e5-cb6874c17b2d)

## Connect to JupyterLab

The JupyterLab runs on port 8888.

Click on the "Connect to HTTP Service [Port 8888]" button, and it will open in a separate tab in your web browser.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/33f296d5-6905-46ff-9a73-e3de255a7aa6)

Paste the password from the clipboard in the "Password or token" field and click the "Log in" button.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/910bbc25-259f-49e6-b7f0-221b50fc1dc1)

## Train your model

You are now in the JupyterLab interface. Look at the file browser sidebar on the left. Find the `DreamBooth_Stable_Diffusion.ipynb` file and double-click it. 

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/59588826-7077-4915-bedf-90ce4d60e374)

The notebook will open. Follow the instructions inside the notebook on how to train your model with DreamBooth.

To execute a step from the notebook, click on the Play button or use the `Ctrl+Enter` keyboard shortcut.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/d73d62b0-320d-4a83-8851-ab7b29f1f32e)
