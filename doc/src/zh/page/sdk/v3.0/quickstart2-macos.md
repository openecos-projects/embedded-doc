# 星空 C2 Pico 快速上手（macOS）

本文使用 ECOS SDK 3.0.0 在 macOS 上为 C2 Pico 编译并运行 `hello`。请准备 C2 Pico、HFP-LINK 烧录器及其配套排线、支持数据传输的 USB 线。macOS 上无需 WSL 或 VS Code，以下命令都在 macOS 的“终端”中执行，源码可以用任意编辑器编辑。

!!! info "已实测环境"

    Apple Silicon（arm64），macOS 27.2.1，Homebrew Python 3.14.6。Intel Mac 的工具链归档也在 SDK 清单中（`darwin-x64`），但本文步骤以 Apple Silicon 为例。

## 前置条件

- Python 3.9–3.14，且 `python3 -m pip` 可用。
- 首次安装需要访问 GitHub 与 PyPI（下载 SDK、xPack 工具链和构建依赖）。
- 约 2 GB 可用磁盘空间（工具链归档约 383 MiB，解压后约 1.5 GB）。

!!! warning "Python 版本"

    SDK 3.0.0 使用 Python 3.9–3.14 验证。若 `python3 --version` 显示 3.15 或更高，安装会在依赖阶段因为 `PyYAML==6.0.3` 没有对应预编译 wheel 而失败。此时请换用受支持的 Python（例如 Homebrew 的 `python3.14`）执行安装命令，详见文末“常见问题”。

## 安装 SDK 3.0.0

### 下载并校验安装包

```bash
mkdir -p ~/sdk-install
cd ~/sdk-install

curl -fLO https://github.com/openecos-projects/embedded-sdk/releases/download/v3.0.0/ecos-embedded-sdk-3.0.0.tar.gz
curl -fLO https://github.com/openecos-projects/embedded-sdk/releases/download/v3.0.0/SHA256SUMS

# 只校验刚下载的安装包
grep 'ecos-embedded-sdk-3.0.0.tar.gz' SHA256SUMS | shasum -a 256 -c -

tar -xzf ecos-embedded-sdk-3.0.0.tar.gz
cd ecos-embedded-sdk-3.0.0
ls tools/install.py
```

看到 `ecos-embedded-sdk-3.0.0.tar.gz: OK`，并且终端返回 `tools/install.py` 后继续。

### 运行安装器

先确认 Python 版本：

```bash
python3 --version
```

然后预览并执行安装：

```bash
python3 tools/install.py --dry-run
python3 tools/install.py
```

如果默认 `python3` 是 3.15，改用受支持的 Python 执行，例如：

```bash
python3.14 tools/install.py --dry-run
python3.14 tools/install.py
```

安装器会自动安装锁定版本的 Python 依赖、CMake 和 Ninja，并在缺失时下载校验 xPack RISC-V GCC 15.2.0-1（macOS arm64 归档）。安装完成后重新加载 Zsh 配置：

```bash
source ~/.zshrc
ecos --version
ecos sdk current
ecos toolchain status
```

`ecos --version` 应显示 `ecos 3.0.0`，`ecos sdk current` 应显示 `ecos-embedded-sdk 3.0.0`，`ecos toolchain status` 应显示 `State: installed`。

!!! note "macOS 默认路径"

    - SDK：`~/Library/Application Support/ECOS/SDKs/3.0.0/`
    - 工具链：`~/Library/Application Support/ECOS/toolchains/`
    - CLI：`~/.local/bin/ecos`

## 创建并编译 Hello 工程

在 SDK 目录之外创建工作目录，然后从 `hello` 示例创建 C2 Pico 工程。C2 Pico 的板卡标识是 `starrysky-c2`，对应的芯片目标是 `ysyx-c2`。

```bash
mkdir -p ~/ecos-workspace
cd ~/ecos-workspace
ecos project create hello --name c2-hello --board starrysky-c2
cd c2-hello
```

