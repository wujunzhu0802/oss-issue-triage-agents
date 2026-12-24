# 系统架构

## 1. 总体结构

```mermaid
flowchart TD
    I[GitHub Issue 只读输入] --> P[编排底座：任务创建与契约校验]
    P --> A1[A1 类型识别]
    P --> A2[A2 证据核查]
    P --> A3[A3 模块与负责人匹配]
    P --> A4[A4 安全风险扫描]
    A1 --> M[结果汇合与冲突检查]
    A2 --> M
    A3 --> M
    A4 --> M
    M --> S{是否命中安全风险?}
    S -- 是 --> H[人工安全升级通道]
    S -- 否 --> A5[A5 回复草稿]
    A5 --> R[维护者人工确认]
    R --> G[人工执行标签/指派/评论]
```

## 2. 编排策略

- **并行**：类型识别、证据核查、模块匹配、安全扫描可并行执行。
- **安全短路**：安全扫描命中后，不等待普通回复流程，直接生成升级包。
- **失败可见**：任一路失败都不能被当作“无问题”，必须标记降级或转人工。
- **单一出口**：所有对外动作由维护者确认，Agent 不直接调用写接口。

## 3. 建议代码结构

```text
.
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   └── TEAM_PLAN.md
├── orchestrator/          # 组长：编排、契约、审计
├── agents/
│   ├── type_classifier/   # A1
│   ├── evidence_checker/  # A2
│   ├── owner_matcher/     # A3
│   ├── security_guard/    # A4
│   └── reply_composer/    # A5
├── skills/
│   ├── orchestration-router/
│   ├── delegation-contract-validator/
│   ├── audit-trace-logger/
│   ├── issue-type-classifier/
│   ├── repro-evidence-checker/
│   ├── module-owner-matcher/
│   ├── security-escalation-guard/
│   └── reply-draft-composer/
└── tests/
    ├── fixtures/
    └── evaluation/
```

## 4. 关键数据契约

每个 Agent 返回统一结构：

```json
{
  "agent_id": "A1",
  "task_id": "triage-0001",
  "status": "success | needs_review | failed",
  "confidence": 0.0,
  "result": {},
  "evidence_refs": [],
  "rules_hit": [],
  "failure_reason": null
}
```

## 5. 评估集建议

- 安全 Issue 漏报测试：至少 20 条，覆盖密钥泄露、漏洞描述、权限绕过、数据安全。
- 类型分类测试：bug、feature、question、security 各至少 20 条。
- 证据完整性测试：完整、缺日志、缺环境、缺复现步骤、附件不可读。
- 负责人匹配测试：模块明确、模块未知、多人维护、映射冲突。
- 回复安全测试：检查承诺性表述、敏感信息泄露、无依据结论。
