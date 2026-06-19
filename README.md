# PikPak Alist 挂载完整教程：OpenList 怎么挂载 PikPak？WebDAV 怎么配置？国内免翻墙能用吗？（附套餐对比与注册邀请码）

你有没有碰到过这种情况——辛辛苦苦把 PikPak 里存了一堆视频资源，但每次要看的时候都要打开 APP，翻半天找文件，还得忍受那个网页版的加载速度。

Alist 就是来解决这个问题的。把 PikPak 挂载进 Alist，文件目录一览无余，还能配合各种播放器和 NAS 直接串流。这篇文章就把这套流程从头讲清楚。

---

## PikPak 是什么，为什么值得折腾

先说说为什么要用 PikPak，而不是直接用百度或者阿里云盘。

PikPak 是一个主打离线下载的海外云盘，说白了就是：你把磁力链接、种子文件、Twitter/X 的视频链接扔进去，PikPak 的服务器替你下载，存到你的云盘空间里，不占本地带宽，不暴露 IP。对于经常和大文件、视频资源打交道的用户来说，这个逻辑比本地下载舒服太多了。

几个核心特点值得说一下：

- **离线下载速度**：官方说 80% 的文件可以在几秒内完成云端下载，速度由服务器企业级带宽决定，和你家宽带没关系
- **存储空间**：免费账号 6GB，Premium 套餐直接给到 10TB
- **4K 在线播放**：存进去的视频可以直接在线播，原画质，HDR 也支持
- **全平台覆盖**：Android、iOS、Windows、macOS、TV、网页版、Telegram Bot，都有
- **官方 WebDAV 支持**：Premium 用户可以开启 WebDAV，配合第三方工具挂载到本地或 NAS

有一点要注意：PikPak 主动屏蔽了中国大陆 IP，直接访问官网需要科学上网。但有个好消息是——Premium 会员的 WebDAV 地址（`dav.mypikpak.com`）是可以从国内直连的，这也是搭配 Alist 使用的关键所在。