看到 `Project created`，并且输出显示 `Board: starrysky-c2` 和 `Target: ysyx-c2`，说明工程已按 C2 Pico 创建。接着校验、生成配置并编译：

```bash
ecos validate --project .
ecos configure --project .
ecos build --project .
```

看到 `Project is valid`、`Project configuration updated`（或 `Project configuration already current`）和 `Project built` 表示成功。编译产物位于 `build/`，其中 `build/retrosoc_fw.bin` 是下一步要烧录的文件。

## 连接 HFP-LINK 并烧录

### 将 HFP-LINK 接到 C2 Pico

断电时，用配套排线连接 C2 Pico 顶端的 **6 针下载接口**与 HFP-LINK。核对插头方向后，将 HFP-LINK 侧边的开关拨到烧录档，再用 USB 数据线连接 HFP-LINK 和 Mac。

![C2 Pico 通过 6 针排线连接 HFP-LINK，红框和箭头标出烧录器的拨动开关](../../../res/img/sdk/sdk%203.0.0/06-connect-programmer.webp)

### 把固件复制到烧录器磁盘

macOS 会把烧录器挂载为 `/Volumes/YSYX-HFPLnk`。可以在 Finder 中把 `retrosoc_fw.bin` 拖入该磁盘，也可以用终端复制：

```bash
cp ~/ecos-workspace/c2-hello/build/retrosoc_fw.bin /Volumes/YSYX-HFPLnk/
sync
```

!!! note "可移除卷权限"

    如果访问 `/Volumes/YSYX-HFPLnk` 提示 `Operation not permitted`，到 **系统设置 → 隐私与安全性 → 文件和文件夹**，为运行命令的“终端”打开 **可移除卷** 权限（或给“终端”开启 **完全磁盘访问权限**），然后重新执行命令。

烧录器识别到 BIN 后会自动写入并移除该文件。写入会覆盖板载 Flash 中原有的应用固件。macOS 对挂载卷的目录和文件内容可能有缓存，复制后立即查看 `STATE.TXT` 可能仍是旧的默认提示，`ls` 也可能报 `RETROS~2.BIN` 或只看到 `._retrosoc_fw.bin`（macOS 生成的 AppleDouble 元数据文件，可忽略或删除）。重新挂载以刷新：

```bash
diskutil unmount /Volumes/YSYX-HFPLnk
diskutil list                       # 找到 YSYX-HFPLnk 对应的设备节点，例如 /dev/disk6
diskutil mount /dev/disk6           # 将 disk6 替换为实际设备节点
cat /Volumes/YSYX-HFPLnk/STATE.TXT
```

看到 `write successful !!!`，表示固件已写入板载 Flash。确认写入成功后，再切换到运行档。如果重新挂载时设备已自动重新枚举，重新插拔 HFP-LINK 的 USB 线后再查看即可。

## 切回运行档并打开串口监视

确认烧录成功后，拔下 HFP-LINK 的 USB 数据线，将 HFP-LINK 的开关拨到运行档（烧录时的另一档）。再把 USB 数据线接到 **C2 Pico 本体底端的 Type-C 接口**，由板载 USB 转串口芯片提供串口通信；确认 C2 Pico 的电源开关已打开、红色电源指示灯亮起。

![切换 HFP-LINK 到运行档，并将 USB 数据线换接到 C2 Pico 底端的 Type-C 接口](../../../res/img/sdk/sdk%203.0.0/08-run-mode.webp)

在终端中查找串口设备：

```bash
ls /dev/cu.*
```

C2 Pico 的 CP2102 在本次实测中显示为 `/dev/cu.usbserial-0001`；根据 macOS 版本和驱动，也可能显示为 `/dev/cu.SLAB_USBtoUART` 或 `/dev/cu.usbserial-*`，以实际列表为准。

使用 `ecos monitor` 打开串口并等待 Hello 输出：

```bash
cd ~/ecos-workspace/c2-hello
ecos monitor --project . --port /dev/cu.usbserial-0001 --baudrate 115200 --timeout 60 --expect "Hello, World!"
```

