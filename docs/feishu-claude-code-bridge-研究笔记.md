# feishu-claude-code-bridge 研究笔记

> 来源：GitHub 主动研究（zarazhangrui/feishu-claude-code-bridge）
> npm 包名：`lark-channel-bridge`
> 版本：0.1.32
> 研究日期：2026-05-26

## 一句话定位

一个轻量级 npm CLI 工具，把飞书/Lark 消息桥接到本地 Claude Code CLI，让手机飞书就能远程操控电脑上的 Claude Code 写代码、读文件、改项目。

## 核心功能

| 功能 | 说明 |
|------|------|
| **消息转发** | 飞书私聊或群聊 @机器人 → 转发给本地 `claude` CLI |
| **流式卡片** | Claude 的回复和工具调用实时更新在一张飞书卡片上，不用等最终结果 |
| **会话隔离** | 每个聊天有自己的 Claude session，对话可续接 |
| **抢占+合并** | 新消息打断正在运行的任务；连续快速发送的消息合并为一次请求 |
| **多工作区** | `/ws` 切换命名项目目录，每个工作区独立 session |
| **图片/文件** | 直接发送图片或文件，Claude 读取本地下载路径 |
| **交互卡片** | `/help`、`/ws list`、`/status` 返回带按钮的卡片 |
| **权限控制** | 支持用户白名单、群聊白名单、管理员三级权限 |
| **守护进程** | macOS launchd / Linux systemd / Windows Task Scheduler 后台常驻 |

## 安装与配置

### 前提条件

- Node.js >= 20
- `claude` CLI 已安装并登录
- 飞书/Lark 账号

### 安装

```bash
npm install -g lark-channel-bridge
```

> ⚠️ 后台服务模式必须全局安装，npx 临时路径会被清理导致守护进程失效。

### 首次配置（扫码绑定）

```bash
lark-channel-bridge run
```

首次运行自动进入二维码向导：
1. 终端显示二维码
2. 飞书 App 扫码
3. 选择或创建 PersonalAgent 应用
4. 凭证自动写入 `~/.lark-channel/config.json`

### 后台常驻

```bash
lark-channel-bridge start     # 安装为系统守护进程
lark-channel-bridge stop      # 停止
lark-channel-bridge restart   # 重启
lark-channel-bridge status    # 查看状态
```

- **macOS** → `~/Library/LaunchAgents/ai.lark-channel-bridge.bot.plist`
- **Linux** → `~/.config/systemd/user/lark-channel-bridge.bot.service`
- **Windows** → Task Scheduler `LarkChannelBridge.Bot`

## 飞书内命令

| 命令 | 作用 |
|------|------|
| `/new`, `/reset` | 清空当前会话 |
| `/cd <path>` | 切换工作目录 |
| `/ws save <name>` | 保存当前目录为命名工作区 |
| `/ws use <name>` | 切换到命名工作区 |
| `/ws list` | 列出工作区 |
| `/ws remove <name>` | 删除工作区 |
| `/status` | 查看当前状态 |
| `/config` | 调整偏好设置（回复风格、工具调用显示、权限控制） |
| `/stop` | 停止正在运行的任务 |
| `/timeout [N/off/default]` | 空闲超时（分钟） |
| `/ps` | 列出运行中的进程 |
| `/exit <id>` | 停止指定进程 |
| `/reconnect` | 强制重连 WebSocket |
| `/doctor [描述]` | 用 Claude 自我诊断近期日志 |
| `/help` | 帮助卡片 |

## 数据目录

| 路径 | 内容 |
|------|------|
| `~/.lark-channel/config.json` | 应用凭证（App ID / Secret），权限 600 |
| `~/.lark-channel/sessions.json` | 每个聊天/话题的 Claude session id + cwd |
| `~/.lark-channel/workspaces.json` | 命名工作区映射 |
| `~/.lark-channel/processes.json` | 运行中的进程注册表 |
| `~/.lark-channel/media/<chatId>/` | 下载的图片/文件，24h 清理 |
| `~/.lark-channel/logs/YYYY-MM-DD.log` | 结构化日志（JSONL），7 天自动清理 |

## 权限控制配置

通过飞书内发送 `/config` 配置三级权限：

```json
{
  "preferences": {
    "access": {
      "allowedUsers": ["ou_xxxxxxxxxxxxx"],
      "allowedChats": ["oc_xxxxxxxxxxxxx"],
      "admins":       ["ou_xxxxxxxxxxxxx"]
    }
  }
}
```

