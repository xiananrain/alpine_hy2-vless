# alpine_hy2-vless

Alpine Linux 上 Hysteria2 + VLESS+Reality 两个节点的一键安装脚本（OpenRC）。

- Hysteria2：默认端口 `50001`（UDP）
- VLESS+Reality：默认端口 `50002`（TCP）

两个端口协议不同，不冲突，可以装在同一台机器上。

## 一键安装

```bash
apk update && apk add curl
```

### Hysteria2

```bash
curl -fsSL https://raw.githubusercontent.com/xiananrain/alpine_hy2-vless/main/hy2.sh -o hy2.sh && chmod +x hy2.sh && sh hy2.sh
```

运行后打开管理面板，选 1 安装；直接安装可用 `sh hy2.sh install`。

### VLESS+Reality

```bash
wget -O vless-reality.sh "https://raw.githubusercontent.com/xiananrain/alpine_hy2-vless/main/vless-reality.sh" && sh vless-reality.sh
```

运行后打开管理面板，选 1 安装；直接安装可用 `sh vless-reality.sh install`。

## Hysteria2

### 功能特点

- 自动安装必要的软件包。
- 支持两种 TLS 验证方式：
  - 自定义证书（适用于已有证书或 NAT VPS 生成自签名证书）。
  - ACME HTTP 验证（需要域名指向本机 IP）。
- 生成随机密码（可选，使用 UUID v4 格式）。
- 获取服务器 IP 地址（支持 IPv4 和 IPv6，优先使用 IPv6）。
- 生成 Hysteria 2 配置文件。
- 下载并配置 Hysteria 2 二进制文件。
- 设置 Hysteria 2 服务随系统启动（使用 OpenRC）。
- 生成 Hysteria 2 订阅链接。
- 提供一键卸载命令。

### 使用说明

运行脚本后，您将被提示选择 TLS 验证方式并输入相关信息：

1. **TLS 验证方式**：
   - **1. 自定义证书**：适用于已有证书或 NAT VPS 生成自签名证书。
   - **2. ACME HTTP 验证**：需要域名指向本机 IP，且本机 80 端口可被 Hysteria 使用。

2. 根据选择的 TLS 验证方式，输入相应的信息：
   - **自定义证书**：
     - 证书 (.crt) 文件绝对路径（留空则生成自签名证书）。
     - 私钥 (.key) 文件绝对路径。
     - 用于自签名证书的伪装域名（如果选择生成自签名证书，默认 `www.iosapps.itunes.apple.com`）。
   - **ACME HTTP 验证**：
     - 您的域名（例如：`example.com`）。
     - 用于 ACME 证书申请的邮箱（默认生成随机邮箱，如 `xxxxxxxx@gmail.com`）。

3. **端口**：Hysteria 2 监听的端口，默认为 `50001`。
4. **密码**：用于身份验证的密码。如果不输入，将自动生成一个随机 UUID。
5. **伪装访问的目标 URL**：用于伪装流量的目标 URL，默认为 `https://www.iosapps.itunes.apple.com`。

安装完成后，脚本将输出安装摘要、订阅链接以及管理命令。

### 订阅链接

脚本会生成一个 Hysteria 2 订阅链接，格式如下：

```
hysteria2://<password>@<server_address>:<port>/?sni=<sni>&alpn=h3&insecure=<insecure>&pinSHA256=<cert_pin>#Hysteria-<sni>
```

- `<server_address>`：服务器地址（IP 或域名）。
- `<port>`：Hysteria 2 监听的端口。
- `<password>`：身份验证密码。
- `<sni>`：TLS 握手时的 SNI（伪装域名）。
- `<insecure>`：是否允许不安全的 TLS 连接（`0` 或 `1`）。
- `<cert_pin>`：证书 SHA256 指纹（64 位小写 hex），自定义证书模式下脚本自动计算并写入链接。

**allowInsecure 迁移说明**：新版 Xray-core 已移除 `allowInsecure`（跳过证书验证）选项。自定义证书（含自签名）模式下，脚本会在链接中携带 `pinSHA256` 证书指纹：官方 hysteria2 客户端在 `insecure=1 + pinSHA256` 时仍会校验指纹；Xray 系客户端（v2rayNG 等）检测到指纹后自动改用 `pinnedPeerCertSha256`，不再依赖已被移除的 `allowInsecure`。更换证书后指纹会变化，需重新运行脚本生成新链接。ACME 模式使用受信任证书，无需指纹。

