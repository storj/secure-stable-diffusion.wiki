The template will download the [Stable Diffusion v1.5](https://huggingface.co/runwayml/stable-diffusion-v1-5) AI model by default. You can customize your pod deployment if you want to use a different model from your Storj bucket.

Follow the instructions to [deploy and launch a pod](https://github.com/storj/secure-stable-diffusion-runpod/wiki/Deploy-and-launch-a-pod) until you reach the screen to customize the deployment.

## Customize the deployment

Click on the Customize Deployment button.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/6ef063a0-ad4c-4072-96f4-2a278d4940eb)

## Enter the environment variables

Expand the Environment Variables section and enter the below environment variables.

| Var name | Description |
| -------- | ----------- |
| STORJ_ACCESS | The [access grant](https://docs.storj.io/dcs/concepts/access/access-grants) to use for transferring files from and to your Storj DCS account |
| STORJ_BUCKET | The bucket to use for transferring files from and to your Storj DCS account |
| STORJ_MODEL_PATH | The object key to a specific AI model or a prefix/folder with multiple AI models to automatically download at startup |

If `STORJ_MODEL_PATH` points to an object key prefix, all the files with the prefix will be downloaded. Ensure you have enough space on the Volume Disk (Persistent) storage.

Confirm your changes using the Set Overrides button.

![image](https://github.com/storj/secure-stable-diffusion-runpod/assets/468091/ded4c770-f62c-4343-8390-f622df23cd5a)

## Next step

Continue following the instructions to [deploy and launch a pod](https://github.com/storj/secure-stable-diffusion-runpod/wiki/Deploy-and-launch-a-pod).
