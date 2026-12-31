# Bark（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-bark`，发布者：`LFY`）由第三方开发者基于开源项目 **Bark（MIT）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source Bark project, MIT License）。
>
> - 上游主仓库：<https://github.com/Finb/Bark>（MIT License）
> - 上游服务端仓库：<https://github.com/Finb/bark-server>（MIT License）
> - 上游官方部署文档：<https://bark.day.app/#/deploy>
> - 官方容器镜像：`finab/bark-server:v2.4.1`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方镜像 `finab/bark-server:v2.4.1`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中 `version` 按 TOS 7 §4.2.1 纯数字版本号规范填写为 `2.4.1`（镜像标签中的 `v` 前缀遵循上游 Docker Hub 发布命名 `v2.4.1`）。

## 简介

Bark 是一款轻量级、注重隐私的开源 iOS 自定义推送通知服务端，基于 Go（Fiber）与内置 BoltDB 存储，让您仅需一个简单 HTTP GET / POST 请求即可通过 Apple APNs 将 NAS 监控告警、脚本日志或 CI/CD 通知即时推送至 iOS 设备：

- 极简 HTTP API（支持自定义标题、分组、铃声、图标、跳转链接与端到端加密推送）
- 内置嵌入式 BoltDB 单文件存储，零外部数据库依赖，内存占用极低
- 支持配合 Bark iOS 客户端自建私有推送服务器，设备密钥映射完全保存在本地 TerraMaster NAS 中
- 支持 100% 离线启动，无任何硬编码密钥或外部初始化依赖

## 非 root 与离线启动架构设计

本包严格遵循 TerraMaster TOS 7 非 root 安全规范与离线就绪要求，采用 **`finab/bark-server:v2.4.1` + `user: "1000:1000"` + `entrypoint: ["/usr/local/bin/bark-server"]`**：

1. **直接入口绕过 root 写 `/etc` 限制**：
   - 上游镜像默认 `/entrypoint.sh` 在 `set -e` 下执行 `ln -sf /usr/share/zoneinfo/${TZ} /etc/localtime` 与 `echo ${TZ} > /etc/timezone`，以非 root `1000:1000` 运行时会因 `/etc` 权限拒绝直接退出。
   - 本包在 `docker-compose.yml` 中显式设置 `entrypoint: ["/usr/local/bin/bark-server"]`（配合 `TZ=${TZ:-Asia/Shanghai}`）：彻底绕过 `/entrypoint.sh`，Go 运行时原生通过镜像内已安装的 `tzdata` 解析 `$TZ`，同时 `/usr/local/bin/bark-server` 直接作为 PID 1 响应 `SIGTERM` 优雅关闭 Fiber 服务与数据库。
   - 整个服务端唯一磁盘写路径为 `/data/bark.db`（权限 `0600`），由 TOS 7 安装阶段按 §9.6.1 自动 `chown` 为 `1000`，并监听非特权容器端口 `8080`（宿主机映射 `18088:8080`）。
2. **100% 离线启动保障**：
   - 上游 `apns.init()` 仅在内存中解析内嵌 APNs 证书并初始化 `http2.Transport` 结构体，启动过程**不发起任何外部 DNS / TCP / TLS 网络请求**；仅在实际调用推送 API 向 iOS 投递通知时才建立至 Apple APNs（`api.push.apple.com`）的出站连接。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **Bark（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-bark-x86_64.tar.gz` / `lfy-bark-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `finab/bark-server:v2.4.1`、创建 `./data` 目录并将属主设置为 `1000:1000`，随后启动容器并自动初始化 `/data/bark.db`。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-bark/data`（含 `bark.db` 设备映射）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-bark-x86_64.tar.gz` 与 `lfy-bark-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## API 端点与使用说明

### 1. 内置 HTTP API 端点

Bark 服务端为轻量级 HTTP API 服务（无独立管理 Web 界面；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到入口）：

- `GET /`：返回 `200 OK` 纯文本 `ok`
- `GET /healthz`：返回 `200 OK` 纯文本 `ok`（始终免 Basic Auth 认证，专供健康检查使用）
- `GET /ping`：返回 `200 OK` JSON `{"code":200,"message":"pong","timestamp":...}`（免 Basic Auth 认证）
- `GET /info`：返回 `200 OK` JSON 服务版本、构建信息、架构与已注册设备数
- `GET /<device_key>/<title>/<body>`（或 `POST /push`）：向已注册的 iOS 设备推送自定义通知

### 2. 在 Bark iOS 客户端绑定并测试推送

1. 在 iPhone / iPad 安装 **Bark** 客户端（App Store），点击右上角 **+** 添加自建服务器地址：
   - 局域网测试：`http://<您的NAS局域网IP>:18088`
   - 公网使用：请填写配置好的 HTTPS 反代域名，如 `https://bark.yourdomain.com`
