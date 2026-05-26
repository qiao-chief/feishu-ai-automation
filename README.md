# 飞书 AI 自动化实战指南

> 基于乔帮主实测经验整理。从飞书妙记到 AI 自动执行，完整踩坑记录与配置手册。

## 内容导航

| 文档 | 内容 | 适用场景 |
|------|------|----------|
| [飞书会议自动化实战课](docs/飞书会议自动化-lark-minutes-tasks实战课.md) | 完整教程：安装、配置、5 个踩坑全记录、工作流结合 | 快速上手 |
| [lark-minutes-tasks 研究笔记](docs/lark-minutes-tasks-研究笔记.md) | 项目架构、7 种执行类型、Wake Word 机制 | 深度理解 |
| [feishu-claude-code-bridge 研究笔记](docs/feishu-claude-code-bridge-研究笔记.md) | 飞书桥接架构、流式卡片、多工作区 | 进阶部署 |

## 核心项目

- [lark-minutes-tasks](https://github.com/zarazhangrui/lark-minutes-tasks) — 飞书妙记 → 行动项 → 自动执行
- [feishu-claude-code-bridge](https://github.com/zarazhangrui/feishu-claude-code-bridge) — 飞书 ↔ 本地 Claude Code CLI 桥梁
- [lark-cli](https://github.com/larksuite/cli) — 官方飞书 CLI 工具

## 验证状态

| 组件 | 状态 |
|------|------|
| lark-cli 安装配置 | ✅ |
| 会议纪要文档读取（bot 身份） | ✅ |
| 妙记元数据获取（user 身份） | ✅ |
| 逐字稿下载（user 身份） | ✅ |
| `/minutes` Skill 全流程 | ✅ |

## 作者

[乔帮主](https://github.com/qiao-chief)
