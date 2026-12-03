# DSH 命令桥 — 让 AI 安全地使用手机特权

给 AI 助手 DSHgo 一套**受控**的特权通道：普通只读命令直接跑，敏感操作必须弹窗由你点头，变砖级命令直接拒绝。

软件简陋可以自己修改，变成自己喜欢的样子，如果你也能分享就更好了。全程ai生成，介议勿用。

不装 KSU 模块也能用——App 自己监听本地端口。

> **关于权限框架**：本项目适配的是 **Stellar**（`roro.stellar`），不是原版 Shizuku。
> Stellar 兼容 Shizuku 的 API 习惯（清单里保留了 `rikka.shizuku.ShizukuProvider` 别名），
> 但 **Shizuku 本体不认 Stellar** —— 只装 Shizuku 用不了，装 Stellar 才行。

---

## 它解决什么问题

AI 要帮你操作手机，就得有权限。无限权限很危险，没权限又什么都干不了。

这个方案把命令分成三级：

| 级别 | 谁来决定 | 典型命令 |
|---|---|---|
| **normal** | 自动放行（只读白名单） | `id` `ls` `cat` `getprop` `df` `ps` |
| **adb / root** | 先由模型评估风险，低危放行、高危弹窗问你 | 写文件、删应用、改设置 |
| **forbidden** | 直接拒绝，不问你也不问模型 | `mkfs` `rm -rf /sdcard` `fastboot flash` |

判断"危不危险"有两道关：

1. **硬护栏**（脚本层，不可绕过）：变砖级命令直接拒
2. **模型预审**（可配置）：让另一个 AI 窗口评估风险分，≥阈值转人工

---

## 两种运行模式

App 里点一下切换，`mode.json` 记录：

### 模块模式（推荐，有 KSU/Magisk）

```
AI → 127.0.0.1:18741 → KSU 模块 → 执行
                            ↓ 高危
                       App 弹窗 → 你点允许/拒绝
```

模块负责监听和执行，App 只负责弹窗。省电，重启后自动起来。

### App 模式（没有 root 也能用）

```
AI → 127.0.0.1:18741 → App 自己监听 → 用 Stellar 的 ADB 权限执行
```

App 全包。前提是已通过 Stellar 拿到 ADB 权限。

**两种模式协议完全一致，插件不用改。**

---

## 安装

### 通用（App 模式，无 root）

1. 装 `dsh-approver-4.5.apk`
2. 打开，按顺序点：
   - **0. 开启「所有文件访问」权限** — 跳系统设置打开开关，否则读不到 `/sdcard`
   - **1. 开启悬浮窗权限**
   - **2. 连接 Stellar** — 获取 ADB 权限
   - **3. 检查权限并测试命令**
   - **4. 启动审批服务**
3. 确认模式按钮显示「当前【App 运行】」

### 模块模式（有 KSU 或 Magisk）

1. 先刷 `dsh_cmdbridge-v1.2.0.zip`，重启
2. 装 `dsh-approver-4.5.apk`
3. 打开 App，切到「模块模式」
4. 重启一次让模块接管端口

---

## 安装插件（dsh-go 手机 App）

插件是给 AI 助手用的入口——装完之后 AI 才能调起命令桥。

1. 解压 `dsh-plugin-cmdbridge-v1.2.0.zip`，得到 `local-cmd-bridge/` 目录
2. 把整个目录放进：
   ```
   ~/.dsh/dsh-go/plugins/local-cmd-bridge/
   ```
3. 重启 dsh-go，或刷新插件
4. 侧栏 / 功能页应出现「命令桥」面板，输入框上方出现状态条

状态条显示：
- **在线 · 127.0.0.1:18741** — 端口通
- **离线（先刷入 KSU 模块）** — 连不上，检查 App 或模块是否在跑

插件目录结构：

```
local-cmd-bridge/
├── package.json          插件元信息与界面声明
├── cordis.patch.yml      挂载点
└── lib/index.js          全部逻辑
```

> 插件是纯 JS，没有编译产物，改完直接生效。

## 接进 AI 助手

### 端口与协议

```
地址: 127.0.0.1:18741
协议: 一行 JSON 请求 → 一行 JSON 响应
```

**请求**

```json
{"level":"adb","cmd":"ls /sdcard","purpose":"列文件","token":"...","reqid":"req1"}
```

| 字段 | 说明 |
|---|---|
| `level` | `normal` / `adb` / `root` |
| `cmd` | 要执行的命令 |
| `purpose` | 干什么用，会显示在审批弹窗上 |
| `token` | 密钥，必须与 `cmdbridge.token` 一致 |
| `reqid` | 请求标识，用于取消和追踪 |