2. 注册完成后在客户端中复制您的专属 `<device_key>`，即可通过任意 HTTP 工具发送推送：
   ```bash
   curl "http://<您的NAS局域网IP>:18088/<device_key>/NAS通知/Bark自托管推送测试成功"
   ```

### 3. 公网安全与 Apple APNs 出站说明

- **HTTPS 反向代理（公网必需）**：若需公网推送，请通过 TOS 反向代理或 Nginx / Caddy / Traefik 配置 **HTTPS 反向代理**指向 `http://<您的NAS局域网IP>:18088`，防止设备密钥与推送正文在公网明文传输。
- **可选 HTTP Basic Auth（零硬编码凭据）**：本打包配置未硬编码任何账号密码；如需保护推送接口，可在 TOS 容器环境变量中手动设置 `BARK_SERVER_BASIC_AUTH_USER` 与 `BARK_SERVER_BASIC_AUTH_PASSWORD`（`/healthz` 与 `/ping` 自动豁免认证，不影响健康检查）。
- **Apple APNs 网络要求**：容器启动 100% 离线就绪，但实际向 iOS 设备投递推送通知时，NAS 需具备访问 Apple APNs（`api.push.apple.com`）的公网出站网络能力。
- **数据备份**：定期备份 `/Volume<N>/DockerAppData/lfy-bark/data/bark.db` 即可完整保留所有已注册设备密钥。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18088` | `8080` | TCP (HTTP) | Bark HTTP 推送 API、设备注册与 `/healthz` 健康检查入口（公网访问请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18088` | 提供 Bark HTTP 推送 API 服务（桥接网络端口映射 `18088:8080`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-bark/data` | 挂载至容器内 `/data`（`./data:/data`），持久化保存单文件 BoltDB 数据库 `bark.db` |
| 用户：`lfy-bark`（TOS 平台用户）/ `1000:1000`（容器内非 root UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `1000:1000` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

服务端除 `/data/bark.db` 外无任何其他磁盘写入，不向 `/tmp`、`$HOME`、`/etc`、`/var` 或 `/usr` 写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-bark/`） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `data/bark.db` | 嵌入式 BoltDB（`bbolt`）单文件数据库，保存 `device` 桶中的设备密钥与 APNs Token 映射（模式 `0600`，无附属文件） | BoltDB 二进制 | 首次启动自动创建 | 体积很小（通常 < 1 MB），随注册设备数极缓慢增长 | 持久化：重启与重装均保留 |
| 容器标准输出日志（Docker 日志驱动托管） | Fiber HTTP 访问与服务启动日志（输出至 stdout/stderr，不写磁盘日志文件） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-bark` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖；Alpine 镜像内置 `tzdata`）
  - `BARK_SERVER_ADDRESS=0.0.0.0:8080`：容器内监听地址与端口
  - `BARK_SERVER_DATA_DIR=/data`：BoltDB 数据目录
  - 按需可在 TOS 容器设置中额外添加 `BARK_SERVER_URL_PREFIX`、`BARK_SERVER_PROXY_HEADER`、`BARK_SERVER_BASIC_AUTH_USER` / `BARK_SERVER_BASIC_AUTH_PASSWORD` 等上游支持变量。
- **健康检查**：每 `30s` 通过镜像内置 Alpine BusyBox `wget` 执行 `wget -q -O /dev/null http://127.0.0.1:8080/healthz`（`timeout: 5s`、`retries: 3`、`start_period: 10s`），探测免 Basic Auth 认证的 `/healthz` 端点（镜像未安装 `curl`）。
- **应用元数据**：通过 `x-app-meta.web` 声明端口入口（`port: 18088`，`protocol: http`）。

