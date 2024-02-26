there are some steps
## 启动 stable diffusion web ui 服务

下载服务端在github 上的仓库 [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)

运行一次，确保所有的功能都安装成功

## 启动服务

启动服务需要添加两个参数在启动参数中 `--api --listen`

例如在 windows 上: `.\webui.bat --api --listen`

如果还有其他的启动参数，比如`--xformers`等。你需要确保这两个参数被放进启动参数中即可

## 从 sd-webui-aki 启动

如果用的是这种启动方式而不是命令行，请按照下图配置

![](https://github.com/AllenTom/diffusion-client/assets/7824261/0dce4cc7-bf01-4d10-be5a-cbe523743b73)

确保这两个选项被开启即可



## 找到服务的访问地址

一般来说在同一个局域网(wifi路由器)下，手机和服务端的 app实在同一个局域网下的。

找到开启服务的电脑所在的局域网 ip, 比如 `192.168.xx.xx`

默认的服务端口是 7860，如果有设置过其他端口，以设置过的那个端口为准

## 连接 app
 在这里输入服务地址，包括刚才说的服务 ip 和端口，例如:`IP 地址:端口`

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/0bd5461e-148c-45d7-905c-ececd2c22c2e" width="120px" />

## 修改提示词

在绘画的界面下，点击参数按钮

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/61fa8cb1-ef11-426f-9116-a6dac269901c" width="120px" />


在打开的参数面板中，点击提示词

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/d22fcbda-cc62-48b9-80e1-cd3fba7b8b64" width="120px" />

切换至库选项

写下提示词，完成后点击加号添加，多个提示词的话，每写完一个就点击一次添加

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/f24f5f80-5277-4b34-8546-f96ae7cf2e2f" width="120px" />


点击确认

点击生成按钮来生成图片

<img src="https://github.com/AllenTom/diffusion-client/assets/7824261/9d73b576-d81f-4b8c-8148-0649d4de1006" width="120px" />
