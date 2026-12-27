# desktop-in-docker

在 Docker 容器中运行 Linux 桌面环境，并通过浏览器、VNC 客户端或 RDP 客户端访问。项目提供三类镜像构建方式：

- `x11`：从发行版基础镜像开始安装 TigerVNC、noVNC、supervisor 和指定桌面环境。
- `wayland`：从 Arch Linux 基础镜像开始安装 Weston，并通过 Weston RDP backend 暴露轻量 Wayland 桌面。
- `webtop`：基于 LinuxServer Webtop 镜像扩展，通过 Supervisor 管理输入法。中国镜像源模式会安装 Fcitx，未安装 Fcitx 的镜像不会启动该服务。

默认构建组合是 `x11 + debian:trixie + xfce`。

## 快速开始

准备 Docker、Docker Compose 和 Python 3.10+。在仓库根目录创建或更新 `.env`，设置本地镜像命名空间和自己的 VNC 密码：

```dotenv
DOCKER_USERNAME=local
VNC_PASSWD="change-me"
```

示例中的 `local` 让构建和 Compose 使用相同的镜像命名空间，无需登录 Docker Hub。Compose 默认会在宿主机所有接口发布随机端口。如果只从本机访问，请在 [docker-compose.yml](docker-compose.yml) 中将端口绑定到回环地址，例如将 `"6080"` 改为 `"127.0.0.1::6080"`。

构建并启动默认的 X11 桌面。Linux/macOS 可将命令中的 `python` 换为 `python3`：

```bash
python scripts/build_image.py -b -S
```

用脚本输出的 Web 地址访问 noVNC，或用 VNC 客户端连接输出的直连地址。也可以重新查询映射端口：

```bash
docker compose port desktop 6080
docker compose port desktop 5901
```

在浏览器打开 `http://localhost:<6080 的宿主端口>/vnc.html`，使用 `.env` 中的密码登录。停止桌面时运行 `python scripts/build_image.py -T`。

## 构建与启动脚本

从项目根目录运行 [scripts/build_image.py](scripts/build_image.py)。Python 部分无需安装第三方依赖。旧的 `scripts/build-image.sh` 可作为兼容入口，通过 `PYTHON` 环境变量指定解释器。

生成或更新 `.env`：

```bash
python scripts/build_image.py -c
```

构建默认镜像：

```bash
python scripts/build_image.py -b
```

构建 Webtop 变体：

```bash
python scripts/build_image.py --image-variant webtop -s arch -d xfce -b
```

构建 Arch Wayland + RDP 变体：

```bash
python scripts/build_image.py --image-variant wayland -s arch -b
```

按快速开始配置 `.env` 后，可以为上述构建命令追加 `-S` 启动对应容器：

