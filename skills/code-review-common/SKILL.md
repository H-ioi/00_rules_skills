---
name: code-review-common
description: 前端代码双阶段审查：单文件防过度抽象，跨文件防重复与架构漂移，按 CHK 规则判定 Critical/Warning。用于代码评审、PR review、代码校验、质量检查，或用户要求按检查项打级时。
---

# 代码审查

对当前改动做双阶段审查。细则在 `reference/`，按需阅读，不要一次读完。

## 阶段

1. **Phase 1 单文件**：防过度抽象、错误分层、错误吞掉、体积与命名。检查项见 [reference/checks.md](reference/checks.md)。
2. **Phase 2 跨文件**：全项目 grep，找重复实现、已有 utils 仍重写、架构漂移、死代码。流程见 [reference/phase2-audit.md](reference/phase2-audit.md)。
3. **utils 层**：审查 `utils/` 时做 [reference/utils-layer-audit.md](reference/utils-layer-audit.md) 的 Step U。
4. **诊断信号**：不要只套 CHK 表。主动按 [reference/diagnostic-categories.md](reference/diagnostic-categories.md) 搜结构、错误处理、契约、安全。
5. **反事实验证**：每个问题候选用 [reference/counterfactual.md](reference/counterfactual.md) 过滤；不成立则不输出。
6. **回归矩阵**：改本 Skill 的判定后，用 [reference/regression-cases.md](reference/regression-cases.md) 抽查稳定性。

禁止只对 diff 跑 Phase 1 就标 Pass。

## 定级

- **Critical**：必须修才建议合并。例如反向依赖、页面裸拼 URL、已有 utils 仍本地重写、新增零引用文件、核心流程错误不可区分。
- **Warning**：应修或给出明确不修理由。
- **Pass**：命中检查但按规则允许（如单一完整业务动作超过 33 行）。

同一问题只报一次，写清 CHK 编号、路径、问题和修复建议。

## 输出

```markdown
## Findings — Phase 1
### Critical — `path` — CHK-xxx — 问题 — 修复建议
### Warning — ...

## Findings — Phase 2
### Critical — `path` — CHK-xxx — 问题 — 修复建议
### Warning — ...
### 迁移 backlog（存量问题，非本次引入）
```

Phase 1 或 Phase 2 任一 Critical 未修复 → 不建议合并。

## 边界

- 不把「风格不喜欢」当成问题。
- 不因机械行数否定完整顺序函数。
- 基础设施模块内的平台 API 私有别名，不按薄包装/单处 utils 误杀。
- 以当前仓库实际目录和约定为准，不套用其他仓库的目录细节。