### 管理面板

运行 `sh hy2.sh` 打开管理面板：

```
1. 安装/重装 Hysteria2
2. 卸载 Hysteria2
3. 启动服务
4. 停止服务
5. 重启服务
6. 查看服务状态
7. 查看配置文件
8. 查看实时日志
9. 查看实时错误日志
0. 退出
```

### 快捷命令 hy2

把脚本装成系统命令后，不用每次进菜单，直接用 `hy2` 管理服务：

```bash
cp hy2.sh /usr/local/bin/hy2
chmod +x /usr/local/bin/hy2
```

```bash
hy2              # 打开菜单
hy2 install      # 安装/重装
hy2 uninstall    # 卸载
hy2 start        # 启动服务
hy2 stop         # 停止服务
hy2 restart      # 重启服务
hy2 status       # 查看服务状态
hy2 config       # 查看配置文件（/etc/hysteria/config.yaml）
hy2 logs         # 查看实时日志（Ctrl+C 退出）
hy2 logs-error   # 查看实时错误日志（Ctrl+C 退出）
```

### 管理命令

```bash
service hysteria start    # 启动服务
service hysteria stop     # 停止服务
service hysteria restart  # 重启服务
service hysteria status   # 查看状态
cat /etc/hysteria/config.yaml              # 查看配置文件
tail -f /var/log/hysteria.log              # 查看实时日志
tail -f /var/log/hysteria.error.log        # 查看实时错误日志
```

### 卸载方法

```bash
service hysteria stop ; rc-update del hysteria ; rm /etc/init.d/hysteria ; rm /usr/local/bin/hysteria ; rm -rf /etc/hysteria ; rm hy2.sh
```

⚠️难民机安装完成后不要 speedtest 测速，测速必挂。可以用下面指令重启。

```bash
service hysteria restart
```

## VLESS+Reality

### 功能特点

- 自动下载 Xray 核心（GitHub releases，30 秒超时）。
- 自动生成 UUID / x25519 密钥对 / shortId。
- 生成 `/usr/local/etc/xray/config.json`。
- 注册 OpenRC 服务并启动，输出 vless 分享链接。

### 使用说明

运行脚本后按提示输入：

1. **端口**：Reality 监听端口，默认为 `50002`。
2. **SNI**：Reality 伪装目标域名，默认为 `iosapps.itunes.apple.com`。
3. **UUID**：回车则随机生成。

安装完成后输出服务器地址、端口、UUID、SNI、PublicKey、ShortId 和分享链接，链接同时保存到 `/root/vless_reality_link.txt`。

### 管理面板

运行 `sh vless-reality.sh` 打开管理面板：

```
1. 安装/重装 VLESS+Reality
2. 卸载 VLESS+Reality
3. 启动服务
4. 停止服务
5. 重启服务
6. 查看服务状态
7. 查看服务端配置文件
8. 查看实时日志
9. 查看实时错误日志
0. 退出
```

### 快捷命令 vlr

把脚本装成系统命令后，不用每次进菜单，直接用 `vlr` 管理服务：

```bash
cp vless-reality.sh /usr/local/bin/vlr
chmod +x /usr/local/bin/vlr
```

```bash
vlr              # 打开菜单
vlr install      # 安装/重装
vlr uninstall    # 卸载
vlr start        # 启动服务
vlr stop         # 停止服务
vlr restart      # 重启服务
vlr status       # 查看服务状态
vlr config       # 查看服务端配置文件（/usr/local/etc/xray/config.json）
vlr logs         # 查看实时日志（Ctrl+C 退出）
vlr logs-error   # 查看实时错误日志（Ctrl+C 退出）
```

### 管理命令

```bash
service xray start    # 启动服务
service xray stop     # 停止服务
service xray restart  # 重启服务
service xray status   # 查看状态
cat /usr/local/etc/xray/config.json  # 查看配置文件
```

### 卸载方法

```bash
service xray stop ; rc-update del xray ; rm /etc/init.d/xray ; rm /usr/local/bin/xray ; rm -rf /usr/local/etc/xray
```

## 贡献指南

如果您有任何改进建议或发现了 bug，欢迎提交 Issue 或 Pull Request。

## 许可证

本脚本采用 [MIT 许可证](LICENSE) 开源。

---

**注意**：请确保您的服务器环境支持 Alpine Linux 及 OpenRC init 系统。本脚本未在其他 Linux 发行版上测试。