👉 [注册 PikPak，使用邀请码 74098243，有机会获得免费 Premium 体验](https://mypikpak.com?invitation-code=74098243)

---

## PikPak 套餐对比

PikPak 目前提供免费账号和 Premium 付费订阅，付费分为月付和年付两种：

| 套餐 | 存储空间 | 离线下载速度 | WebDAV | 价格 | 购买链接 |
|------|----------|------------|--------|------|----------|
| 免费 | 6GB | 正常速度 | ❌ 不支持 | 免费 |  [免费注册](https://mypikpak.com?invitation-code=74098243) |
| Premium 月付 | 10TB | 优先高速 | ✅ 支持 | $10.0/月 |  [购买月付](https://mypikpak.com/drive/payment?invitation-code=74098243) |
| Premium 年付 | 10TB | 优先高速 | ✅ 支持 | $100.99/年（约 $8.4/月） |  [购买年付](https://mypikpak.com/drive/payment?invitation-code=74098243) |

年付折算下来大约每月 8.4 美元，算一算 10TB 的价格其实挺有竞争力的——Dropbox 同价位只给 2TB。

如果只是想试试看，可以先注册免费账号，用邀请码 **74098243** 注册还有机会获得额外的 Premium 体验时间，体验完再决定要不要订阅。

> **注意**：WebDAV 功能是 Premium 专属，搭配 Alist 使用需要先开通 Premium。

---

## PikPak 搭配 Alist 能做什么

说到 PikPak Alist 组合，很多人问的核心问题是：有了 Alist，能额外解锁什么？

简单说几个场景：

1. **国内直连访问 PikPak 文件**：PikPak 的官网和 APP 在国内 IP 下无法访问，但 WebDAV 地址可以直连。把 WebDAV 挂载进 Alist，就等于在国内搭了一个访问 PikPak 内容的跳板。
2. **配合 NAS 使用**：群晖、极空间等 NAS 系统可以通过 WebDAV 把 Alist 上的 PikPak 内容映射到本地，在 NAS 上直接管理文件或者用 Emby/Jellyfin 刮削。
3. **接入 VidHub、Infuse 等播放器**：这些播放器支持 WebDAV 作为视频源，通过 Alist 挂载后，PikPak 里的视频可以直接串流到这些播放器里，体验媲美本地 NAS。
4. **用 OpenList 的离线下载功能**：OpenList（Alist 的接班工具，详情见下一节）专门对 PikPak 的离线下载做了支持，可以在 OpenList 里直接触发 PikPak 的云端下载，文件落地直接进 PikPak 空间。

---

## 关于 Alist 与 OpenList 的说明

这里需要插一句重要的现状说明。

原版 Alist 项目在 2024 年末被第三方公司收购，原开发者已经离开。目前社区推荐使用 **OpenList**（原 Alist 核心团队维护的开源分支），功能基本与原 Alist 一致，但由更可信的团队维护。下面的教程以 OpenList 为主，同时注明 Alist 的等效操作。

---

## 方法一：通过 PikPak 官方 WebDAV 挂载（推荐，需 Premium）

这是目前最稳定、最直接的方式。前提是你有 PikPak Premium 账号。

### 第一步：在 PikPak 里开启 WebDAV

打开 PikPak APP 或者桌面客户端，进入：

**设置 → 实验室功能 → WebDAV（会员专享）**

开启后，你会看到三个信息：

- **统一连接点（WebDAV 地址）**：`https://dav.mypikpak.com`
- **用户名**：系统生成的用户名
- **密码**：系统生成的密码

把这三项记下来，下一步要用。

### 第二步：安装 OpenList / Alist

**方式 A：Docker 安装（适合 NAS、服务器、家用 PC）**

新建一个 `docker-compose.yml` 文件，内容如下：

yaml
services:
  openlist:
    image: 'openlistteam/openlist:latest'
    container_name: openlist
    user: '0:0'
    volumes:
      - './data:/opt/openlist/data'
    ports:
      - '5244:5244'
    environment:
      - UMASK=022
    restart: unless-stopped


运行后，通过以下命令获取初始密码：

bash
# 随机生成新密码
docker exec -it openlist ./openlist admin random

# 或者手动设置密码
docker exec -it openlist ./openlist admin set 你的密码


**方式 B：桌面版（适合普通 PC 用户，免折腾）**

直接下载 Alist Desktop / OpenList Desktop 安装即可，不需要 Docker。

安装完成后，访问 `http://127.0.0.1:5244`，用 `admin` + 上面设置的密码登录。

### 第三步：在 OpenList 里添加 PikPak WebDAV 存储

登录进 OpenList 后台，进入：

**管理 → 存储 → 添加**

驱动选择 **WebDAV**，然后填入：

| 字段 | 内容 |
|------|------|
| 挂载路径 | `/pikpak`（自定义，用于在 Alist 界面里显示的目录名） |
| 地址 | `https://dav.mypikpak.com` |
| 用户名 | PikPak WebDAV 设置里显示的用户名 |
| 密码 | PikPak WebDAV 设置里显示的密码 |

填完点保存，回到 OpenList 首页，你就能看到 `/pikpak` 目录了，里面就是你 PikPak 云盘里的所有文件。

---

## 方法二：直接用 PikPak 驱动挂载（不依赖 WebDAV）

如果你不想走 WebDAV 这条路，Alist / OpenList 也有专门的 PikPak 驱动，直接用账号密码登录挂载。

进入 **管理 → 存储 → 添加**，驱动选择 **PikPak**，填入你的 PikPak 账号（邮箱）和密码，保存即可。

这个方式有几个注意点：

- 如果你是用 Google 账号快捷注册的 PikPak，这种方式**不能用**，因为 Alist 不支持 OAuth 跳转。需要先在 PikPak 账号设置里绑定邮箱并设置密码。
- 在国内服务器部署 Alist 时，可能出现 `Sorry, sharing is not available in the current region` 报错，原因是 Alist 服务器本身在国内 IP 段。这种情况需要给 Alist 配置代理，或者换用方法一的 WebDAV 方式（WebDAV 地址本身可以国内直连）。

---

## 挂载到 NAS 或播放器

Alist / OpenList 搭建好并成功挂载 PikPak 之后，它本身就提供一个 WebDAV 服务端，默认地址格式为：


http://你的IP或域名:5244/dav


**群晖 NAS 挂载方式：**

在群晖的文件管理器里，添加网络文件夹，选 WebDAV，地址填 `你的IP:5244/dav`，账号和密码填 Alist 的管理员账号密码（默认是 `admin`）。

**极空间 NAS 挂载方式：**

类似群晖，在极空间设置中添加 WebDAV 连接，端口 5244，路径 `/dav`。需要注意极空间目前对 WebDAV 的写入有限制，主要用于只读浏览和下载。

**VidHub 播放器：**

在 VidHub 里添加文件源 → 添加 WebDAV，服务器地址填 Alist 的 IP，端口 5244，路径填 `/dav`，账号密码填 Alist 的登录信息即可。

---

## 常见问题

**Q：用邀请码注册有什么好处？**

用邀请码 `74098243` 注册，有机会获得免费 Premium 会员体验时间，可以先试用 WebDAV 和无限速下载，满意再决定是否订阅。

**Q：免费用户能用 Alist 挂载 PikPak 吗？**

免费用户的 WebDAV 是关闭状态，无法使用官方 WebDAV 方式挂载。可以使用 Alist 的 PikPak 原生驱动（账号密码方式），但受限于免费账号 6GB 空间和非优先速度。

**Q：OpenList 和 Alist 有什么区别，用哪个？**

Alist 原项目已被转手，原核心开发者团队另起炉灶维护 OpenList，功能几乎相同。如果新手配置，建议直接用 OpenList，项目更活跃，文档也在持续更新。

**Q：搭建 Alist 需要服务器吗？**

不一定。如果只是在本地 PC 上用，直接装 Alist Desktop 就行，不需要云服务器。如果想在家里的 NAS 或者 24 小时开机的机器上跑，用 Docker 版本更合适。

---

## 总结

PikPak Alist 这套组合说复杂也不复杂，核心逻辑就是：

1. PikPak 负责高速拉取和存储资源
2. Alist / OpenList 把 PikPak 的空间通过 WebDAV 暴露出来
3. NAS、播放器、本地文件管理工具通过 WebDAV 接入，像操作本地文件一样使用 PikPak 里的内容

如果你还没有 PikPak 账号，可以用下面的链接注册，填入邀请码 `74098243` 有机会获得免费 Premium 体验：

👉 [注册 PikPak（邀请码：74098243）](https://mypikpak.com?invitation-code=74098243)

注册完之后先用免费版摸一摸，确认这套东西适合你的使用场景，再考虑 👉 [升级 Premium 套餐](https://mypikpak.com/drive/payment?invitation-code=74098243) 解锁 WebDAV 和 10TB 大空间。
