# 飞书会议自动化实战课：lark-minutes-tasks

> 来源：Zara Zhang 开源项目实测 + 乔帮主完整踩坑经验
> 时长：约 20 分钟实操
> 目标：安装、配置、跑通 minutes.md，实现"会议纪要 → 行动项 → AI 自动执行"

---

## 课前一句话

开完会最痛苦的不是开会本身，是会后整理待办。

lark-minutes-tasks 的核心理念：**把 to-do 变成 done**。

不是给你一个待办清单，是直接用 AI 把会上说的每件事办了。

---

## 第一部分：它是什么

### 1.1 定位

```
飞书妙记 URL / 会议纪要文档
         ↓
    lark-minutes-tasks (Claude Code Skill)
         ↓
    ├─ 读取逐字稿 / 会议纪要
    ├─ 扫描 Wake Word 指令（你在会上直接给 AI 下的命令）
    ├─ 提取所有行动项（明确的 + 隐含的）
    ├─ 制定执行方案（发消息、约会议、写文档、查信息...）
    ├─ 展示编号列表，你选哪些让 AI 做
    └─ 执行。Done。
```

### 1.2 七种行动类型

| 类型 | 会上说什么 | AI 怎么做 |
|------|-----------|----------|
| 发消息 | "把这个发给小王" | 起草消息 → 复制到剪贴板 → 你一键粘贴发送 |
| 约会议 | "下周约个 follow up" | 查日历空闲 → 创建日程 |
| 写文档 | "整理一下写个文档" | 创建飞书文档 |
| 查信息 | "看一下这个竞品" | WebSearch / 飞书文档搜索 → 给摘要 |
| 试用产品 | "装一下试试" | 找到链接/安装方式 → 发给你 |
| 创建任务 | "安排一下给小李" | 飞书任务创建待办 |
| 读文档 | "review 一下这个 PRD" | 拉取文档 → 读完给摘要 |

### 1.3 Wake Word：最独特的设计

开会时随口说一句触发词（比如"帮我"），会后 AI 自动从逐字稿里打捞你的指令，置顶为最高优先级执行。

**示例：**
- 会上说"帮我，回头把这个方案整理发给老板" → 会后自动提取为"整理方案文档发给老板"
- 会上说"帮我，约一下小王下周聊" → 会后自动提取为"约小王下周聊"

你不需要记住自己说了什么，AI 替你记着。

---

## 第二部分：前置准备

### 2.1 环境检查清单

| 检查项 | 命令 | 预期结果 |
|--------|------|---------|
| Node.js >= 20 | `node -v` | v20+ |
| Claude Code CLI | `claude -v` | 已安装并登录 |
| lark-cli | `lark-cli -v` | 有版本号输出 |
| lark-cli 配置 | `lark-cli config show` | 显示 tenant 和 appId |

### 2.2 安装 lark-cli

```bash
npm install -g @larksuite/cli
```

> ⚠️ 国内网络可能需换 npm 源：`npm config set registry https://registry.npmmirror.com`

### 2.3 初始化配置

```bash
lark-cli config init
```

按提示选择：
- tenant：feishu（国内版）/ lark（国际版）
- brand：按你的飞书版本选

### 2.4 授权登录

```bash
lark-cli auth login --domain all
```

终端会输出一个链接，复制到浏览器完成飞书授权。

> ⚠️ **踩坑 1：代理导致链接打不开**
> 如果你的浏览器配置了代理（如 `127.0.0.1:10808`），可能出现 `ERR_PROXY_CONNECTION_FAILED`。
> **解决**：关闭浏览器代理，或换 Safari 打开，或设置 `LARK_CLI_NO_PROXY=1` 后重新获取链接。

---

## 第三部分：安装 Skill

### 3.1 下载 minutes.md

```bash
mkdir -p ~/.claude/commands
curl -L https://raw.githubusercontent.com/zarazhangrui/lark-minutes-tasks/main/minutes.md \
  -o ~/.claude/commands/minutes.md
```

### 3.2 验证安装

```bash
wc -l ~/.claude/commands/minutes.md
# 预期输出：约 169 行
```

### 3.3 两种调用方式

**方式 A：本地 Claude Code 终端**
```
/minutes https://your.feishu.cn/minutes/xxxxxxxx
```

**方式 B：飞书群远程触发（需配合 lark-channel-bridge）**

在飞书群里直接发送：
```
/minutes https://your.feishu.cn/minutes/xxxxxxxx
```

手机随时随地触发，电脑自动执行。

---

## 第四部分：实战全流程

### 4.1 场景：分析一个会议纪要文档

**输入**：飞书会议纪要文档链接
```
https://vcnf6h45v8ij.feishu.cn/docx/CtDmdD1Bfoco4GxBSyMcn83LnQf
```

### 4.2 执行步骤

**Step 1：触发 Skill**
```
/minutes https://vcnf6h45v8ij.feishu.cn/docx/CtDmdD1Bfoco4GxBSyMcn83LnQf
```