**响应**

```json
{"ok":true,"code":0,"out":"...","err":"","tier":"low"}
```

| code | 含义 |
|---|---|
| 0 | 成功 |
| 403 | 被拒绝（用户拒绝 / 护栏拦截 / token 错） |
| 408 | 审批超时，未执行 |
| 400 | 请求格式错 |

### token 文件

```
/sdcard/Download/.DSH-Go/cmdbridge.token
```

首次使用自己写一个随机字符串进去，插件侧读同一个文件。

---

## 审批模式

改 `/sdcard/Download/.DSH-Go/cmdbridge/mode.json`：

```json
{
  "mode": "hybrid",
  "backend": "module",
  "hybridAllowRisk": 50,
  "autoDenyRisk": 55
}
```

| mode | 行为 |
|---|---|
| `manual` | 全部提权命令都弹窗问你 |
| `hybrid` | 风险 ≤ `hybridAllowRisk` 自动放行，超过就弹窗 |
| `auto` | 模型直接放行或拒绝，不问你 |

**任何模式下，属于变砖级的命令都会被直接拒绝。**

---

## 审计

所有决策都记在：

```
/sdcard/Download/.DSH-Go/cmdbridge/audit.jsonl
```

格式（一行一条）：

```json
{"ts":1796314245000,"id":"req-1","mode":"hybrid","level":"adb",
 "cmd":"touch /data/data/x","verdict":"allow","by":"user",
 "risk":65,"tier":"high","reason":"人工批准"}
```

`by` 字段告诉你**是谁**做的决定：

| by | 含义 |
|---|---|
| `user` | 你在弹窗上点的 |
| `timeout` | 没人管，超时拒绝了 |
| `guard` | 护栏拦下的 |
| `token` | 密钥不对 |
| `allowlist` | 只读白名单放行 |
| 其他 | 模型判定的 |

App 里点「日志」可以看完整记录，支持按来源筛选。

---

## 哪些东西会被拒绝

这些命令**不问模型也不问你，直接拒绝**：

```
mkfs*                                 格式化分区
dd ... of=/dev/block ...              写块设备
fastboot flash/erase/format           刷机
wipe data/userdata/system/cache       擦除
rm -rf /sdcard   /storage   /mnt      清空存储
rm -rf /data/adb   /data/system       删模块或系统
rm -rf /system   /vendor              删系统分区
rm -rf /root/workspace  ~/workspace   删工作区
find /sdcard -delete                  批量删
dd if=... of=/sdcard/...              填充存储
chmod -R 000 /sdcard  /data           锁死权限
```

改动这些规则在 `handler.sh` 的 `hard_block()`。

---

## 文件说明

| 文件 | 用途 |
|---|---|
| `dsh-approver-4.5.apk` | App：弹窗审批 + 可选自带端口服务 |
| `dsh_cmdbridge-v1.2.0.zip` | KSU/Magisk 模块：端口监听与执行 |
| `dsh-plugin-cmdbridge-v1.2.0.zip` | dsh-go 插件：AI 侧的调用入口 |

三者关系：

```
AI 助手
   ↓ 插件（dsh-plugin-cmdbridge）
   ↓ TCP 127.0.0.1:18741
模块（有 root）  或  App（无 root）
   ↓ 分级审批 / 护栏 / 审计
执行命令
```

---

## 常见问题

**装好了但提示端口启动失败 EPERM**
App 清单缺 `INTERNET` 权限。这个版本已经带上，如果你自己改过清单要注意。

**提示 EADDRINUSE**
端口被占了。要么切到模块模式（App 会主动让出端口），要么看看有没有旧进程。

**token 一直"读不到"**
没开「所有文件访问」权限。点 0 号按钮去系统设置里打开。

**插件显示离线**
插件连的端口和 App/模块监听的端口不一致，或者插件是旧的安装副本没更新。

**弹窗不出现**
1. 悬浮窗权限开了没
2. 第 4 步服务启动了没
3. 看看审计日志里 `by` 是什么——如果全是模型判定，说明风险分没到阈值，不会弹窗

---

## 安全边界

这套东西的定位是**把风险讲清楚，而不是假装没有风险**。

- 低危只读：直接给，不打扰
- 高危改动：一定让你看见、让你点
- 变砖级：直接拒，没有例外

它**不是**沙箱，无法阻止已经拿到 root/shell 的恶意代码。它的价值在于：**当 AI 要动你的数据时，你有最后一道可以点"不允许"的关口。**