- `allowedUsers`：限定可使用的用户（空 = 不限制）
- `allowedChats`：限定可响应的群聊（DM 始终不受限制）
- `admins`：只有管理员能执行 `/account`、`/config`、`/exit`、`/reconnect`、`/doctor`、`/cd`、`/ws`

获取 `open_id` / `chat_id`：让目标用户发一条消息，然后终端执行：

```bash
grep '"event":"enter"' ~/.lark-channel/logs/$(date +%Y-%m-%d).log | tail -5
```

## 与乔帮主课程的关联

| 关联点 | 价值 |
|--------|------|
| **远程操控 Claude Code** | 手机飞书就能让家里的电脑写代码，适合"随时有想法随时落地"的创作习惯 |
| **多工作区切换** | 不同项目（知识库、公众号、课程）快速切换，session 隔离不串台 |
| **团队共享** | 权限控制后，小团队成员可以共用一台电脑的 Claude Code 能力 |
| **内容生产管线** | 飞书内直接让 Claude 生成内容、改文章、做研究，结果直接沉淀在飞书 |
| **与经验复刻系统结合** | 手机端触发 Skill 执行，电脑端自动运行，实现"移动端意图 → 桌面端执行"的完整链路 |

## 技术栈

- Node.js >= 20, ESM
- `@larksuiteoapi/node-sdk`：飞书开放平台 SDK
- `@clack/prompts`：终端交互
- `commander`：CLI 框架
- `qrcode-terminal`：终端二维码渲染
- WebSocket 长连接接收飞书事件

## 飞书开放平台权限配置（关键踩坑点）

lark-channel-bridge 扫码创建的 PersonalAgent 默认只开通了基础权限。要实现**群里不用 @ 就能回复**，必须手动在飞书开放平台开启额外权限。

### 必开权限清单

| 权限名称 | 权限标识 | 是否敏感 | 作用 |
|----------|----------|----------|------|
| 获取群组中所有消息 | `im:message.group_msg` | 敏感权限 | **核心**：群里不用 @ 也能收到消息 |
| 获取群组中用户 @机器人消息 | `im:message.group_at_msg:readonly` | 免审 | 群里 @机器人时接收消息 |
| 获取群组中其他机器人和用户 @当前机器人的消息 | `im:message.group_at_msg.include_bot:readonly` | 免审 | 其他机器人 @当前机器人时接收 |
| 读取用户发给机器人的单聊消息 | `im:message.p2p_msg:readonly` | 免审 | 私聊消息接收 |
| 查看 Pin 消息 | `im:message.pins:read` | 免审 | 读取群 Pin 消息 |

### 开启路径

1. 打开 [飞书开放平台](https://open.feishu.cn/app) → 找到你的应用
2. 左侧菜单 → **权限管理** → **应用身份权限**
3. 在 **消息与群组** 分类下勾选上表中的权限
4. 点 **保存**（均为免审权限，立即可用）

### 踩坑记录

**问题**：`config.json` 中已设置 `requireMentionInGroup: false`，群里不 @ 仍然不回复。

**原因**：`requireMentionInGroup` 只是 bridge 端的逻辑开关，飞书开放平台没有授予 `im:message.group_msg` 权限时，bridge 根本收不到非 @ 的消息。

**解决**：飞书开放平台开启 `im:message.group_msg` → 保存 → 发送 `/reconnect` 或重启 bridge。

**乔帮主机器配置存档**：
- 应用 ID：`cli_aa9e9fc865395bb7`
- 管理员 open_id：`ou_bc408d0d9f55f6e701f00666dcd21cc8`
- `requireMentionInGroup: false`（群里任何消息都响应）
- `runIdleTimeoutMinutes: 30`（30 分钟空闲自动 kill）
- `messageReply: markdown`（轻量流式 markdown 卡片）
- `showToolCalls: true`（显示工具调用过程）

## 参考链接

- GitHub：[github.com/zarazhangrui/feishu-claude-code-bridge](https://github.com/zarazhangrui/feishu-claude-code-bridge)
- npm：[npm.im/lark-channel-bridge](https://npm.im/lark-channel-bridge)
- 飞书文档详情：[larkcommunity.feishu.cn/docx/OaRIdFIRFoLM3xxTmKwcetHqn5e](https://larkcommunity.feishu.cn/docx/OaRIdFIRFoLM3xxTmKwcetHqn5e)
