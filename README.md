# CertCafe 🏷️ - Your SSL Certificate Café

![CertCafe Logo](https://img.shields.io/badge/CertCafe-v1.1.0-brown?style=for-the-badge&logo=coffeescript&logoColor=white)

**简体中文** | [English](README_EN.md)

> ☕ 一杯香浓的SSL证书解决方案 | Your daily brew of SSL certificates

## 目录

- [简介](#简介)
- [功能特色](#功能特色)
- [快速开始](#快速开始)
- [使用指南](#使用指南)
- [域名验证方式](#域名验证方式)
- [DNS提供商配置指南](#dns提供商配置指南)
- [证书文件结构](#证书文件结构)
- [常见问题解答](#常见问题解答)
- [高级用法](#高级用法)
- [证书管理](#证书管理)
- [故障排除](#故障排除)
- [自动续期](#自动续期)
- [安全建议](#安全建议)
- [许可证](#许可证)
- [贡献](#贡献)
- [致谢](#致谢)

## 简介

CertCafe 是一个优雅而强大的SSL证书管理工具，基于 acme.sh 构建，提供简单直观的菜单驱动界面，让SSL证书的申请、安装和续期变得像喝咖啡一样轻松惬意。

### 设计理念

- **简单易用**：无需记忆复杂命令，菜单驱动操作
- **多验证方式**：支持 DNS 验证与 HTTP 验证（Standalone / Webroot）
- **多平台支持**：支持主流云服务商的 DNS API
- **自动化**：一键安装、自动续期、状态监控
- **可视化**：清晰的彩色终端输出和状态报告

## 功能特色

### 招牌特饮 (核心功能)
- ✅ **一键安装部署** - 自动安装 acme.sh 并配置证书
- ✅ **双验证方式** - 支持 DNS 验证与 HTTP 验证（Standalone / Webroot）
- ✅ **多DNS提供商支持** - 支持国内外主流云服务商
- ✅ **证书类型选择** - 支持 RSA 和 ECC 证书
- ✅ **证书自动更新** - 支持单个或批量更新
- ✅ **证书信息查看** - 查看证书详情和列表
- ✅ **查看当前配置** - 查看当前环境变量与 DNS 凭据状态（脱敏）
- ✅ **智能续期管理**
- ✅ **Nginx 平滑重载**，安装和续期后先检查配置，再重载服务
- ✅ **本机 HTTPS 检查**，对比 acme.sh 与本机 443 端口的证书指纹

### 国际风味 (支持的DNS提供商)
- ☁️ Cloudflare
- 📡 DNSPod
- 🐜 阿里云 (Alibaba Cloud)
- 🐧 腾讯云 (Tencent Cloud)
- 🛡 华为云 (Huawei Cloud)
- 🐶 京东云 (JD Cloud)
- 🔧 其他自定义DNS提供商

### 证书特性
- 🔐 RSA & ECC 证书支持
- 🌐 Let's Encrypt、ZeroSSL、Buypass 多 CA 选择
- 🌍 DNS 验证 + HTTP 验证（Standalone / Webroot）
- ⏰ 自动续期监控
- 📈 证书状态报告

## 快速开始

### 系统要求
- Linux / Unix 系统
- Bash shell
- curl 工具
- **DNS 验证**：有效域名及 DNS 提供商 API 凭据
- **HTTP 验证**：域名已解析到本机，且 80 端口可从外网访问或可提供网站根目录

### 安装使用

1. **下载脚本**
```bash
# GitHub
curl -fsSL -o certcafe.sh https://raw.githubusercontent.com/Edward7x/certcafe/main/certcafe.sh

# Gitee（国内网络推荐）
# curl -fsSL -o certcafe.sh https://gitee.com/edward7x/certcafe/raw/master/certcafe.sh

# 赋予执行权限
chmod +x certcafe.sh
```

2. **运行CertCafe**
```bash
./certcafe.sh
```

3. **按照菜单指引操作**

```
======================================
        🏷️ CertCafe 主菜单
======================================
1) 一键安装部署
2) 手动更新证书
3) 查看已安装证书列表
4) 查看指定证书信息
5) 显示DNS配置帮助
6) 卸载/停止证书
7) 证书状态报告
8) 自动续期管理
9) 查看当前配置的环境变量
10) 证书到期监控告警
0) 退出
```

## 使用指南

### 1. 一键安装部署

这是最常用的功能，完成以下步骤：

#### 步骤1: 选择域名验证方式

- **1) DNS 验证**：需配置 DNS 提供商 API，支持泛域名（如 `*.example.com`）。
- **2) HTTP 验证**：需域名已解析到本机，可选两种方式：
  - **Standalone**：临时占用 80 端口，签发时请确保无其他程序占用 80 端口。
  - **Webroot**：将验证文件写入网站根目录，需已运行 Web 服务并填写根目录路径（如 `/var/www/html`）。

#### 步骤2: DNS 提供商选择（仅当选择 DNS 验证时）

支持以下 DNS 提供商：

| 选项 | 提供商     | 所需凭据                         |
| ---- | ---------- | -------------------------------- |
| 1    | Cloudflare | API Token（推荐）或 Global API Key + Email |
| 2    | 阿里云     | AccessKey ID + Secret            |
| 3    | 腾讯云     | SecretId + SecretKey             |
| 4    | DNSPod     | ID + Key                         |
| 5    | 华为云     | AccessKey ID + Secret Access Key |
| 6    | 京东云     | AccessKey ID + Secret Access Key |
| 7    | 其他       | 手动配置 dns_xxx 及对应环境变量  |

如果当前 Shell 已经设置好 DNS 环境变量，脚本会优先检测并提示是否直接复用当前配置，避免重复输入凭据。

#### 步骤3: 域名配置

- **主域名**: 如 `example.com`
- **附加域名**: 多个域名用空格分隔（支持通配符域名）
- 示例: `example.com *.example.com www.example.com`
- 主域名和附加域名会一起提交给 acme.sh，签发为同一张包含多个 SAN 的证书。

#### 步骤4: 证书类型选择

- **RSA证书**: 兼容性好，推荐用于传统系统
- **ECC证书**: 更安全、体积小，推荐用于现代浏览器

#### 步骤5: 证书颁发机构

- **Let's Encrypt** (默认): 免费，90天有效期
- **ZeroSSL**: 免费，90天有效期
- **Buypass**: 免费，180天有效期

选择 ZeroSSL 时，脚本会要求填写有效邮箱用于注册/更新 ZeroSSL 账户；安装 acme.sh 时也可以填写 ACME 账户邮箱，留空则跳过。

#### 步骤6: 自动续期

脚本默认开启 acme.sh 的全局 cron 自动续期任务；签发流程中选择关闭会移除该 cron 任务，但保留所有证书及其管理记录。

#### 步骤7: 自动安装

签发后可选择安装目录。CertCafe 按所选的 RSA 或 ECC 类型安装证书，选择 ECC 时自动传入 `--ecc`。

以 root 运行且检测到本机 Nginx 正由 systemd 管理并运行时，按回车即可启用平滑重载。acme.sh 会保存重载命令，每次安装或续期后执行 `nginx -t`，检查通过才执行 `systemctl reload nginx`。

选择「仅安装文件」可能清除已有的重载命令，需要自行安排服务重载。若要保留原有部署配置，请在确认仅安装文件时选择 `N`。

### 2. 手动更新证书

当需要手动更新证书时：

1. 选择主菜单选项 `2`
2. 选择更新方式，支持三种更新方式：
   - **更新所有证书**: 更新所有已安装的证书
   - **更新指定域名**: 只更新特定域名的证书
   - **强制更新**: 忽略有效期，强制重新签发

### 3. 查看证书列表

查看所有已安装的证书：

1. 选择主菜单选项 `3`
2. 查看证书列表和基本信息（域名、证书路径、过期时间、证书数量统计）

### 4. 查看证书信息

查看特定域名的详细证书信息：

1. 选择主菜单选项 `4`
2. 输入要查看的域名
3. 查看证书文件位置、有效期、颁发机构、主题备用名称(SAN)

### 5. DNS配置帮助

获取各DNS服务商的API配置指南：

1. 选择主菜单选项 `5`
2. 查看详细的API配置说明

### 6. 证书卸载管理

管理证书的卸载和停止：

1. 选择主菜单选项 `6`
2. 选择卸载选项：
   - 删除单个证书
   - 删除所有证书
   - 自动续期管理（保留证书）

### 7. 证书状态报告

查看证书健康状态：

1. 选择主菜单选项 `7`
2. 查看所有证书的：
   - 过期时间
   - 剩余天数
   - 自动续期任务配置状态（忽略已注释的 cron 条目）
   - 本机 443 证书的到期时间及指纹比对结果
   - 统计信息

菜单 `3` 列出 acme.sh 本地记录。菜单 `7` 还会使用 `timeout` 和 OpenSSL，以主域名作为 SNI 连接 `127.0.0.1:443`，比较叶证书的 SHA-256 指纹。**「任务已配置」只说明检测到了续期配置。** 请另行确认任务执行结果和网站实际提供的证书。

该检查仅在查看报告时执行。菜单 `10` 的到期告警读取本地证书。使用 CDN、反向代理、容器或 RSA/ECC 双证书时，请分别核对公网入口和对应证书。

### 8. 自动续期管理

同时提供全局总开关和域名级开关：

1. 选择主菜单选项 `8`
2. 可开启或关闭全局 cron 续期任务
3. 可进入「指定域名管理自动续期」，查看 RSA/ECC 证书状态并单独启用或暂停某个主域名

全局 cron 是总开关：关闭后所有证书均不会自动续期；重新开启全局任务时，已单独暂停的域名仍保持暂停。域名级暂停采用 acme.sh 原生的 `.conf.removed` 机制，证书、私钥及安装文件均会保留，之后可从同一菜单恢复。

### 9. 查看当前配置的环境变量

查看当前会话中配置的验证方式与凭据状态（敏感信息脱敏显示）：

1. 选择主菜单选项 `9`
2. 可查看：
   - `DNS_PROVIDER` 当前值
   - 各 DNS 提供商的凭据是否已设置（显示为「***已设置***」或「未设置」）
   - `ACME_INSTALL_DIR` 等路径配置

### 10. 证书到期监控告警

通过主菜单选项 `10` 配置证书到期告警，支持：

- 自定义提前告警天数，默认 30 天
- Telegram Bot 通知
- SMTP/SMTPS 邮箱通知
- 发送测试告警
- 立即执行一次到期检测
- 安装每天 `09:15` 执行的 cron 监控任务

监控配置保存在 `~/.certcafe/monitor.conf`，文件权限为 `600`。证书在同一个到期时间内只发送一次告警；证书续签、到期时间变化后会自动重新告警。

#### Telegram 配置

1. 通过 `@BotFather` 创建 Bot 并取得 Bot Token
2. 向 Bot 发送一条消息
3. 获取目标用户、群组或频道的 Chat ID
4. 在监控菜单中选择“配置/启用 Telegram”，填写 Bot Token 和 Chat ID
5. 使用“发送测试告警”验证配置

#### 邮箱配置

邮箱告警通过 curl 的 SMTP 功能发送，需要填写：

- SMTP URL，例如 `smtps://smtp.example.com:465` 或 `smtp://smtp.example.com:587`
- SMTP 用户名
- SMTP 密码或授权码
- 发件邮箱和收件邮箱

建议使用邮件服务商提供的专用 SMTP 授权码，不要填写网页登录密码。

#### 非交互检测

可手动运行与 cron 相同的监控检查：

```bash
./certcafe.sh --check-alerts
```

## 域名验证方式

CertCafe 支持两种域名所有权验证方式：

| 方式       | 说明与适用场景 |
| ---------- | ----------------- |
| **DNS 验证** | 通过 DNS 提供商的 API 自动添加 TXT 记录完成验证。适合泛域名（`*.example.com`），无需本机开放 80 端口。 |
| **HTTP 验证** | CA 通过访问 `http://域名/.well-known/acme-challenge/` 验证域名。需域名已解析到本机，且可从外网访问。分为两种模式：**Standalone**（脚本临时监听 80 端口）和 **Webroot**（将验证文件写入现有网站根目录，由已有 Web 服务提供访问）。 |

- 选择 **DNS 验证** 后需在下一步选择具体 DNS 提供商并填写 API 凭据。
- 选择 **HTTP 验证** 后需选择 Standalone 或 Webroot；若选 Webroot，需填写网站根目录路径。

## DNS提供商配置指南

### Cloudflare

1. 登录 Cloudflare 控制台
2. 进入 "My Profile" → "API Tokens"
3. 创建 API Token，至少包含 `Zone:Read` 和 `DNS:Edit` 权限，建议只授权需要签发证书的域名
4. 可选填写 Zone ID，填写后脚本会直接操作指定 Zone，减少自动识别失败的概率
5. 如需兼容旧配置，也可以使用 Global API Key + Email，但不推荐用于新配置

### 阿里云

1. 登录阿里云控制台
2. 进入「访问控制 RAM」
3. 创建子账号并授予 `AliyunDNSFullAccess` 权限
4. 创建 AccessKey

### 腾讯云 (Tencent Cloud)

1. 登录 [腾讯云控制台](https://console.cloud.tencent.com/cam/capi)
2. 进入「访问管理」→「API 密钥管理」
3. 创建或使用现有密钥，获取 **SecretId** 和 **SecretKey**

### DNSPod

1. 登录 DNSPod 控制台
2. 进入「用户中心」→「API 密钥」
3. 创建 API 令牌
4. 获取 **ID** 和 **Token**（即 DP_Id 与 DP_Key）

### 华为云

1. 登录华为云控制台
2. 进入「统一身份认证服务 IAM」
3. 创建用户并授予 `DNS FullAccess` 权限
4. 创建访问密钥

### 京东云

1. 登录京东云控制台
2. 进入「访问控制」→「用户管理」
3. 创建子用户或使用现有用户
4. 为用户添加 `JDCloudDNSFullAccess` 权限
5. 在「AccessKey管理」中创建AccessKey
6. 将AccessKey ID和Secret Key输入到脚本中

### 通用配置要求

所有DNS提供商都需要相应的API权限：
- **域名解析管理权限**
- **DNS记录修改权限**
- **API访问权限**

## 证书文件结构

成功安装后，证书文件通常位于：

```
/etc/ssl/your-domain.com/
├── cert.pem          # 证书文件
├── key.pem           # 私钥文件
└── fullchain.pem     # 完整证书链
```

acme.sh 工作目录：
```
~/.acme.sh/
├── your-domain.com/  # 域名证书目录
├── account.conf      # 账户配置
└── acme.sh          # 主程序
```

## 常见问题解答

### Q: 脚本执行权限问题

**A:** 确保脚本有执行权限：

```bash
chmod +x certcafe.sh
```

### Q: DNS 验证失败

**A:** 检查：

- ✅ DNS API 凭据是否正确
- ✅ 域名解析是否生效
- ✅ 网络连接是否正常
- ✅ 云服务商权限配置

### Q: HTTP 验证失败

**A:** 检查：

- ✅ 域名是否已解析到本机，且外网可访问 `http://域名/.well-known/acme-challenge/`
- ✅ **Standalone 模式**：80 端口是否被占用（签发前需暂时关闭 Nginx/Apache 等）
- ✅ **Webroot 模式**：网站根目录是否可写、Web 服务是否已运行并正确提供该路径
- ✅ 网络与防火墙是否允许 80 端口入站

### Q: 证书安装失败

**A:** 检查：

- ✅ 目标目录是否有写入权限
- ✅ 磁盘空间是否充足
- ✅ SELinux/AppArmor 配置

### 续期成功后，网站为什么仍显示旧证书？

先用菜单 `7` 对比证书。如果本地证书已更新，但本机 443 仍返回旧证书，请检查 Nginx 的 `ssl_certificate` 和 `ssl_certificate_key` 是否指向安装目录，并确认服务已重载。

**升级脚本不会自动修改已有证书的重载命令。** 如果原命令只打印提示，可使用下面的命令重新安装已有证书并保存重载命令，无需强制续期。

示例适用于由 root 管理 acme.sh 和 systemd Nginx 的主机。先核对并备份现有配置和文件，替换主域名和实际路径。命令会覆盖目标文件和原重载命令。ECC 证书请在 `--install-cert` 后加 `--ecc`。

```bash
domain=example.com
dir="/etc/ssl/$domain"
~/.acme.sh/acme.sh --install-cert -d "$domain" \
  --cert-file "$dir/cert.pem" \
  --key-file "$dir/key.pem" \
  --fullchain-file "$dir/fullchain.pem" \
  --reloadcmd "$(command -v nginx) -t && $(command -v systemctl) reload nginx"
```

重载后再次查看菜单 `7`，并从外部网络访问实际站点，确认域名、证书链和到期时间。

### Q: 自动续期不工作

**A:** 检查：

- ✅ 检查cron服务是否运行
- ✅ 验证证书目录权限
- ✅ 查看acme.sh日志文件

### Q: curl命令不存在

**A:** 安装工具：

```bash
# Ubuntu/Debian
apt-get install curl

# CentOS/RHEL
yum install curl
```

### Q: 如何卸载

**A:** 手动卸载 acme.sh：

```bash
~/.acme.sh/acme.sh --uninstall
rm -rf ~/.acme.sh
```

## 高级用法

### 通配符证书

在输入域名时使用通配符（**需使用 DNS 验证**，HTTP 验证不支持泛域名）：

```
主域名: example.com
附加域名: *.example.com
```

脚本会将主域名和附加域名一起提交给 acme.sh，签发为同一张包含 `example.com` 和 `*.example.com` 的证书。

### 多域名证书

一次签发包含多个域名的证书：

```
主域名: example.com
附加域名: www.example.com api.example.com shop.example.com
```

### 自定义安装目录

在安装证书时指定自定义目录：

```
默认: /etc/ssl/example.com/
自定义: /usr/local/nginx/ssl/example.com/
```

## 故障排除

### 日志查看

acme.sh 日志位置：
```bash
tail -f ~/.acme.sh/acme.sh.log
```

### 查看详细日志

```bash
# DNS 验证调试
~/.acme.sh/acme.sh --issue --dns dns_cf -d example.com --debug

# HTTP Standalone 调试
~/.acme.sh/acme.sh --issue --standalone -d example.com --debug

# HTTP Webroot 调试
~/.acme.sh/acme.sh --issue -d example.com -w /var/www/html --debug
```

### 测试DNS解析

```bash
# 测试域名解析
dig example.com
nslookup example.com
```

### 检查API权限

确保API密钥具有足够的DNS管理权限。

## 自动续期

acme.sh 决定每张证书的续期时间。可通过菜单 `3` 查看预计续期时间，使用菜单 `10` 配置 Telegram 或 SMTP 邮箱到期告警。

自动续期依赖 acme.sh 安装的一条全局 cron 任务，该任务统一检查全部未暂停的证书。签发流程默认开启，也可以在提示时选择关闭；之后可通过主菜单的「自动续期管理」控制全局任务，或单独启用/暂停指定主域名。若自动配置失败，可手动执行：

```bash
~/.acme.sh/acme.sh --install-cronjob
```

## 安全建议

1. **保护API密钥**: 妥善保管DNS API凭据
2. **最小权限原则**: 为API密钥分配最小必要权限
3. **定期轮换密钥**: 定期更新API密钥
4. **监控证书状态**: 定期检查证书有效期
5. **备份私钥**: 安全备份证书私钥

## 许可证

本项目基于 MIT 许可证开源。

## 贡献

欢迎提交 Issue 和 Pull Request！

## 致谢

感谢以下项目的支持：
- [acme.sh](https://github.com/acmesh-official/acme.sh) - 优秀的ACME客户端
- 所有支持的DNS服务商
- 开源社区贡献者

---

**CertCafe** - 让SSL证书管理像喝咖啡一样简单愉悦！ ☕✨

*最后更新: 2026年8月*
