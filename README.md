# 手机随时随地 SSH 连家里电脑跑 Claude Code（Cloudflare Tunnel + Termux 国内避坑指南）

> 用 **Cloudflare Tunnel（免费、不需要公网 IP）+ SSH 公钥**，把家里的 Windows 电脑暴露成一个域名，手机用 Termux 随时随地连上去跑 Claude Code / 任意命令。
>
> 本文重点记录**国内网络环境下的几个大坑**：cloudflared 连不上边缘、被机场 DPI 掐断、Termux 的 DNS 和证书问题——这些是官方文档不会告诉你的。

---

## 效果

```
手机(任意网络) → cloudflared → Cloudflare 边缘 → 隧道 → 家里电脑 sshd → 公钥登录 → 跑 claude
```

- ✅ 不需要公网 IP、不用在路由器上做端口映射
- ✅ 公钥认证，安全
- ✅ 手机出门用 4G/5G 也能连
- ✅ 全程免费（Cloudflare Tunnel + 一个托管在 Cloudflare 的域名）

## 你需要准备

- 一台 Windows 电脑（Win10/11，本文以此为例；Linux/Mac 思路相同）
- 一个 Cloudflare 账户 + 一个**托管在 Cloudflare 的域名**（用来做 SSH 入口，如 `ssh.example.com`）
- 一台 Android 手机（iOS 思路不同，需用 Cloudflare Zero Trust 网页终端）
- ⚠️ **国内用户重点**：电脑端需要一个**能稳定连到 Cloudflare 边缘的网络出口**（见 [第三章](#三国内网络的关键坑-)）

---

## 一、电脑端：开启 SSH 服务

### 1. 安装 OpenSSH Server（管理员 PowerShell）

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service sshd -StartupType Automatic
Start-Service sshd
```

确认 22 端口在监听、防火墙放行：

```powershell
Get-NetTCPConnection -LocalPort 22 -State Listen
Get-NetFirewallRule -DisplayName '*OpenSSH*' | Select DisplayName,Enabled
```

### 2. 配置公钥登录（⚠️ 管理员账户有坑）

在**手机或电脑**上生成密钥对（这里在电脑生成，私钥之后导给手机）：

```powershell
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\phone_ed25519 -C phone
```

**关键坑**：如果你的 Windows 账户是**管理员**，公钥**不能**放在 `~/.ssh/authorized_keys`，而必须放在
`C:\ProgramData\ssh\administrators_authorized_keys`，且权限要收紧到只有 `Administrators` 和 `SYSTEM`，否则 sshd 会忽略它。

```powershell
$pub = Get-Content "$env:USERPROFILE\.ssh\phone_ed25519.pub" -Raw
$ak  = "$env:ProgramData\ssh\administrators_authorized_keys"
# 写入公钥
Add-Content -Path $ak -Value $pub.Trim() -Encoding ascii
# 修正权限（禁用继承，仅 Administrators + SYSTEM）—— 用 SID 避免中文系统本地化问题
$acl = Get-Acl $ak
$acl.SetAccessRuleProtection($true,$false)
$acl.Access | ForEach-Object { [void]$acl.RemoveAccessRule($_) }
$adm = New-Object System.Security.Principal.SecurityIdentifier('S-1-5-32-544')
$sys = New-Object System.Security.Principal.SecurityIdentifier('S-1-5-18')
[void]$acl.AddAccessRule((New-Object System.Security.AccessControl.FileSystemAccessRule($adm,'FullControl','Allow')))
[void]$acl.AddAccessRule((New-Object System.Security.AccessControl.FileSystemAccessRule($sys,'FullControl','Allow')))
Set-Acl -Path $ak -AclObject $acl
```

本机自测公钥能登录（`BatchMode=yes` 禁止密码回退，能登录就说明公钥生效）：

```powershell
ssh -i $env:USERPROFILE\.ssh\phone_ed25519 -o BatchMode=yes -o StrictHostKeyChecking=no youruser@localhost whoami
```

### 3. 建立 Cloudflare Tunnel

安装 [cloudflared](https://github.com/cloudflare/cloudflared/releases)，然后：

```powershell
cloudflared tunnel login                       # 浏览器授权，选你的域名
cloudflared tunnel create phone-ssh             # 创建隧道，记下 tunnel ID
cloudflared tunnel route dns phone-ssh ssh.example.com   # 绑定 DNS
```

创建配置文件 `config.yml`，把域名指向本机 22 端口：

```yaml
tunnel: <YOUR_TUNNEL_ID>
credentials-file: C:\Users\youruser\.cloudflared\<YOUR_TUNNEL_ID>.json
ingress:
  - hostname: ssh.example.com
    service: ssh://localhost:22
  - service: http_status:404
```

把 cloudflared 装成开机自启的服务：

```powershell
cloudflared service install
```

> 也可以用 Cloudflare API / Dashboard 创建隧道并拿到 token，然后 `cloudflared service install <YOUR_TUNNEL_TOKEN>`。**token 是敏感凭据，切勿公开。**

---

## 三、国内网络的关键坑 ⭐（本文精华）

cloudflared 要连 Cloudflare 边缘（固定 **7844** 端口，QUIC/UDP 或 http2/TCP）。在国内你大概率会遇到：

### 坑 A：直连边缘被墙

不挂任何代理时，cloudflared 连 `*.argotunnel.com:7844` 超时无响应。日志：

```
ERR Failed to fetch features ... lookup cfd-features.argotunnel.com: dnsquery: timeout
```

### 坑 B：挂第三方机场 → TLS 握手被 reset

挂机场代理（Clash 等）后，日志变成：

```
ERR Unable to establish connection with Cloudflare edge error="TLS handshake with edge error: EOF"
```

**这不是端口被封，而是机场在服务器端对 cloudflared 的 TLS 流量做了 DPI 识别并 reset**（很多机场禁止用户跑 tunnel 占带宽）。

#### 如何确诊是机场 DPI（关键诊断技巧）

用 curl 经同一个代理端口，CONNECT 到边缘 7844，做一次**标准 TLS 握手**：

```bash
curl -x http://127.0.0.1:7890 -v https://region1.v2.argotunnel.com:7844
```

如果你看到 `CONNECT ... 200 Connection established` 且 TLS 阶段返回了**服务器证书**（如 `SEC_E_UNTRUSTED_ROOT` / `unable to verify`，这其实代表握手到了收证书阶段，是正常的），**但 cloudflared 经同一条路却 `TLS handshake EOF`** —— 就能确定：
- 端口没封、线路没断（curl 的标准 TLS 能过）
- 是机场针对 **cloudflared 的 TLS 指纹**做了选择性 reset

换机场的不同节点（包括专线节点）通常**都一样**，因为这是机场的统一策略。

### 解决：用「自连的全局 VPN」做出口

机场不行，但**你自己连的全局 VPN**（如 OpenVPN、WireGuard、自建节点）通常不会 DPI cloudflared。这类 VPN 是网卡级全局路由，cloudflared 直接走它就能连上边缘：

```
INF Registered tunnel connection location=lax01 protocol=quic
INF Registered tunnel connection location=lax07 protocol=quic
...
```

> **要点**：电脑端用之前，这个 VPN 必须先连上。cloudflared 服务设为开机自启，VPN 连上后它会自动重连。
>
> 验证隧道在线：Cloudflare Dashboard → Zero Trust → Networks → Tunnels，状态应为 **HEALTHY**。

> 如果 QUIC（UDP）在 VPN 上偶有抖动（`unreachable host` 自动重连），可改用更稳的 http2：设环境变量 `TUNNEL_TRANSPORT_PROTOCOL=http2` 后重启 cloudflared 服务。

---

## 四、手机端：Android Termux

### 1. 安装 Termux + 依赖

⚠️ **务必从 [F-Droid](https://f-droid.org/packages/com.termux/) 或 GitHub 安装**，不要用 Google Play 的旧版（跑不了）。

```bash
pkg update -y && pkg install -y openssh proot ca-certificates wget
# 下载 cloudflared（arm64）
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64 -O $PREFIX/bin/cloudflared
chmod +x $PREFIX/bin/cloudflared
cloudflared --version
```

### 2. 导入私钥 + 配置

把电脑上生成的私钥 `phone_ed25519` 弄到手机（推荐 base64 单行传，避免多行粘贴出错）：

电脑端生成 base64：
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\.ssh\phone_ed25519"))
```

手机端解码写入（单行命令，**不要用多行 heredoc**，手机粘贴极易在结束符前混入空格导致卡住）：
```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo '<上面那串BASE64>' | base64 -d > ~/.ssh/phone_ed25519
chmod 600 ~/.ssh/phone_ed25519
ssh-keygen -yf ~/.ssh/phone_ed25519   # 能打印出公钥即导入成功
```

写 SSH 配置（同样用单行 printf，避免 heredoc 踩坑）：
```bash
printf 'Host pc\n  HostName ssh.example.com\n  User youruser\n  IdentityFile ~/.ssh/phone_ed25519\n  ProxyCommand cloudflared access ssh --hostname %%h\n' > ~/.ssh/config
```

### 3. 坑 C：cloudflared 在 Termux 解析不了 DNS

直接 `ssh pc` 会报：
```
dial tcp: lookup ssh.example.com on [::1]:53: connection refused
```

**原因**：你下载的是 Linux 版 cloudflared，它不读安卓系统 DNS，只认 `/etc/resolv.conf`，而 Termux 没这文件，于是 fallback 到 `[::1]:53` 失败。（Cloudflare 官方 issue #793 就是这个）

**解决**：提供 DNS 配置 + 用 `termux-chroot` 运行（让它能读到 `/etc/resolv.conf`）：

```bash
printf 'nameserver 223.5.5.5\nnameserver 1.1.1.1\n' > $PREFIX/etc/resolv.conf
termux-chroot
# 进入 chroot 后再 ssh pc
```

### 4. 坑 D：证书验证失败

DNS 通了之后可能报：
```
tls: failed to verify certificate: x509: certificate signed by unknown authority
```

**原因**：Termux 里没有 CA 根证书，cloudflared 没法验证 Cloudflare 边缘的证书。

**解决**：
```bash
pkg install -y ca-certificates
export SSL_CERT_FILE=$(find $PREFIX/etc /etc -name cert.pem 2>/dev/null | head -1)
ssh pc
```

### 5. 一键脚本

把上面三件事（chroot + 证书 + 连接）打包成 `pc` 命令：

```bash
cat > $PREFIX/bin/pc <<'XEOF'
#!/data/data/com.termux/files/usr/bin/bash
termux-chroot bash -c 'export SSL_CERT_FILE=$(find $PREFIX/etc /etc -name cert.pem 2>/dev/null | head -1); ssh pc'
XEOF
chmod +x $PREFIX/bin/pc
```

以后打开 Termux 直接敲 `pc` 就连上了。连上后敲 `claude` 即可。

---

## 五、键盘推荐（终端输入直接上屏）

中文输入法在终端里会因为「组词/联想」导致字符卡在候选区、要再点一次才上屏。换一个**专为终端设计、无联想**的键盘：

- **Unexpected Keyboard**（首选，F-Droid）：打字直接上屏、无自动纠错、自带 Ctrl/Alt/Esc/Tab/方向键、滑动字母出符号（`-` `/` `|` `~` 等）。
- **Hacker's Keyboard**：经典完整 PC 布局。

> 这类键盘只打英文/符号；要给 Claude 打中文 prompt 时，用键盘切换键临时切回中文输入法即可。

---

## 六、日常使用

1. **电脑**：确保全局 VPN 已连上（cloudflared 服务会自动挂上隧道）
2. **手机**：打开 Termux → 敲 `pc` → 进入电脑 PowerShell → 敲 `claude`

---

## 故障排查速查

| 现象 | 原因 | 解决 |
|------|------|------|
| `lookup ... [::1]:53 connection refused` | Termux 没 DNS 配置 | `termux-chroot` + 写 `$PREFIX/etc/resolv.conf` |
| `x509: certificate signed by unknown authority` | Termux 缺 CA | `pkg install ca-certificates` + `SSL_CERT_FILE` |
| `TLS handshake with edge error: EOF` | 机场 DPI 掐 cloudflared | 改用自连全局 VPN 出口 |
| 直连边缘超时 | 国内墙 | 同上，走 VPN |
| sshd 不认公钥（管理员账户） | 公钥位置/权限不对 | 放 `administrators_authorized_keys` + 收紧权限 |
| 多行 heredoc 粘贴后卡在 `>` | 结束符前有空格 | Ctrl+C 退出，改用单行 base64 / printf |
| 隧道 Dashboard 显示 DOWN | VPN 没连 / 服务没起 | 先连 VPN，`Restart-Service cloudflared` |

---

## 安全提醒

- **私钥、tunnel token 绝不能公开**（提交代码前检查）。
- 建议给私钥设 passphrase，或配合 Cloudflare Zero Trust Access 做二次鉴权。
- 公钥认证已比密码安全；如走公网，建议在 sshd 上禁用密码登录（`PasswordAuthentication no`）。

---

## License

MIT
