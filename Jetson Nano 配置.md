Jetson Nano 配置指南

# 初步配置

请先详细阅读 Nvidia 官方教程，根据这一教程做到进入 Ubuntu 系统。

[Getting Started With Jetson Nano Developer Kit | NVIDIA Developer](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#intro)

这里以用户名 meta 为例，进行接下来的步骤。本文根据在 Mac 上操作书写，但其他的 Linux 操作系统，甚至是 Win 也是可以的，下文为了清晰，使用”Mac 端“和”Jetson 端“操作。


# 无线网络连接
Jetson Nano 没有无线网卡，但可以通过 USB 插无线网卡。由于 ssh 需要网线接口，加一个无线连接还是挺有必要的。

一般品牌 USB 网卡 Ubuntu 都自带驱动，测试 TP-Link WN721N 即插即用。

连接 ZJUWLAN 后需要登陆。如果连接 eduroam 参考以下文章：

[Connecting to the eduroam wireless network using Linux (Ubuntu) | Information Systems & Technology | University of Waterloo](https://uwaterloo.ca/information-systems-technology/services/eduroam/connecting-eduroam-wireless-network/linux-ubuntu)

# ssh

ssh 允许我们在本地电脑上通过终端操作 Jetson，可以使用剪切板等功能，会更加方便。ssh 只需要网线连接即可，但使用前需要进行一些配置。

ssh 不是必须的，你也可以使用显示器、键盘、鼠标直接操作 Jetson。

## Jetson 侧配置

连接上网线后，Ubuntu 会尝试获取 IP。如果我们将有线连接用作 ssh 连接，需要将有线网配置为 Local。点击右上角网络图标，进入 Configurations：

![](resources/2019-07-05-17-32-05.png)

如无意外，稍作等待后 Ubuntu 会提示网络已连接，在 Mac 端也能看到相应的连接和 **Mac 端**的 IP 地址：

![](resources/2019-07-05-17-34-25.png)

但我们还需要 **Jetson 端**的 IP 地址才能通过 ssh 连接。使用端口扫描的方式实在太慢了，最便捷的方式是在 Jetson 终端使用指令 `ip addr`

![](resources/2019-07-05-17-36-29.png)

在这些信息中寻找 Jetson 的 IP 地址。第一个 lo 是环回，这里 eth0 是有线连接，wlan0 是无线连接的地址。一般 Jetson 和 Mac 端的 IP 会比较相似。如果无法判断，插拔有线连接，看看 `ip addr` 有什么区别。

找到了 IP 地址后就可以在 Mac 端使用 ssh 连接了：

```bash
ssh meta@169.254.58.103
```
![](resources/2019-07-05-17-39-15.png)

## 配置免密登陆

这一步不是必须的，但使之后 ssh 连接更加迅速。

在 Mac 端使用 `ssh-keygen` 生成密钥，再使用 `ssh-copy-id` 拷贝公钥至 Jetson 端：
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub meta@169.254.58.103
```

参考：[ssh配置多台机器免密登录 - 梦岚如雪 - CSDN博客](https://blog.csdn.net/a532672728/article/details/70707290)


# 安装 zsh 和 oh-my-zsh

zsh 是一个优秀的终端，[Oh My Zsh](https://ohmyz.sh/)
 是一个优秀的插件，安装这两者可以使你的终端使用体验更加良好，无论是直接使用还是通过 ssh。这不是必须的。

使用 `apt-get` 安装程序前，需要先更新：

```bash
sudo apt-get update
```
如果失败，先尝试重启。首次使用会花费比较长时间。

```bash
sudo apt-get -y install zsh
sh -c "$(wget https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh -O -)"
```

将 zsh 设置为默认终端，重启后生效

# 配置 Github ssh 密钥

这次，在 Jetson 端使用 `ssh-keygen`，将生成的 `id_rsa.pub` 传到 GitHub 上。

如果想要让这个密钥拥有读写某一个 Repo 的权限，在这个 Repo 的 Settings 中加入密钥，并勾选上写入权限。

![](resources/2019-07-10-12-05-32.png)

如果是授权整个账号的读写权限（等同于保存了 GitHub 的账户密码），在账户 Settings 中加入密钥。

配置密钥后再 `git clone`，则 push 的时候会自动使用这个密钥

# 配置 Vision 环境

```bash
sudo apt-get -y install cmake libboost-all-dev
```

# 附录
* [Jetson Nano Hardware Design Documentation - NVIDIA Developer Forums](https://devtalk.nvidia.com/default/topic/1055512/jetson-nano-hardware-design-documentation/)
* [Ubuntu系统上轻松截图的几种方法介绍 - 51CTO.COM](http://os.51cto.com/art/200903/113091_all.htm)
* [利用ssh传输文件 - jiangyao - 博客园](https://www.cnblogs.com/jiangyao/archive/2011/01/26/1945570.html)
* [NVIDIA Jetson Nano J41 Header Pinout - JetsonHacks](https://www.jetsonhacks.com/nvidia-jetson-nano-j41-header-pinout/)
* [JetsonNano - Serial Console - YouTube](https://www.youtube.com/watch?v=xTwa0QBB0f0)

