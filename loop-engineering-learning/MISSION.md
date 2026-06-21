# 学习任务：Loop Engineering

## 为什么要学
- 2026年 AI agent 设计的核心范式转变：从"人给 AI 下指令"变成"设计下指令的机制"
- 已有 Hermes Agent + Claude Code + AiToEarn MCP 的基础设施，但各环节断裂，需要系统化串联
- 目标是把日常重复工作（内容分发、内容生产、代码维护）设计成自动 loop

## 学了之后用在哪里
1. **P1 内容分发 loop**（优先）：草稿完成 → 自动适配 4 平台格式 → 发布到公众号/小红书/抖音/视频号
2. **P2 内容生产 loop**：RSSHub 热点 → 自动选题 → 生成文案+配图+视频 → 草稿等审核
3. **P3 代码维护 loop**：CI 失败/issue → Claude Code 自动修复 → 跑测试 → 创建 PR

## 已知基础
- 熟悉 Hermes Agent 多 profile 协作、cron job、delegate_task
- 熟悉 Claude Code CLI，已有 CLAUDE.md 项目规范
- 日常使用 Agnes AI 生成配图/视频
- AiToEarn MCP 已对接多平台发布能力

## 交互模型
- 低风险任务全自动（热点推送、依赖更新）
- 高风险任务半自动（代码修复 PR、内容首发）
