# 可信资源清单

## 核心概念源
1. **Louis-François Bouchard - Loop Engineering Explained**
   - URL: https://www.louisbouchard.ai/loop-engineering
   - 内容：范式演进（prompt→context→harness→loop）、核心组件、实际案例
   - 权威性：AI 领域知名博主，内容基于 Boris Cherny 和 Addy Osmani 的一手资料

2. **Data Science Dojo - Agentic Loops: From ReAct to Loop Engineering**
   - URL: https://datasciencedojo.com/blog/agentic-loops-explained-from-react-to-loop-engineering-2026-guide
   - 内容：10 种 agentic loop 类型详解、ReAct→OODA→Ralph Loop 演进
   - 权威性：技术教育机构，系统性整理

3. **Addy Osmani 的 Loop 组件分析**
   - 来源：Louis-François Bouchard 文章中引用
   - 内容：Automations / Worktrees / Skills / Plugins / Sub-agents / Memory 六大组件

## 一手引用
- **Boris Cherny**（Claude Code 负责人）："My job is to write loops."
- **Peter Steinberger**（OpenClaw 创始人）："You should be designing loops that prompt your agents."
- **Simon Willison**：2025年9月就开始写 agentic loop 设计

## 工具链参考
- Claude Code `/goal` 命令：原生支持 loop 目标设定
- CLAUDE.md：持久化知识层，每个新 session 自动读取
- Hermes Agent cronjob：定时触发 loop 的基础设施
- AiToEarn MCP：内容分发的发布能力

## 社区/论坛
- r/myclaw (Reddit) — AI agent 实践社区
- Anthropic 官方文档 — Claude Code 最佳实践
- X/Twitter #loopengineering 标签
