## Prerequisites

* [[Launch the Docker container in inference mode|VALDI: Launch the Docker container in inference mode]]

## Find the external port number of Stable Diffusion Web UI

The Stable Diffusion Web UI runs on port 7860. This is the port number inside the Docker container, and it is not directly accessible. In the [[Launch the Docker container in inference mode|VALDI: Launch the Docker container in inference mode]] step, this port was mapped to the host's HTTPS port 443. This port is not directly accessible too. The VM forwards it to an external port through the firewall. You can connect to this external port number.

You can find the external port number on the VM info page.

![image](https://github.com/storj/secure-stable-diffusion/assets/468091/6dbf877f-858c-49fe-bfd7-ee9ea402715f)

## Connect to the Stable Diffusion Web UI

Open your web browser at the following URL:
```
http://<ip-address>:<external-port-number>
```

Replace `<ip-address>` with the actual IP address of your VM and `<external-port-number>` with the port number identified in the previous step.

## Unleash your creativity

If you configured the Docker container to download your AI models from Storj automatically, the Stable Diffusion Web UI will load them. Otherwise, it will load the default Stable Diffusion v1.5 model.

Follow the [Stable Diffusion Web UI documentation](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki) to create fantastic images.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/6ce118b3-0d7a-4112-8baa-bd7d493a2e6b)

## Next step

[[Launch the Stable Studio|VALDI: Launch the Stable Studio]].