**Step 2：Onboarding（首次使用）**

Skill 会自动：
1. 获取你的飞书姓名（用于匹配发言人）
2. 询问 Wake Word 设置

> ⚠️ **踩坑 2：user token 过期**
> 如果显示 `User token has expired. Only bot identity is available.`，第一步会失败。
> **解决**：
> - 方案 A：重新执行 `lark-cli auth login --domain all`
> - 方案 B：手动跳过 onboarding，告诉 Skill"继续用 bot 身份"

**Step 3：解析输入**

Skill 识别到这是 `/docx/` 路径的会议纪要文档，自动走路径 B：
1. 用 `lark-cli docs +fetch` 读取文档内容
2. 在文档末尾寻找逐字稿链接
3. 如果找到，继续读取逐字稿
4. 如果没找到，基于会议纪要本身提取行动项

**Step 4：读取文档（实测成功）**

```bash
lark-cli docs +fetch --doc "CtDmdD1Bfoco4GxBSyMcn83LnQf" --as bot --format pretty
```

输出：文档完整内容（标题、总结、智能章节、关键决策、金句时刻）

> ✅ **实测确认**：bot 身份可以成功读取飞书文档

**Step 5：获取逐字稿**

```bash
lark-cli minutes minutes get --params '{"minute_token": "obcnhoz67m7giv5a3r432a62"}' --as user
```

✅ 成功返回妙记元数据（标题、时长、owner 等）

然后下载逐字稿：
```bash
lark-cli vc +notes --minute-tokens obcnhoz67m7giv5a3r432a62 --as user
```

✅ 成功下载 transcript.txt（92 行完整逐字稿）