串口参数为 **115200 波特率、8 位数据位、1 位停止位、无校验、无流控**。`--port` 可以省略让 `ecos` 自动探测；只有一个串口时可直接运行 `ecos monitor --project . --timeout 60 --expect "Hello, World!"`。

!!! tip "超时行为"

    指定 `--expect` 且省略 `--timeout` 时，`ecos monitor` 会在 10 秒后超时退出；如果同时省略 `--expect` 和 `--timeout`，则会持续监听，直到按 `Ctrl-C` 结束。使用 `--expect` 时请显式保留 `--timeout 60`（或更大），并在命令运行期间按一下 C2 Pico 板上的 **RST**。

![C2 Pico 板卡图，红框和箭头标出板载 RST 复位键和用于串口通信的 Type-C](../../../res/img/sdk/sdk%203.0.0/10-reset-board.webp)

看到类似下面的输出，说明 Hello 固件已经在 C2 Pico 上运行：

```text
[I][hello] Hello, World! @ main.c:11
【ECOS-INFO】 Expected output observed: Hello, World!
```

需要再次观察启动日志时，重新运行 `ecos monitor` 并再按一次 **RST**。也可以直接使用 `screen`：

```bash
screen /dev/cu.usbserial-0001 115200    # 退出：Ctrl-A 然后 K
```

!!! note "C2 Pico 不使用 `ecos flash`"

    SDK 3.0.0 中 C2 Pico 未声明 mass-storage flash provider，`ecos doctor --project .` 会显示 `flash: not_applicable`。请按本文手动把 `retrosoc_fw.bin` 复制到 `YSYX-HFPLnk`，不要使用 `ecos flash`。

## 常见问题

| 现象 | 处理方式 |
| --- | --- |
| `ecos: command not found` | 执行 `source ~/.zshrc` 或打开新终端；确认 `~/.local/bin` 在 `PATH` 中 |
| 安装报 `No matching distribution found for PyYAML==6.0.3` | 默认 `python3` 是 Python 3.15；改用受支持的 Python（如 `python3.14 tools/install.py`） |
| 安装成功但运行 `ecos` 报 `ModuleNotFoundError: No module named 'rpds.rpds'` | `ecos` 启动器通过 `#!/usr/bin/env python3` 调用解释器，与安装时使用的 Python 不一致；让执行 `ecos` 时的 `python3` 指向安装所用版本（例如把 `~/.local/bin/ecos` 第一行的 `python3` 改为安装时解释器的绝对路径，或调整 `PATH`） |
| 访问 `/Volumes/YSYX-HFPLnk` 报 `Operation not permitted` | 在“系统设置 → 隐私与安全性 → 文件和文件夹”中为“终端”开启“可移除卷”权限，或开启“完全磁盘访问权限” |
| 复制固件后 `STATE.TXT` 仍显示旧提示 | 重新挂载磁盘刷新缓存：`diskutil unmount /Volumes/YSYX-HFPLnk` 后再 `diskutil mount <设备节点>`；或重新插拔 HFP-LINK |
| `ls` 出现 `RETROS~2.BIN` / `._retrosoc_fw.bin` | `._retrosoc_fw.bin` 是 macOS 生成的 AppleDouble 元数据文件，不影响烧录；重新挂载后可删除 |
| `ecos monitor` 很快就退出 | 指定了 `--expect` 但省略 `--timeout` 时默认 10 秒超时；加上 `--timeout 60`，并在监听运行期间按 RST。若同时省略 `--expect` 和 `--timeout`，会持续监听直到按 `Ctrl-C` |
| 找不到串口或没有输出 | 确认 USB 线支持数据传输且接在 C2 Pico 本体 Type-C；确认 HFP-LINK 在运行档、`STATE.TXT` 显示 `write successful !!!`、串口参数为 115200 8N1 |

Windows 和 WSL 流程见[星空 C2 Pico 快速上手](quickstart2.md)；命令和参数细节见 [`ecos` 命令行工具](cli.md)。
