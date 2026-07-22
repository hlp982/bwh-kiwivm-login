# 搬瓦工 KVM 登录完整指南：KiwiVM 后台怎么进、SSH 怎么连、常用功能怎么用，一篇说清楚

买完搬瓦工 VPS 之后，第一道坎通常不是配置服务器，而是——后台在哪儿？密码是什么？

这个问题看起来很简单，但确实有不少朋友卡在这一步，好不容易买了机器，打开邮件一堆英文看不懂，不知道 KiwiVM 是什么，不知道 SSH 端口去哪找，甚至找不到登录入口。我之前也是这样过来的，踩过弯路之后，把整个流程整理成这篇文章，从进后台到用 SSH 连上服务器，再到 KiwiVM 面板里那些常用的功能，一次全说清楚。

---

## 什么是搬瓦工 KVM 和 KiwiVM？

先说清楚两个概念，很多人容易混。

**KVM** 是搬瓦工使用的虚拟化技术（Kernel-based Virtual Machine），目前所有在售套餐都基于 KVM 架构。这不是你要"登录"的东西，而是 VPS 的底层类型。

**KiwiVM** 才是你要登录的——它是搬瓦工官方自研的控制面板，全称 KiwiVM Control Panel。每台 VPS 有一个独立的 KiwiVM 实例，里面能做的事包括：开关机、重装系统、重置密码、迁移机房、创建快照、查看流量……日常管理几乎全在这里。

搞清楚这两个词，下面的教程就好理解多了。

---

## 搬瓦工 KVM 登录：两种方法进入 KiwiVM 后台

### 方法一：通过官网客户区进入（推荐）

这是最顺手的方式，不用记额外的密码或者地址。

1. 打开搬瓦工官网，用注册邮箱和密码登录（点击右上角 **Client Area**）
2. 登录成功后，顶部菜单找到 **Services → My Services**
3. 页面列出你所有的 VPS，找到想管理的那台，点进去
4. 在左侧或页面里找到 **KiwiVM Control Panel** 按钮，点一下
5. 自动跳转并免密登录进入该 VPS 的 KiwiVM 面板

没错，就这么简单。不需要输密码，点一个按钮就进去了。

### 方法二：直接访问 KiwiVM 地址登录

有时候你可能直接打开了 `kiwivm.64clouds.com`，会看到一个登录框，要求输入：

- **VPS IP 地址**
- **KiwiVM API Key**（不是你的账号密码，是一个独立的 Key）

这个 API Key 在哪找？进入 KiwiVM 面板后，左侧菜单有 **API** 选项，点进去就能看到和重置。第一次用建议走方法一，直接跳转进去，不用折腾 Key。

---

## 进了 KiwiVM，先看什么

登录进去第一眼，左侧是功能菜单，中间是你 VPS 的基础信息。

**Main Controls** 首页会显示：

- 服务器 IP 地址
- SSH 端口号（注意：搬瓦工的 SSH 端口不是 22，是随机分配的四五位数字）
- 内存、硬盘、月流量使用情况
- 当前状态（Running / Stopped）
- 开机/关机/重启按钮

**SSH 端口在这里找**，这一点很关键。很多人第一次用 SSH 连接失败，原因就是端口写错了——用了默认 22，但搬瓦工不走默认 22。

---

## 用 SSH 连接搬瓦工 VPS

找到 IP 和端口之后，连接方式很直接。

**Mac / Linux**，直接终端：

bash
ssh root@你的IP地址 -p 你的SSH端口


**Windows**，用 Xshell、MobaXterm 或者 Termius 都可以，填入主机 IP、端口，认证方式选密码，输入 root 密码登录。

密码从哪来？

- 首次购买：搬瓦工会把初始 root 密码发到你的注册邮箱，主题大概是 **"KiwiVM VPS Ready"** 或 **"VPS Information"**
- 重装系统后：新密码会在重装完成页面显示一次，只显示这一次，务必立刻复制保存
- 忘记密码：进 KiwiVM，左侧 **Root password modification**，点一下自动重置，新密码发邮件或显示在页面

---

## KiwiVM 常用功能速查

| 功能名称 | 位置 | 用途 |
|---|---|---|
| Main controls | 首页 | 查 IP / 端口 / 流量，开关机重启 |
| Install new OS | 左侧菜单 | 重装操作系统（需先关机） |
| Root password modification | 左侧菜单 | 重置 root 密码 |
| Migrate to another DC | Migration 分组 | 免费切换机房 |
| Snapshots | KiwiVM Extras | 创建 / 恢复快照 |
| Backups | KiwiVM Extras | 查看自动备份记录 |
| Two-factor authentication | Admin functions | 开启两步验证，提升安全性 |
| Detailed statistics | KiwiVM Extras | 查看 CPU / 网络的历史用量图表 |

---

## 几个操作的详细步骤

### 重装系统

搬瓦工支持 Debian、Ubuntu、Rocky Linux、AlmaLinux 等 20 多个系统镜像，重装没有次数限制。