## 本地构建

在 `lfy-bark/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-bark
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-bark.lang`、`lfy-bark.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-bark-x86_64.tar.gz`
- `dist/lfy-bark-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-bark-tos7/issues>
- 上游部署文档：<https://bark.day.app/#/deploy>
- 上游主仓库：<https://github.com/Finb/Bark>
- 上游服务端仓库：<https://github.com/Finb/bark-server>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 Bark 服务端/客户端功能本身相关的问题请反馈至上游仓库。

## 更新日志

### 2.4.1
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `finab/bark-server:v2.4.1`
- 配置非 root 运行用户（`1000:1000`）与直接入口 `entrypoint: ["/usr/local/bin/bark-server"]`（绕过 root 写 `/etc/localtime`）、100% 离线启动、端口映射 `18088:8080`、持久化目录 `./data:/data`、`/healthz` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-bark.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Bark / bark-server**（<https://github.com/Finb/Bark>、<https://github.com/Finb/bark-server>，`Copyright (c) 2018 Feng`）采用 **MIT License** 开源，完整未删节的上游 MIT 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `finab/bark-server:v2.4.1` 镜像，未修改或重新编译任何上游 Bark 源码或二进制文件。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-bark-tos7/blob/main/PRIVACY.md

Third-party API disclosure: to deliver pushes, the server calls Apple Push
Notification service (`api.push.apple.com`, HTTPS/443), sending the
iOS/watchOS device token and the notification payload you submitted
(or end-to-end-encrypted ciphertext) to Apple Inc.'s global
infrastructure. No other third-party APIs, analytics, or telemetry are
used.

## Remediation notes (review checklist TOS-APP-CL-20261231-01)

- C3/C4/C5/C7: privacy policy published at the public URL above, covering
  retention period, user rights (access/correction/deletion), security
  measures, third-party sharing, and the deletion channel
  (delete `DockerAppData/lfy-bark/data`; contact 2160763843a@gmail.com).
- C8: APNs third-party API usage disclosed above and in PRIVACY.md.
- F10: the upstream server hardcodes an access log containing request
  URLs and bodies (device keys, device tokens, notification text) with no
  off switch. This package sets the container log driver to `none` in
  docker-compose.yml, so no request logs are written to disk.
- S10/T1 (CVE): scanned 2026-12-31 with Trivy 0.69.3 against the
  official image `finab/bark-server:v2.4.1` (latest upstream release,
  2026-12-17; no patched upstream release exists yet). HIGH findings and
  reachability in this package's configuration:
  - CVE-2026-124747 (busybox wget FTP resume heap overflow): the only
    busybox applet invoked is the healthcheck `wget` over HTTP to
    127.0.0.1, with no FTP and no resume; not reachable.
  - CVE-2026-116591 (klauspost/compress zstd DoS via crafted input): the
    API accepts JSON/form requests and never decompresses zstd input;
    not reachable.
  - CVE-2026-78661 (golang.org/x/net/html DoS via crafted HTML): the
    server does not parse untrusted HTML; not reachable.
  - CVE-2026-78669 (x/net/http2 DoS via excessive SETTINGS frames): the
    server speaks HTTP/1.1 (Fiber/fasthttp); HTTP/2 is used only as a
    client to Apple's APNs, so no attacker can send it SETTINGS frames.
  - CVE-2026-97044 (x/net DNS label length DoS): triggered via crafted
    Unicode hostnames; this package only resolves the fixed APNs host.
  Mitigations in place: non-root user, no privileged mode, no host
  networking, LAN-only listening port. We will upgrade to the next
  upstream release as soon as one is published.
- D16: `./data:/data` relative mount; TOS 7 chowns the data directory to
  the container user (1000:1000) on install, and the server writes only
  inside `/data`.
