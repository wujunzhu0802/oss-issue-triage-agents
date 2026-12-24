# 开源社区 Issue 智能分诊多智能体系统

> **一句话功能描述：** 面向开源社区的 Issue 智能分诊系统，自动识别问题类型、核查复现证据、匹配标签与负责人、识别安全风险，并生成经人工确认后使用的回复草稿。

## 项目简介

本项目选题为综合智能体案例库中的「开源社区贡献与 Issue 分诊」。系统由 **5 个子 Agent + 1 套编排底座** 组成，面向 GitHub Issue 的只读分诊场景，帮助维护者减少重复分类、证据追问和负责人匹配工作。

系统坚持三条边界：

1. **只读默认**：不自动关闭 Issue、不自动打标签、不自动指派、不自动评论。
2. **安全优先**：所有 Issue 并行经过安全风险扫描，命中后进入人工升级通道。
3. **人工确认**：标签、负责人和回复内容只生成建议草稿，由维护者确认后执行。

## 5 人团队分工

| 成员 | 子 Agent | 主要职责 | 专属 Skill |
|---|---|---|---|
| 组长 | Issue 类型识别 Agent | 判断 bug / feature / question / security，并驱动编排底座 | `issue-type-classifier` |
| 成员 A | 复现证据核查 Agent | 检查重现步骤、日志、环境、最小复现等证据完整性 | `repro-evidence-checker` |
| 成员 B | 模块与负责人匹配 Agent | 根据代码模块、标签体系和维护者映射推荐负责人 | `module-owner-matcher` |
| 成员 C | 安全风险与升级 Agent | 独立扫描安全信号，命中后生成私密升级建议 | `security-escalation-guard` |
| 成员 D | 回复草稿 Agent | 汇总分诊结果，生成不含过度承诺的回复草稿 | `reply-draft-composer` |

组长另外负责 3 个底座 Skill：`orchestration-router`、`delegation-contract-validator`、`audit-trace-logger`。

详细设计见 [团队与 Skill 设计](docs/TEAM_PLAN.md) 和 [系统架构](docs/ARCHITECTURE.md)。

## 核心能力

- Issue 类型分类与低置信度人工兜底
- 复现证据完整性检查与追问清单
- 模块、标签、负责人映射
- 安全风险零漏报导向的独立扫描
- 带引用与证据编号的回复草稿
- 全链路委托契约校验与审计日志

## 仓库状态

当前为项目启动阶段，已完成选题、仓库初始化、5 人 Agent 分工和 Skill 设计。后续按 `docs/TEAM_PLAN.md` 拆分实现任务。