1. 进入 KiwiVM，Main controls 页面点 **Stop** 关机
2. 等服务器状态变为 Stopped
3. 左侧点 **Install new OS**
4. 下拉选择系统版本
5. 勾选 "I agree that all data on my VPS will be lost"
6. 点 **Reload** 开始重装，一般两分钟内完成
7. **重装完成后立刻复制新密码和新端口**，这页关掉就没了

重装不会改变 IP 地址，但会生成新的 SSH 端口和密码。

### 迁移机房

这是搬瓦工的一个实用功能。如果你现在的机房延迟高或者丢包，可以免费切换到其他机房，数据可以一起迁移过去。

1. 左侧找 **Migration → Migrate to another DC**
2. 下拉菜单选目标机房
3. 点确认，等待迁移完成

注意：迁移后 IP 地址会变，如果绑定了域名要重新改解析。不同套餐可迁移的机房范围不同——KVM 基础套餐只能在几个普通机房之间切，CN2 GIA-E 套餐可以在 10 多个机房之间随意换，包括日本软银、荷兰联通等。

### 创建快照

做什么大改动之前先建个快照，出问题可以恢复。

1. 左侧 **Snapshots**
2. 点 **Create snapshot**
3. 等几秒钟完成

快照默认保存 30 天自动删除，点 **Set sticky** 可以设为永久保留（最多保留 2 个永久快照）。

---

## 套餐对比：不同机型 KiwiVM 能迁移的机房也不同

这一点很多人买之前没注意，直接影响后期灵活度，整理在这里：

| 套餐 | 价格 | 配置 | 可迁移机房数量 | 线路 | 购买 |
|---|---|---|---|---|---|
| KVM 基础套餐 | $49.99/年 | 1GB内存 / 2核 / 20GB SSD / 1TB流量 | 6个普通机房（美国、欧洲） | CN2 GT 普通线路 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=44) |
| CN2 GIA-E 套餐 | $49.99/季（$169.99/年） | 1GB内存 / 2核 / 20GB SSD / 1TB流量 | 10+个机房（含DC6/DC9/日本软银/荷兰联通） | 电信联通 CN2 GIA，移动 CMIN2 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=87) |
| 香港 CN2 GIA 套餐 | $89.99/月 | 1GB内存 / 2核 / 20GB SSD / 500GB流量 | 全部高端机房可选 | 三网直连 CN2 GIA，延迟最低 |  [查看香港套餐](https://bit.ly/BandWagonhost) |

简单说：预算有限或者纯学习用，KVM 套餐够了；对国内访问速度有要求，CN2 GIA-E 是性价比最高的选择，能切换到日本软银或者荷兰联通那几个好线路；追求极低延迟、不在乎价格，直接香港套餐。

👉 [查看搬瓦工全部在售套餐与当前价格](https://bit.ly/BandWagonhost)

---

## 买了搬瓦工，30 天内不爽可以退

这里顺便提一下搬瓦工的退款政策：购买后 30 天内，如果流量使用不超过 10%，可以在客户区自助申请全额退款，流程不麻烦，不需要开工单联系客服。用了将近一个月的时间测试，觉得不合适就退，还是比较良心的。

---

## 常见问题 FAQ

**Q：搬瓦工 KiwiVM 的密码是什么？**

KiwiVM 有两种登录方式。通过客户区点按钮进去是免密的；如果直接打开 KiwiVM 网址，需要用到 KiwiVM API Key，不是你的账号密码，也不是服务器 root 密码。API Key 在 KiwiVM 面板左侧的 API 菜单里查看。

**Q：KVM 登录 SSH 一直连不上怎么回事？**

大概率是端口写错了。搬瓦工的 SSH 端口不是 22，是五位随机数字，在 KiwiVM 首页 Main controls 里能看到。还有一种情况是 IP 被封，可以在 KiwiVM 里用黑名单检测工具确认，IP 封了要么换机房、要么付费换 IP。

**Q：重装系统之后原来装的东西还在吗？**

不在了。重装系统会清空所有数据，等于出厂重置。想保留数据的话，重装前先建一个快照，或者手动备份。

**Q：可以同时开多台搬瓦工 VPS 吗？**

可以，一个账号可以购买多台，每台有独立的 KiwiVM 控制面板，互相不影响。在 My Services 页面列表里可以看到和管理所有 VPS。

**Q：搬瓦工支持哪些支付方式？**

支付宝、PayPal、UnionPay 银联、以及主流信用卡都支持。国内用户直接用支付宝就行，付款体验还不错。

---

总结就一句话：搬瓦工 KVM 登录进 KiwiVM 后台操作路径是 **客户区 → My Services → KiwiVM Control Panel 按钮**，进去之后 SSH 信息在 Main controls 首页，其他功能按左侧菜单找。

如果还没买过搬瓦工 VPS，直接走下面的链接，当前页面可以看到所有在售套餐和实时价格：

👉 [前往搬瓦工官网，对比套餐选最适合你的方案](https://bit.ly/BandWagonhost)
