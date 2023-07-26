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