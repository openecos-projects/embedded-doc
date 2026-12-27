# 星空 C2 Pico 快速上手

本文使用 ECOS SDK 3.0.0 在 C2 Pico 上运行 `hello`。请准备 C2 Pico、HFP-LINK 烧录器及其配套排线、支持传输数据的 USB 线。以下以 Windows 和 WSL 为例。编译在 VS Code 的 Ubuntu 终端中完成，烧录和串口监视在 Windows 中完成。

!!! tip "macOS 用户"

    在 macOS 上无需 WSL 或 VS Code，可直接在终端完成全部流程，参见[星空 C2 Pico 快速上手（macOS）](quickstart2-macos.md)。

## 安装 SDK 3.0.0

以下以 Windows 上的 WSL 2 和 Ubuntu 24.04 为例。先在 VS Code 中连接 WSL，选择 **终端 → 新建终端**，后面的命令都在 Ubuntu 终端运行。首次安装时，安装器需要联网下载工具链和构建依赖。已安装 SDK 3.0.0 的读者可以直接进行本节最后的验证。参见 [SDK 3.0 安装说明](https://embedded.openecos.com/zh-cn/latest/page/sdk/v3.0/install/)。

### 下载安装包

1. 打开SDK 3.0.0发布页，确认标题为 **ECOS Embedded SDK 3.0.0**，然后向下滚动到页面底部的 **Assets** 区域。 [SDK 3.0.0 发布页](https://github.com/openecos-projects/embedded-sdk/releases/tag/v3.0.0)

   ![确认 SDK 版本为 3.0.0，并向下滚动到 Assets](../../../res/img/sdk/sdk%203.0.0/install-01-release.webp)

2. 展开 **Assets**，点击 **`ecos-embedded-sdk-3.0.0.tar.gz`** 下载正式版安装包。

   ![在 Assets 中选择 ecos-embedded-sdk-3.0.0.tar.gz](../../../res/img/sdk/sdk%203.0.0/install-02-download.webp)

### 将安装包复制到 WSL

在 VS Code 的 Ubuntu 终端运行以下命令，创建并进入 `~/sdk-install`。最后一行会用 Windows 文件资源管理器打开这个 WSL 目录。

```bash
mkdir -p ~/sdk-install
cd ~/sdk-install
explorer.exe .
```

![在 Ubuntu 终端创建 sdk-install 目录，并用资源管理器打开](../../../res/img/sdk/sdk%203.0.0/install-03-open-wsl-folder.webp)

把下载好的 `ecos-embedded-sdk-3.0.0.tar.gz` 复制到资源管理器打开的 `sdk-install` 目录。

![将 SDK 安装包复制到 WSL 的 sdk-install 目录](../../../res/img/sdk/sdk%203.0.0/install-04-copy-archive.webp)

回到 Ubuntu 终端，运行以下命令确认目录中能看到安装包。

```bash
ls -lh
```

![在 Ubuntu 终端确认当前目录中有 ecos-embedded-sdk-3.0.0.tar.gz](../../../res/img/sdk/sdk%203.0.0/install-05-check-archive.webp)

如果列表中还有同名的 `:Zone.Identifier` 文件，它是 Windows 为下载文件附加的来源信息。下一步解压以 `.tar.gz` 结尾的安装包即可。

### 解压并安装

SDK 需要 Python 3.9 或更高版本。先用 `python3 --version` 检查版本，然后解压安装包并进入解压后的目录。

```bash
cd ~/sdk-install
tar -xzf ecos-embedded-sdk-3.0.0.tar.gz
cd ecos-embedded-sdk-3.0.0
ls tools/install.py
```

终端返回 `tools/install.py` 后，就可以在当前目录运行安装脚本。

![在 WSL 解压 SDK 后进入安装目录，确认 tools/install.py 存在](../../../res/img/sdk/sdk%203.0.0/install-06-extract-archive.webp)

创建一个 Python 虚拟环境，供安装脚本使用。Ubuntu 24.04 中，如果创建环境时提示 `ensurepip is not available`，先执行 `sudo apt update` 和 `sudo apt install python3-venv`，然后重新运行创建环境的命令。

```bash
python3 -m venv ~/sdk-install/.install-venv
~/sdk-install/.install-venv/bin/python tools/install.py --dry-run
```

查看 `Versioned install path` 一行，确认安装路径以 `/3.0.0` 结尾。预览还会列出需要的 RISC-V 工具链和构建依赖。

![SDK 3.0.0 的安装预览，终端列出版本目录和工具链](../../../res/img/sdk/sdk%203.0.0/install-07-preview.webp)

确认预览结果后，执行正式安装。安装器会注册 SDK，并准备所需的工具链和构建依赖。

```bash
cd ~/sdk-install/ecos-embedded-sdk-3.0.0
~/sdk-install/.install-venv/bin/python tools/install.py
```

安装完成后，输出会显示 `Active SDK: 3.0.0` 和 `Toolchain: installed`。

![正式安装 SDK 3.0.0，终端显示已激活的 SDK 和已安装的工具链](../../../res/img/sdk/sdk%203.0.0/install-08-install-sdk.webp)

### 验证 SDK 和工具链

安装完成后，在 VS Code 中新建一个 Ubuntu 终端，或在当前终端运行 `source ~/.bashrc` 重新加载环境，然后执行以下命令。

```bash
ecos --version
ecos sdk current
ecos toolchain status
```

`ecos --version` 应显示 `ecos 3.0.0`，`ecos sdk current` 应显示当前 SDK 为 `ecos-embedded-sdk 3.0.0`，工具链状态应显示 `State: installed`。确认后再创建工程。

![在 Ubuntu 终端验证 SDK 安装，CLI 和当前 SDK 均为 3.0.0，工具链状态为 installed](../../../res/img/sdk/sdk%203.0.0/01-sdk-version.webp)

## 创建工程

### 创建 C2 Pico 的 Hello 工程

在 SDK 目录之外建一个工作目录，然后从 `hello` 示例创建工程。C2 Pico 的板卡标识是 `starrysky-c2`，对应的芯片目标是 `ysyx-c2`。

```bash
mkdir -p ~/ecos-workspace
cd ~/ecos-workspace
ecos project create hello --name c2-hello --board starrysky-c2
cd c2-hello
```

出现 `Project created`，并且输出显示 `Board: starrysky-c2` 和 `Target: ysyx-c2`，就说明工程已按 C2 Pico 的配置创建。执行 `cd c2-hello` 后，终端提示符应显示 `~/ecos-workspace/c2-hello`，后面的校验和构建都在这里运行。也可以在创建前运行 `ecos project list` 查看 SDK 提供的其他示例。

![在 Ubuntu 终端为 C2 Pico 创建 c2-hello 工程，输出显示板卡 starrysky-c2 和目标 ysyx-c2](../../../res/img/sdk/sdk%203.0.0/02-create-project.webp)

### 检查工程并生成配置

```bash
ecos validate --project .
ecos configure --project .
```

看到 `Project is valid` 表示校验通过。执行 `ecos configure` 后，`Project configuration updated` 表示已生成或更新配置，`Project configuration already current` 表示已有配置可以直接使用。这两种提示都可以继续构建。本例使用 C2 Pico 的默认配置。

![Ubuntu 终端显示工程校验通过，已有配置处于最新状态](../../../res/img/sdk/sdk%203.0.0/03-validate-configure.webp)



### 编译 Hello 固件

```bash
ecos build --project .
```

看到 `Project built` 表示构建完成。终端列出的 `build/retrosoc_fw.bin` 是下一步要烧录的文件。

![Ubuntu 终端中运行 ecos build，构建成功并生成 build/retrosoc_fw.bin](../../../res/img/sdk/sdk%203.0.0/04-build.webp)

### 在 Windows 中找到固件

在同一个 WSL 终端运行下列命令，打开 Windows 文件资源管理器中的 `build` 目录。找到 `retrosoc_fw.bin`，之后把这个文件复制到烧录器磁盘。

```bash
(cd build && explorer.exe .)
```

![从 WSL 执行命令，在 Windows 文件资源管理器中打开 c2-hello 的 build 目录](../../../res/img/sdk/sdk%203.0.0/05-find-firmware.webp)

在 `build` 目录中找到并选中 `retrosoc_fw.bin`。文件较多时，可以在资源管理器右上角搜索完整文件名。下一节将把这个 BIN 文件复制到烧录器磁盘。

![在 build 目录的文件列表中，红框和箭头标出待烧录的 retrosoc_fw.bin](../../../res/img/sdk/sdk%203.0.0/05-select-firmware.webp)

## 烧录与串口监视

### 将 HFP-LINK 接到 C2 Pico

断电时，用配套排线连接 C2 Pico 顶端的 **6 针下载接口**与 HFP-LINK。核对插头方向后，将 HFP-LINK 切到烧录档，再用 USB 数据线连接烧录器和电脑。

![C2 Pico 通过 6 针排线连接 HFP-LINK，红框和箭头标出烧录器的拨动开关](../../../res/img/sdk/sdk%203.0.0/06-connect-programmer.webp)

### 把固件复制到烧录器磁盘

打开 Windows 文件资源管理器的 **此电脑**，找到接入烧录器后出现的 `YSYX-HFPLnk` 磁盘。下图中，Windows 将它识别为 `G:` 盘，打开后可看到 `STATE.TXT`。实际盘符以电脑分配的为准。

![Windows 识别出 YSYX-HFPLnk 的 G 盘，复制固件前可以看到 STATE.TXT](../../../res/img/sdk/sdk%203.0.0/06-detected-drive.webp)

把第 5 步找到的 `retrosoc_fw.bin` 复制到 `YSYX-HFPLnk` 的根目录，等待烧录完成。写入会覆盖板载 Flash 中原有的应用固件。

![Windows 资源管理器显示 retrosoc_fw.bin 已复制到 YSYX-HFPLnk 的根目录](../../../res/img/sdk/sdk%203.0.0/07-copy-firmware-2.webp)

待文件复制完成后，用记事本打开 `STATE.TXT` 查看写入结果。本次实测显示 `write successful !!!`，表示固件已写入板载 Flash。确认写入成功后，再切换到运行档。

### 切回运行档并连接板卡串口

确认烧录成功后，拔下 HFP-LINK 的 USB 数据线，将 HFP-LINK 的开关拨到运行档，也就是烧录时的另一档。再把 USB 数据线接到 **C2 Pico 本体底端的 Type-C 接口**，由板卡的 USB 转串口芯片提供串口通信。

![切换 HFP-LINK 到运行档，并将 USB 数据线换接到 C2 Pico 底端的 Type-C 接口](../../../res/img/sdk/sdk%203.0.0/08-run-mode.webp)

### 打开串口监视

在 Windows 的 **设备管理器 → 端口（COM 和 LPT）** 中找到 **Silicon Labs CP210x USB to UART Bridge**，记下括号里的 COM 编号。本次实测为 `COM6`，操作时以自己的电脑显示为准。

![设备管理器识别到 Silicon Labs CP210x USB to UART Bridge，实测端口为 COM6](../../../res/img/sdk/sdk%203.0.0/09-find-com-port.webp)

打开 XCOM，选择刚才找到的端口，设置 **115200 波特率、8 位数据位、1 位停止位、无校验、无流控**。点击 **打开串口**。当按钮变为 **关闭串口** 时，串口已经打开。

### 按 RST 并检查输出

串口打开后，按一下 C2 Pico 板上的 **RST**。下图标出复位键和板卡 Type-C 接口的位置。

![C2 Pico 板卡图，红框和箭头标出板载 RST 复位键和用于串口通信的 Type-C](../../../res/img/sdk/sdk%203.0.0/10-reset-board.webp)

在 XCOM 的接收区看到 `Hello, World!`，说明刚烧录的 Hello 固件已经在 C2 Pico 上运行并输出串口日志。下图为使用 `COM6` 的实际结果。需要重新观察启动日志时，再按一次 **RST**。

![C2 Pico 实板串口输出 Hello, World!，XCOM 右侧显示 COM6 和 115200 波特率](../../../res/img/sdk/sdk%203.0.0/10-hello-output.webp)

找不到 COM 端口时，先检查 USB 线是否支持数据传输，并确认接在 C2 Pico 本体。如果端口能打开但没有输出，确认烧录器的 `STATE.TXT` 已报告写入成功、HFP-LINK 已切到运行档、串口参数正确，再按一次 **RST**。
