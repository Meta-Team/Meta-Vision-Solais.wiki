Jetson Nano Setup
===

本文将介绍 Jetson Nano 基本配置流程，大致流程与 Nvidia 官方教程：[Getting Started With Jetson Nano Developer Kit](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#intro) 相同。

# 准备工作

Jetson Nano 没有内部存储，使用 TF 卡作为外部存储，和树莓派类似。在进行下一步前，你需要准备：
* Jetson Nano。如果使用 5V DC 接口供电：
  * 5V >=3A 的电源适配器
  * 用跳线帽短接 DC 接口上方的 2 pin 针脚
* 至少 32 G 的 microSD 储存卡
* USB 3.0 TF 卡读卡器
  * 不要尝试用 USB 2.0 的...
* HDMI/DP 显示器及连接线
  * HDMI 转 VGA 可能不能识别
* USB 接口的键盘
  * 如果实在没有键盘，后续可以在 Ubuntu 中安装屏幕键盘，但在此之前，你需要通过鼠标复制粘贴找到你要的输入的字母或数字...
* USB 接口的鼠标
* 一台电脑
* 下载好的 Jetson Nano SD 卡系统镜像
  * 实验室公用硬盘上有
  * [Getting Started With Jetson Nano Developer Kit | NVIDIA Developer](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write)，Write Image to the microSD Card。官方连接速度较慢，自己下载的话做好心理准备...
* （可选）网线和网线转 USB 适配器（如需），用于没有可 SSH 的 WiFi （校网 WiFi 不可）时通过有线连接 SSH。
* （可选）USB 无线网卡
  * 请选用 Linux 免驱的 USB 网卡，如 EDIMAX EW-7811Un，一些号称免驱的网卡仅对 Windows 免驱，可搜索树莓派网卡。Realtek 芯片一般对 Linux 支持较好。

如果是部署战队使用的 Jetson Nano，请参考战队 [ONES](robomaster.ones.ai) Jetson Nano 管理文档，并做好相应标记。

# 烧录系统镜像

下载 [balenaEtcher](https://www.balena.io/etcher/)。下文以 macOS 为例。

将 microSD 卡连接到电脑。请确保使用 USB 3.0 的读卡器，否则请做好心理准备...

如果系统提示磁盘“无法识别”或“无法读取”，选择忽略。

![](resources/2021-03-08-21-53-25.png)

在 balenaEtcher 中选择镜像文件，选择 microSD 卡，点击 Flash。

![](resources/2021-03-08-21-54-42.png)

Flash 完成后，还有 Verification 的过程，如果使用 USB 3.0 的读卡器，整个烧录过程大约 10 分钟。

将烧录好的 SD 卡插入 Jetson Nano，连接显示器、键盘、鼠标、电源，Jetson Nano 启动。

# Ubuntu 初始化配置

首次启动可能会卡在启动页面，不要慌张，拔掉电源重新启动即可。

根据 Ubuntu 指引完成初始化。语言建议选择 English，时区选择 Shanghai。

用户名、密码、设备名称，请参照战队 [ONES](robomaster.ones.ai) Jetson Nano 管理文档进行配置。选择 Log in automatically。

系统初始化，重启后进入欢迎界面。

## 关闭自动更新

Jetson Nano 使用 Nvidia 定制的 Ubuntu 系统，不需要自动更新。

右上角菜单 - System Settings... - Software & Updates - Updates - Automatically check for updates - Never。

TODO: image here

## 关闭自动锁定

右上角菜单 - System Settings... - Brightness & Lock - Lock OFF，取消 Require my password when waking from suspend。

# 配置网线直连的局域网

完成[配置网线直连的局域网](配置网线直连的局域网.md)文档中，Jetson 侧配置的部分。

后续步骤需要网络连接，可以使用文档中 PC 侧网络共享的方式，或将 Jetson 连接到有线/无线网。

连接 ZJUWLAN 后需要登陆。连接 eduroam 参考：[Connecting to the eduroam wireless network using Linux (Ubuntu) | Information Systems & Technology | University of Waterloo](https://uwaterloo.ca/information-systems-technology/services/eduroam/connecting-eduroam-wireless-network/linux-ubuntu)

# 安装工具和其他配置

以下的安装和配置不是必须的，根据实际需求安装。

## 基础工具

```shell
```
sudo apt install -y vim curl
```
```

## 屏幕键盘

趁你还有实体键盘时，赶紧安装一个屏幕键盘，除非你想体验一下用鼠标复制粘贴字母来输入...

Software - 搜索 OnBoard - 安装 OnBoard 和 OnBoard Settings。

## 安装 zsh 和 oh-my-zsh

一个好的终端能够极大的提高工作效率。

[Install oh-my-zsh](https://ohmyz.sh/#install)

```shell
sudo apt install -y zsh
```

```shell
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"   # 官网
sh -c "$(curl -fsSL https://gitee.com/mcornella/ohmyzsh/raw/master/tools/install.sh)"  # 镜像源
```

## 配置从 PC 侧使用 SSH Key

使用 SSH Key 可以免去每次输入密码的麻烦，对于 Remote Development 等也是必须的。

如果本地 PC 没有生成过 SSH Key，使用 `ssh-keygen` 生成，参考：[Generating a new SSH key and adding it to the ssh-agent - GitHub Docs](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)


使用 `ssh-copy-id` 拷贝公钥至 Jetson 端：
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub meta@192.168.0.203
```

## 在 Jetson 端生成 SSH Key 并部署到 Github

在一台设备上生成的 SSH Key，是本机的身份认证。SSH Key 由私钥和公钥组成，公钥被分发到需要认证本机身份的设备上（`ssh-copy-id`），而私钥保持在本地。

我们在新配置的 Jetson Nano 上生成一对新的 Key，作为这台设备的认证。不建议将 PC 或者其他 Jetson 的私钥公用。

在 Jetson 运行 `ssh-keygen`，参考：[Generating a new SSH key and adding it to the ssh-agent - GitHub Docs](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)。

将生成的 `/home/meta/.ssh/id_rsa.pub` 传到 GitHub 上。如果想要让这个密钥拥有读写某一个 Repo 的权限，在这个 Repo 的 Settings 中加入密钥，并勾选上写入权限。

![](resources/2019-07-10-12-05-32.png)

如果是授权整个账号的读写权限（等同于保存了 GitHub 的账户密码），在账户 Settings 中加入密钥（这意味着此 Key 可用于访问账号能访问的所有 repo，注意安全风险）。

配置密钥后再 `git clone`，则 push 的时候会自动使用这个密钥。

# 修改历史
* 2020.3.9 liuzikai 初始版本
