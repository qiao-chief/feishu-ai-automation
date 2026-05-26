# lark-minutes-tasks 研究笔记

> 来源：GitHub 主动研究（zarazhangrui/lark-minutes-tasks）
> 研究日期：2026-05-26
> 类型：Claude Code Skill（单文件命令定义）

## 一句话定位

飞书妙记 → AI 执行 Agent：读取会议逐字稿，提取行动项，**直接替用户执行**（不是生成 to-do，是 to-done）。

## 核心能力

| 能力 | 说明 |
|------|------|
| **妙记解析** | 支持妙记 URL（`/minutes/`）和会议纪要文档 URL（`/docx/`、`/wiki/`）两种输入 |
| **Wake Word 指令捕获** | 开会时说触发词（如"帮我""Hey assistant"），会后 Agent 自动从逐字稿中打捞指令，置顶为最高优先级 |
| **行动项穷尽提取** | 明确说出来的 + 隐含待办，全部提取，宁可多列不要遗漏 |
| **七种执行类型** | 发消息、约会议、写文档、查信息、试用产品、创建任务、读文档 |
| **执行前确认** | 先展示完整行动计划，用户说"做吧"再动手 |
| **编号快捷交互** | "1 3 5 你来做"、"除了 6 其他都做"——不用打完整句子 |

## Wake Word 机制（独特设计）

```
开会时 → 说出 wake word + 指令
         ↓
会后 Agent 扫描逐字稿
         ↓
只扫描用户本人发言，不扫其他人
         ↓
wake word 后面的内容提取为最高优先级行动项
         ↓
HTML 界面中置顶显示，预设状态"交给 Agent"
```

**示例：**
- "帮我，约一下小王下周聊" → 提取：约小王下周聊（类型：约会议）
- "帮我，把这个方案整理成文档发给老板" → 提取：整理方案文档发给老板（类型：写文档+发消息）
- 产品讨论中偶然提到 wake word → 用常识判断跳过

## 执行流程（六步）

```
Step 1: 解析输入 + onboarding（首次使用时获取用户姓名、设置 wake word）
   ↓
Step 2: 获取妙记元信息（标题、时长、参会人）
   ↓
Step 3: 获取逐字稿和 AI 产物（lark-cli vc +notes）
   ↓
Step 4: 深度分析逐字稿
   ├── 0. Wake word 扫描（最高优先级）
   └── 1. 行动项提取（七种类型分类）
   ↓
Step 5: 展示编号列表，等待用户指令
   ↓
Step 6: 逐条执行，每完成一件报告结果
```

## 依赖与前提

| 依赖 | 安装命令 | 说明 |
|------|----------|------|
| Lark CLI | `npm install -g @larksuite/cli` | 飞书官方 CLI 工具 |
| 配置初始化 | `lark-cli config init` | 设置默认租户等 |
| 用户授权 | `lark-cli auth login --domain all` | 获取 API 调用权限 |

## 支持的行动类型与执行方案

| 类型 | 识别信号 | 执行方案 |
|------|----------|----------|
| 发消息/转发 | "把这个发给XX""告诉XX" | 起草消息 → pbcopy 复制到剪贴板 → 用户一键粘贴发送 |
| 约会议 | "约个时间""下周聊""follow up" | `lark-cli calendar +suggestion` 查空闲 → `+create` 创建日程 |
| 写文档 | "整理一下""写个文档" | `lark-cli docs +create` 创建飞书文档 |
| 查信息/调研 | "看一下""了解一下""调研" | WebSearch / WebFetch 或 `lark-cli docs +search` |
| 试用产品 | "试一下""体验一下" | 找到产品链接/安装方式，发给用户 |
| 创建任务 | "安排一下""分配给XX" | `lark-cli task` 创建飞书待办 |
| 读文档/review | "看一下这个文档""review 一下" | `lark-cli docs +search` → `+fetch` → 摘要 |

## 技术栈

- **Skill 形式**：单文件 `minutes.md`，放入 `~/.claude/commands/` 即可使用
- **调用方式**：`/minutes <妙记URL>` 或 `/minutes <会议纪要文档URL>`
- **核心工具**：`lark-cli`（飞书官方 CLI）—— `minutes get`、`vc +notes`、`docs +create/search/fetch`、`calendar +suggestion/+create`、`task`、`contact +search-user`
- **记忆存储**：Claude Code memory（用户姓名、wake word 配置）

## 与飞书 CLI 能力的关系

lark-minutes-tasks 是**飞书 CLI 的高级应用层**，它依赖的底层能力：

```
lark-minutes-tasks (Skill 层)
    ├── lark-cli minutes get          → 妙记元信息
    ├── lark-cli vc +notes            → 逐字稿下载
    ├── lark-cli docs +create/search  → 文档操作
    ├── lark-cli calendar +suggestion → 日程查询
    ├── lark-cli calendar +create     → 日程创建
    ├── lark-cli task                 → 任务管理
    ├── lark-cli contact +search-user → 找人
    └── WebSearch / WebFetch          → 外部信息
```

这意味着：如果乔帮主已经安装了 lark-cli，这个 Skill 可以直接使用。

## 与乔帮主课程的关联

| 关联点 | 价值 |
|--------|------|
| **会议自动化** | 乔帮主有大量线上会议（学员咨询、合作伙伴沟通），妙记 → 行动项 → 自动执行，节省会后整理时间 |
| **内容生产触发** | 会议中灵光一闪的想法通过 wake word 捕获，会后自动变成草稿/文档/任务 |
| **飞书生态深度** | 展示飞书 CLI 不仅可桥接 Claude Code，还能做会议自动化、文档管理、日程协调——是"飞书 as AI 工作台"的完整图景 |
| **课程素材** | Zara 作为 ByteDance AI 产品，其内部工作流（飞书 + AI Agent）对乔帮主课程中"AI 工作台"概念是极佳的参考案例 |

## 踩坑预判

1. **lark-cli 与 lark-channel-bridge 是两套工具**：
   - `lark-channel-bridge` = 飞书消息 ↔ Claude Code CLI 桥梁（npm 包，独立进程）
   - `lark-cli` = 飞书官方 CLI（`@larksuite/cli`，用于调用飞书开放平台 API）
   - lark-minutes-tasks 依赖后者，不是前者

2. **lark-cli 需要单独安装和授权**：
   - 安装：`npm install -g @larksuite/cli`
   - 国内网络可能需换 npm 源或代理

3. **权限问题**：
   - `lark-cli auth login` 需要飞书账号有对应应用的权限
   - 妙记读取权限取决于当前用户在飞书内的权限（只能读自己有权限的妙记）

4. **逐字稿语言**：
   - 妙记 AI 生成的逐字稿质量直接影响行动项提取准确率
   - 中英文混合会议可能识别不够精确

## 参考链接

- GitHub：[github.com/zarazhangrui/lark-minutes-tasks](https://github.com/zarazhangrui/lark-minutes-tasks)
- Lark CLI：[github.com/larksuite/cli](https://github.com/larksuite/cli)
- 关联项目：[[feishu-claude-code-bridge-研究笔记.md]]（飞书消息桥接）
