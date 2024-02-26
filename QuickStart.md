there are some steps
## Set up stable diffusion web ui

Clone the github repository [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)
 and run it once to ensure correct installation

## Run stable diffusion web ui api service

Run web ui with flag `--api --listen`

Full command in windows `.\webui.bat --api --listen`

If there are other startup parameters,like `--xformers` etc, you can also add them. Just make sure that the two flags above are added.

## If Use sd-webui-aki

If you use sd-webui-aki to start instead of the command line, please follow the settings.

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/f25d71aa-cf6e-43ea-8c1a-bb56d5aee827"/>

Enable two options to run.


## Connect to service

Make sure your phone and service running in same local network,or it can accessible from other network.

Find you service ip in network,like `192.168.xx.xx`

Service Port are 7860 in sdw defualt options.If another port is defined, use that port

## Run app
Enter the service address found above

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/0bd5461e-148c-45d7-905c-ececd2c22c2e" width="120px" />

## Write prompt

In draw, click Params button.

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/61fa8cb1-ef11-426f-9116-a6dac269901c" width="120px" />


In opened dialog,click prompt item to edit prompt

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/d22fcbda-cc62-48b9-80e1-cd3fba7b8b64" width="120px" />

Switch tab to library

Put your prompt to text input and click add icon button to add

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/f24f5f80-5277-4b34-8546-f96ae7cf2e2f" width="120px" />


Click confirm to apply prompt

Click generate button to generate image

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/9d73b576-d81f-4b8c-8148-0649d4de1006" width="120px" />
