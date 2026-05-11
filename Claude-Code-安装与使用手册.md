# Claude Code 安装与使用手册（Windows）

> 本文档基于 Windows 11 + Node.js v20.20.0 + Claude Code v2.1.138 的实际安装调试过程整理。

---

## 📌 快速索引

- [一、安装前置条件](#一安装前置条件)
- [二、安装步骤](#二安装步骤)
- [三、解决 PowerShell 执行策略问题](#三解决-powershell-执行策略问题)
- [四、解决网络连接问题（关键）](#四解决网络连接问题关键)
- [五、首次启动与登录](#五首次启动与登录)
- [六、常用命令与快捷键](#六常用命令与快捷键)
- [七、模型与订阅说明](#七模型与订阅说明)
- [八、常见问题 FAQ](#八常见问题-faq)

---

## 一、安装前置条件

| 项 | 要求 | 检查命令 |
|---|---|---|
| Node.js | ≥ 18（推荐 20+） | `node -v` |
| npm | 随 Node.js 安装 | `npm -v` |
| 科学上网工具 | **必需**（Anthropic 屏蔽中国大陆/香港） | — |

> ⚠️ **重要：Anthropic 服务在中国大陆和中国香港地区被屏蔽**，必须使用代理访问，且节点需在支持的国家。

---

## 二、安装步骤

### 1. 通过 npm 全局安装

```powershell
npm install -g @anthropic-ai/claude-code
```

安装成功后会出现：
```
added 2 packages in 24s
```

### 2. 验证安装

```powershell
claude --version
# 或（如遇 PowerShell 执行策略限制）
claude.cmd --version
```

正常输出示例：
```
2.1.138 (Claude Code)
```

---

## 三、解决 PowerShell 执行策略问题

### 问题现象

```
claude : 无法加载文件 C:\Users\xxx\AppData\Roaming\npm\claude.ps1
因为在此系统上禁止运行脚本
```

### 解决方法

**方法 1（推荐）：调整执行策略**

以**普通用户**身份打开 PowerShell，执行：

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

输入 `Y` 确认。之后可直接使用 `claude` 命令。

**方法 2（临时）：用 `.cmd` 后缀调用**

```powershell
claude.cmd --version
```

---

## 四、解决网络连接问题（关键）

### 典型错误

```
Unable to connect to Anthropic services
Failed to connect to api.anthropic.com: ERR_BAD_REQUEST
```

### 原因分类

| 错误类型 | 原因 |
|---|---|
| 连接超时 / ENOTFOUND | 未开代理，或代理端口错误 |
| **ERR_BAD_REQUEST** | ✅ 代理能通，但**节点所在地区不被 Anthropic 支持**（如香港） |

### 解决方案

#### 1. 配置代理环境变量

**临时配置（当前终端会话有效）：**

- **Git Bash：**
  ```bash
  export HTTPS_PROXY=http://127.0.0.1:33210
  export HTTP_PROXY=http://127.0.0.1:33210
  ```

- **PowerShell：**
  ```powershell
  $env:HTTPS_PROXY="http://127.0.0.1:33210"
  $env:HTTP_PROXY="http://127.0.0.1:33210"
  ```

**永久配置（所有终端生效）：**

PowerShell 中执行：
```powershell
setx HTTPS_PROXY "http://127.0.0.1:33210"
setx HTTP_PROXY "http://127.0.0.1:33210"
```

或手动：`系统属性 → 环境变量 → 用户变量 → 新建`
- 变量名：`HTTPS_PROXY`，值：`http://127.0.0.1:33210`
- 变量名：`HTTP_PROXY`，值：`http://127.0.0.1:33210`

> 📝 将 `33210` 替换为你自己的代理端口。

#### 2. 检查节点地区 ⭐必查

```bash
curl --proxy http://127.0.0.1:33210 https://ipinfo.io
```

**✅ Anthropic 支持的地区（可用节点）：**
美国 🇺🇸 / 日本 🇯🇵 / 新加坡 🇸🇬 / 英国 🇬🇧 / 德国 🇩🇪 / 加拿大 🇨🇦 / 台湾 🇹🇼 / 韩国 🇰🇷

**⛔ 不支持的地区（会被拒绝）：**
中国大陆、**中国香港**、澳门、俄罗斯、伊朗等

若 `country` 显示为 `HK` / `CN`，请在代理软件中**切换到美国或日本节点**。

完整支持列表：https://www.anthropic.com/supported-countries

---

## 五、首次启动与登录

### 1. 启动

```bash
claude
```

### 2. 选择主题

用方向键选择（推荐 `Dark mode`），回车确认。

### 3. 选择登录方式

```
1. Claude account with subscription · Pro, Max, Team, or Enterprise
2. Anthropic Console account · API usage billing
3. 3rd-party platform · Amazon Bedrock, Microsoft Foundry, or Vertex AI
```

| 选项 | 适合 | 费用 |
|---|---|---|
| **1. Claude subscription** | 有 Claude Pro/Max 订阅 | 包月 $20-$200 |
| **2. Console API** | 有 Anthropic API Key | 按 token 用量 |
| **3. 3rd-party** | 企业云平台 | 走云厂商账单 |

登录时会打开浏览器，**浏览器也必须走代理**。

### 4. 信任工作目录

首次启动会询问是否信任当前目录，选 `Yes`。

---

## 六、常用命令与快捷键

### 6.1 斜杠命令（在 Claude Code 内输入）

| 命令 | 作用 |
|---|---|
| `/help` | 查看所有命令 |
| `/clear` | 清空当前会话上下文（新任务开始时用）⭐ |
| `/compact` | 压缩历史对话（长会话节省 token） |
| `/init` | 生成项目记忆文件 `CLAUDE.md` ⭐ |
| `/memory` | 编辑项目/用户记忆 |
| `/model` | 切换模型（Sonnet / Opus / Haiku） |
| `/cost` | 查看 token 消耗和费用 |
| `/status` | 查看账号信息、订阅、配额 |
| `/review` | 让 Claude review 当前代码 |
| `/agents` | 管理子 agent |
| `/mcp` | 管理 MCP 服务器 |
| `/config` | 查看/修改配置 |
| `/login` / `/logout` | 登录 / 退出 |
| `/exit` 或 `Ctrl+C` 两次 | 退出 Claude Code |

### 6.2 输入框快捷键

| 快捷键 | 作用 |
|---|---|
| `@` + 文件名 | 引用文件（如 `@src/app.js`） |
| `#` + 内容 | 添加到 `CLAUDE.md` 项目记忆 |
| `!` + 命令 | 直接执行 Bash（如 `!git status`） |
| `Shift + Enter` | 多行输入换行 |
| `Esc` | 中断 Claude 正在执行的操作 |
| `Shift + Tab` | 切换模式（Edit / Plan / Auto-accept） |
| `Ctrl + L` | 清屏 |
| `↑` / `↓` | 历史输入 |
| `Tab` | 路径自动补全 |

### 6.3 模式说明

| 模式 | 切换 | 说明 |
|---|---|---|
| **Edit**（默认） | — | 每次改文件都需确认 |
| **Plan Mode** | `Shift+Tab` 一次 | 只规划不改代码，讨论方案用 ⭐ |
| **Auto-accept** | `Shift+Tab` 两次 | 自动同意所有改动（谨慎使用） |

### 6.4 启动参数

```bash
# 带任务启动
claude "帮我重构 src/utils.js"

# 执行任务后退出（适合脚本）
claude -p "总结这个项目做了什么"

# 继续上次会话
claude --continue

# 恢复指定会话
claude --resume

# 只读计划模式
claude --permission-mode plan
```

---

## 七、模型与订阅说明

### 7.1 模型家族（从强到弱）

| 档次 | 代表版本 | 定位 | 速度 | 能力 |
|---|---|---|---|---|
| 🏆 **Opus** | Claude Opus 4.5 | 最强，复杂推理 | 慢 | 最高 |
| ⭐ **Sonnet** | **Claude Sonnet 4.6** | 主力编程模型 | 中 | 强 |
| ⚡ **Haiku** | Claude Haiku 4.5 | 轻量快速 | 快 | 一般 |

### 7.2 订阅套餐

| 套餐 | 价格 | 可用模型 |
|---|---|---|
| Free | 免费 | Sonnet（受限） |
| **Claude Pro** | $20/月 | Sonnet 主用 + 少量 Opus |
| **Claude Max 5x** | $100/月 | Sonnet + Opus（配额更大） |
| **Claude Max 20x** | $200/月 | Sonnet + Opus（最大） |
| **API** | 按量付费 | 所有模型 |

### 7.3 模型使用建议

| 场景 | 推荐 |
|---|---|
| 日常写代码、改 bug、重构 | **Sonnet 4.6** ⭐ |
| 复杂架构设计、大型重构 | Opus |
| 疑难调试、深度代码审查 | Opus |
| 写文档、翻译、简单任务 | Haiku |

切换模型：输入 `/model`。

---

## 八、常见问题 FAQ

### Q1：`claude` 命令提示无法加载脚本？
→ 见 [第三节](#三解决-powershell-执行策略问题)，调整 PowerShell 执行策略。

### Q2：`ERR_BAD_REQUEST` 无法连接？
→ 代理节点在不支持地区（如香港），切换到美国/日本节点。

### Q3：每次打开新终端都要重新 export 代理？
→ 用 `setx` 永久写入环境变量，或写入 `~/.bashrc`（Git Bash）/ PowerShell `$PROFILE`。

### Q4：如何查看账号配额？
→ 在 Claude Code 内输入 `/status` 或 `/cost`；或登录 https://claude.ai/settings/billing。

### Q5：如何让 Claude 记住我的项目信息？
→ 进入项目目录执行 `claude` 后输入 `/init`，会自动生成 `CLAUDE.md` 项目记忆文件。

### Q6：如何更新 Claude Code？
```bash
npm update -g @anthropic-ai/claude-code
# 或
claude update
```

### Q7：长对话费用太高怎么办？
→ 用 `/compact` 压缩历史，新任务用 `/clear` 清空上下文。

### Q8：在哪查看完整官方文档？
- 官方文档：https://docs.claude.com/en/docs/claude-code/overview
- 支持国家列表：https://www.anthropic.com/supported-countries

---

## 📎 附录：当前环境快照

| 项 | 值 |
|---|---|
| 操作系统 | Windows 11 22H2 |
| Node.js | v20.20.0 |
| npm | 10.8.2 |
| Claude Code | 2.1.138 |
| 默认模型 | Claude Sonnet 4.6（`claude-sonnet-4-6`） |
| 代理 | `http://127.0.0.1:33210`（节点需在支持地区） |

---

## 🎯 推荐首次实战命令

进入任意项目目录后：

```bash
cd 你的项目目录
claude
```

进入后尝试：
```
/init                                    # 生成 CLAUDE.md
解释这个项目的架构
找出 src/ 下最复杂的 3 个函数
帮我 review 最近一次 git 提交
写一个 README.md 介绍这个项目
```

---

*文档生成日期：2026-05-11*