> ⚠️ **踩坑 3：minutes API 需要单独申请权限**
> 飞书开放平台默认不开启妙记读取权限。需要手动申请 + 重新授权。
> **解决**：
> 1. 打开 [飞书开放平台](https://open.feishu.cn/app)
> 2. 找到你的应用（如 `cli_a97c248542389bb7`）
> 3. 权限管理 → 搜索 `minutes:minutes.basic:read`
> 4. 申请权限（免审）
> 5. **关键**：重新运行 `lark-cli auth login`，扫码授权后新 scope 才生效
> 6. 逐字稿还需额外申请：`minutes:minutes:readonly` + `minutes:minutes.artifacts:read` + `minutes:minutes.transcript:export`
>
> **身份选择**：bot 身份无法访问用户私人妙记，必须用 user 身份（`--as user` 或不加参数，因为 defaultAs 已设为 user）

**Step 6：基于会议纪要提取行动项**

即使没有逐字稿，会议纪要文档本身已包含 AI 生成的总结、关键决策等内容。Skill 会自动分析这些内容提取隐含行动项。

**示例提取（以 Crowd 防封分享会为例）：**

```
## 行动项（共 5 项）

1. 整理 Cloud 防封指南
   说明：将本次分享的网络环境、注册、订阅、使用雷区等要点整理成结构化文档
   方案：创建飞书文档，按环节分类整理

2. 搭建纯净网络环境
   说明：配置静态住宅 IP + 链式代理
   方案：购买静态住宅 IP 服务，配置链式代理节点

3. 准备下一期视频素材
   说明：主讲人计划下一期分享网络环境搭建教程
   方案：整理链路代理配置步骤、准备录屏环境

4. 账号安全自查
   说明：检查当前 Cloud 账号使用习惯是否符合防封建议
   方案：对照雷区清单逐项检查

5. 收集支付方案实测数据
   说明：收集 Apple ID / Google Play / 信用卡的实际支付成功率和退款数据
   方案：在评论区留言收集，整理成对比表
```

**Step 7：用户确认 + 执行**

回复编号让 AI 执行：
- `"1 2 你来做"` → AI 创建防封指南文档 + 搭建网络环境
- `"全部你来做"` → AI 处理所有事项
- `"除了 4 其他都做"` → AI 处理 1、2、3、5

---

## 第五部分：踩坑全记录

### 踩坑 1：代理导致授权链接打不开

**表象**：浏览器显示 `ERR_PROXY_CONNECTION_FAILED`
**根因**：系统/浏览器配置了代理（如 `127.0.0.1:2023`），飞书国内域名被拦截
**解决**：
```bash
# 方案 A：关闭系统代理后授权
networksetup -setwebproxystate "Wi-Fi" off
networksetup -setsecurewebproxystate "Wi-Fi" off

# 方案 B：命令行加 no-proxy 标志
LARK_CLI_NO_PROXY=1 lark-cli auth login --no-wait --json --domain all
```
授权完成后恢复代理即可。

### 踩坑 2：user token 过期

**表象**：`lark-cli api GET ... --as user` 失败
**根因**：lark-cli 的 user token 有效期约 7 天，过期后只能使用 bot 身份
**解决**：
- 重新授权：`lark-cli auth login --domain all`
- 或切换 bot-only 模式：文档读取可用 bot，但日历/任务/私信等需要 user

### 踩坑 3：minutes API 权限未开通

**表象**：`minutes get` 返回 `App scope not enabled`
**根因**：飞书开放平台默认不开通妙记读取权限
**解决**：
1. [飞书开放平台](https://open.feishu.cn/app) → 你的应用 → 权限管理
2. 搜索 `minutes:minutes.basic:read` 并申请
3. 重新授权生效

### 踩坑 4：bot-only 只能读机器人有权限的文档

**表象**：`docs +fetch` 返回权限不足
**根因**：bot 身份只能访问应用被添加为成员的文档/群组
**解决**：
- 把机器人拉到文档所在的群里
- 或在文档设置里添加机器人为协作者
- 或切换 user-default 身份

### 踩坑 5：逐字稿导出需要额外 scope

**表象**：`vc +notes` 返回 `missing required scope(s): minutes:minutes:readonly`
**根因**：获取逐字稿需要比读取元数据更多的权限
**解决**：
```bash
lark-cli auth login --scope "minutes:minutes:readonly minutes:minutes.artifacts:read minutes:minutes.transcript:export" --no-wait --json --domain all
```
生成二维码 → 用户扫码授权 → `lark-cli auth login --device-code <code>`

---

## 第六部分：与乔帮主工作流的结合

### 场景 1：选题会后的内容生产

```
选题会（飞书妙记录音）
    ↓
/minutes <妙记链接>
    ↓
AI 提取：
  - "帮我搜一下竞品最新动态" → WebSearch 执行
  - "把这个选题整理成大纲" → 创建飞书文档
  - "约一下千问明天聊" → 查日历 → 创建日程
    ↓
15 分钟后，待办全部执行完毕
```

### 场景 2：学员咨询后的跟进

```
学员 1v1 咨询（飞书妙记录音）
    ↓
/minutes <妙记链接>
    ↓
AI 提取：
  - "把今天聊的经验整理到知识库" → 编辑 MEMORY.md
  - "给学员发一份资料" → 起草消息 → 复制到剪贴板
  - "下周提醒我跟进这个学员的进度" → 创建飞书任务
```

### 场景 3：团队周会的任务分配

```
团队周会（飞书妙记录音）
    ↓
/minutes <妙记链接>
    ↓
AI 提取每个人的行动项
    ↓
自动创建飞书任务并 @ 对应负责人
```

---

## 第七部分：进阶配置

### 7.1 设置 Wake Word

首次使用时会询问，也可以手动设置：

```
/minutes

> "设置 wake word 为'帮我'"
```

### 7.2 多身份切换

```bash
# 查看当前身份
lark-cli auth status

# 切换默认身份
lark-cli config default-as bot
lark-cli config default-as user
```

### 7.3 权限最小化原则

| 场景 | 推荐身份 | 原因 |
|------|---------|------|
| 读取公开文档 | bot | 安全，无需用户隐私权限 |
| 读取私人妙记 | user | bot 无法访问用户私人内容 |
| 创建日程/任务 | user | 需要操作用户的日历和任务 |
| 发送消息 | user | 需要以用户身份发送 |

---

## 附录：命令速查

| 命令 | 作用 |
|------|------|
| `/minutes <URL>` | 分析妙记/会议纪要，提取行动项 |
| `lark-cli auth login --domain all` | 飞书授权 |
| `lark-cli auth status` | 查看身份状态 |
| `lark-cli docs +fetch --doc <URL>` | 读取飞书文档 |
| `lark-cli minutes minutes get --params '{"minute_token":"xxx"}'` | 获取妙记元信息 |
| `lark-cli vc +notes --minute-tokens xxx` | 下载逐字稿 |

---

## 参考

- 项目地址：[github.com/zarazhangrui/lark-minutes-tasks](https://github.com/zarazhangrui/lark-minutes-tasks)
- Lark CLI：[github.com/larksuite/cli](https://github.com/larksuite/cli)
- 关联项目：[feishu-claude-code-bridge](https://github.com/zarazhangrui/feishu-claude-code-bridge)（飞书消息桥接）

---

## 验证结果

| 步骤 | 命令 | 身份 | 结果 |
|------|------|------|------|
| 安装 Skill | `curl -o ~/.claude/commands/minutes.md` | - | 169 行，✅ |
| lark-cli 配置 | `lark-cli config init` + `auth login` | user | ✅ |
| 读取会议纪要文档 | `docs +fetch --doc <ID> --as bot` | bot | 14504 字节，✅ |
| 获取妙记元数据 | `minutes minutes get --params ... --as user` | user | 标题/时长/owner，✅ |
| 下载逐字稿 | `vc +notes --minute-tokens <token> --as user` | user | 92 行 transcript.txt，✅ |
| 运行 `/minutes` | `/minutes <URL>` | - | 在 Claude Code 交互会话中执行 |

## 变更记录

| 日期 | 内容 |
|------|------|
| 2026-05-26 | 基于乔帮主实测经验创建：安装、配置、5 个踩坑全记录、完整行动项提取流程验证 |