- Webtop 使用 `docker compose port desktop 3001` 查询 HTTPS 端口，然后访问 `https://localhost:<3001 的宿主端口>/`。上游默认使用自签名证书，`3000` 的 HTTP 端口用于反向代理。参见 [LinuxServer Webtop 的安全说明](https://docs.linuxserver.io/images/docker-webtop/#security)。
- Wayland 使用 `docker compose port desktop 3389` 查询默认 RDP 端口，然后用 RDP 客户端连接 `localhost:<3389 的宿主端口>`。自定义端口时，查询命令使用实际的容器端口。

发布到 Docker Hub 前，先运行 `docker login`，并在 `.env` 中把 `DOCKER_USERNAME` 设置为有推送权限的命名空间。发布使用 buildx 构建 `linux/amd64` 和 `linux/arm64`：

```bash
python scripts/build_image.py -P --latest
```

连接正在运行的 VNC 服务。如果本机安装了 `remmina` 会优先使用，否则尝试 `vncviewer`：

```bash
./scripts/vnc.sh
```

## 常用参数

`scripts/build_image.py` 支持的主要参数：

| 参数 | 说明 |
| --- | --- |
| `-s, --system` | 发行版或 Webtop 上游 tag 的系统部分：`debian`、`ubuntu`、`fedora`、`arch`、`alpine`；Wayland 仅支持 `arch` |
| `-v, --version` | 发行版版本，默认：Debian `trixie`、Ubuntu `noble`、Fedora `41`、Arch `latest`；Alpine 按桌面选择，见下文 |
| `-d, --desktop` | 桌面环境：`xfce`、`lxqt`、`kde`、`mate`、`cinnamon`、`lxde`、`gnome`、`enlightenment`；Wayland 仅支持 `weston` |
| `-i, --image-variant` | 镜像类型：`x11`、`wayland`、`webtop` |
| `-p, --password` | 写入 `.env` 时使用的 VNC 密码 |
| `-b, --build` | 本地构建当前架构镜像 |
| `-S, --start` | 使用 Docker Compose 启动服务 |
| `-T, --stop` | 停止 Docker Compose 服务 |
| `-P, --publish` | 使用 buildx 构建并推送多架构镜像 |
| `-m, --multi-arch` | 兼容参数，发布始终构建 `linux/amd64,linux/arm64` |
| `--cn-mirror` | 强制启用国内镜像源和 `-cn` 标签 |
| `--no-cn-mirror` | 强制禁用国内镜像源 |
| `--latest` | 额外生成 `latest` 标签 |
| `--no-snapshot` | 不生成 `snapshot` 标签 |

## 支持矩阵

x11 桌面环境：

- `xfce`
- `lxqt`
- `kde`
- `mate`
- `cinnamon`
- `lxde`
- `gnome`
- `enlightenment`

x11 发行版：

- `debian`
- `ubuntu`
- `fedora`
- `alpine`

Wayland 发行版和桌面：

- `arch + weston`

`weston` 是轻量 Wayland compositor，负责显示合成和 RDP 输出；它不是 XFCE、MATE、KDE、GNOME 这类完整桌面环境。首版 Wayland 镜像提供 Weston 桌面、RDP 入口和常用 GUI 应用，不实现完整 Plasma/GNOME 会话。

本项目构建入口支持以下 Webtop 组合。基础镜像使用 `<system>-<desktop>` 格式的 [上游标签](https://docs.linuxserver.io/images/docker-webtop/#version-tags)：

| 系统 | 桌面 |
| --- | --- |
| Debian | xfce、kde、mate |
| Ubuntu | xfce、lxqt、kde、mate |
| Fedora | xfce、kde、mate |
| Arch | xfce、kde、mate |
| Alpine | kde |

其他 Webtop 组合（包括 Alpine/XFCE）会在调用 Docker 前被构建入口拒绝，并列出该系统支持的桌面。国内镜像源开关不改变支持范围。

当前限制：

- Alpine + MATE 因 Xvnc 崩溃导致会话不稳定而禁用。禁用覆盖 X11 和 Webtop 的构建、发布和启动入口；显式版本、环境变量和国内镜像源开关均不能绕过。纯停止命令 `-T` 仍可使用。
- x11 默认 Fedora 41 的构建使用 Fedora 官方归档仓库；Webtop 的发行版版本由上游镜像标签决定。
- `--image-variant x11 -s arch` 不支持。Arch 请使用 `--image-variant wayland -d weston` 或 `--image-variant webtop`。
- `--image-variant wayland` 仅支持 `-s arch -d weston`。
- `--image-variant x11 -s ubuntu` 只支持 `noble` / `24.04` 或更早版本。

Alpine x11 未通过 `-v` 或 `SYSTEM_VERSION` 指定版本时，按桌面选择完整的发行版分支：

| 桌面 | Alpine 默认版本 | 原因 |
| --- | --- | --- |
| KDE | `3.21` | 该分支提供 `plasma-workspace-x11`；较新 Alpine 包移除了 X11 启动器 |
| GNOME | `3.22` | 使用仍支持 X11 的 GNOME/Mutter 48 |
| Cinnamon、Enlightenment | `edge` | 所需 Cinnamon、EFL、Terminology 位于 `edge/testing`，保持基础镜像与依赖分支一致 |
| XFCE、LXQt、LXDE | `latest` | 使用当前稳定分支的组件 |

LXDE 使用 Alpine 的 LXSession、PCManFM、Openbox，并构建缺失的上游 LXPanel 和 lxde-common。Enlightenment 使用真正的现代 Enlightenment 0.27.1 源码及 Alpine EFL，不以 E16 或其他桌面替代。源码版本及校验值固定在构建脚本中。显式版本配置仍优先，不会静默切换到另一个发行版。

Alpine X11 与 Alpine Webtop KDE 会将桌面会话中过高的文件描述符硬上限限制为 65536，以避免在部分 Docker 主机上启动时黑屏。

部分桌面环境没有对应系统的专用 Dockerfile 时，脚本会回退到该桌面的 Debian Dockerfile。Webtop 模式下如果没有系统专用模板，也会回退到 Debian 模板，并通过 `WEBTOP_BASE_IMAGE` 指定上游镜像 tag。

## 配置

构建脚本按命令行参数、`.env`、进程环境变量、默认值的顺序读取配置。`.env` 使用 `KEY=value` 格式，支持注释和引号；Python 入口按字面值读取，不执行 Shell 命令或变量展开。`-c` 会交互更新密码、Docker Hub 用户名和时间戳，并保留其他配置。Wayland 未指定 `-d` 时使用 `weston`。

镜像名称、宿主机端口映射和挂载路径由 Compose 插值决定。容器环境由 [docker-compose.yml](docker-compose.yml) 的 `env_file: .env` 和 `environment:` 提供，后者会覆盖同名的 `.env` 设置。使用 Compose 启动 X11 时请将 `VNC_PASSWD` 写入 `.env`。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DOCKER_USERNAME` | 直接运行 Compose 时为 `storytellerf` | 镜像命名空间，本地构建并启动时应显式设置 |
| `IMAGE_TAG` | 直接运行 Compose 时为 `snapshot` | 镜像标签，脚本启动时按构建组合生成 |
| `VNC_PASSWD` | 构建入口默认 `password` | x11 VNC 密码 |
| `VNC_GEOMETRY` | `1280x800`，Compose 示例为 `1920x1080` | x11 VNC 分辨率，使用示例时在 `environment:` 中调整 |
| `VNC_DEPTH` | `24` | x11 VNC 色深 |
| `RDP_PORT` | `3389` | wayland Weston RDP 容器内监听端口 |
| `CONTAINER_RDP_PORT` | `3389` | compose 暴露和脚本查询的 wayland RDP 容器端口；通常与 `RDP_PORT` 保持一致 |
| `CONTAINER_HOME` | 直接运行 Compose 时为 `/home/user` | 日志和持久化目录挂载位置，脚本启动时根据镜像设置 |
| `ENABLE_CN_MIRROR` | 按时区自动判断 | 可用 `true` / `false` 控制脚本的国内镜像源模式 |

X11 和 Wayland 启动时不会递归更改主目录及挂载文件的属主。构建脚本的 `-S` 会在启动前创建 `./logs`。直接运行 Compose 时请先执行 `mkdir -p logs`。请确保容器用户（默认 UID 1000）对日志目录及已有日志文件有写权限。Compose 不会自动创建缺失的宿主机挂载目录。

请重新构建镜像。新命名卷使用 Docker 默认的目录初始化行为。启动时检查日志、运行目录、历史记录和 Firefox 目录的写入权限，不自动迁移已有数据。目录不可写时，请根据报错中的路径、UID 和 GID 检查挂载权限。Webtop 在启动自定义 Supervisor 服务前以实际运行用户检查对应目录。

直接运行 `docker compose up -d` 时，请在 `.env` 中将 `DOCKER_USERNAME` 和 `IMAGE_TAG` 指向已有镜像，并将 `CONTAINER_HOME` 设置为镜像内的实际路径，例如 Debian X11 的 `/home/debian` 或 Webtop 的 `/config`。Wayland 使用自定义 RDP 端口时，将 `RDP_PORT` 和 `CONTAINER_RDP_PORT` 设为同一个值。日志默认挂载到 `./logs`，Firefox 缓存、配置和 shell 历史保存在 Docker 卷中。

## 镜像标签

脚本会根据系统、版本、桌面和时间生成标签。常见格式：

- `<system>-<version>-<desktop>-<timestamp>`
- `<system>-<version>-<desktop>-snapshot`
- `<system>-<version>-<desktop>-latest`
- 启用国内镜像源时会在前缀中加入 `-cn`

默认组合 `debian:trixie + xfce` 会额外生成简写标签：

- `desktop-in-docker:<timestamp>`
- `desktop-in-docker:snapshot`
- `desktop-in-docker:latest`（指定 `--latest` 时）

Webtop 标签会以 `webtop-` 开头，例如：

- `webtop-arch-xfce-snapshot`
- `webtop-kde-snapshot`
- `webtop-snapshot`

Wayland 标签会以 `wayland-` 开头，例如：

- `wayland-arch-latest-weston-snapshot`
- `wayland-arch-latest-weston-latest`

## 开发

源码位置、离线测试和桌面会话验证见 [DEVELOPMENT.md](DEVELOPMENT.md)。

## 安全提示

- 请设置 `VNC_PASSWD`，不要把 VNC 端口直接暴露到不可信网络。部分发行版的 TigerVNC 会拒绝对外监听的无认证服务，空密码可能导致桌面启动失败。
- Wayland RDP 首版使用自签名 TLS 证书，不提供额外登录认证层；请只绑定本机或可信网络，不要把 RDP 端口直接暴露到公网。
- x11 基础镜像会创建带免密 sudo 的非 root 用户，方便开发和调试，但不适合运行不可信工作负载。
- 远程桌面关闭了可能导致会话无法解锁的屏保和锁屏入口。X11 的连接认证仍由 `VNC_PASSWD` 控制。
- Webtop 默认无连接认证，继承 LinuxServer Webtop 的 `abc` 用户和 `/config` 持久化目录。
