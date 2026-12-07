# Cursor 用户级 Rules / Skills

本仓库是用户级 Cursor 配置的源。编辑这里，再安装到本机：

- Rules → `%USERPROFILE%\.cursor\rules\`
- Skills → `%USERPROFILE%\.cursor\skills\`

原稿已移到 [`archive/`](archive/)，不再作为生效配置。

## 分层

| 类型 | 何时生效 | 路径 |
| --- | --- | --- |
| Rule | 所有对话 `alwaysApply` | [`rules/global.mdc`](rules/global.mdc) |
| Skill | 按 `description` 匹配，需要时加载 | [`skills/<name>/SKILL.md`](skills/) |

只有一份 alwaysApply 规则。Skill 正文互不引用、不互相抄细则。全局 rule 只规定**何时加载**哪份 Skill，不把 Skill 内容再写一遍。

全局立场：目标 / 根因优先，不以最小 diff 为默认目标。编码约定只约束「禁止顺手夹带」，不把最短 diff 当成目标。

## 映射

| 归档原稿 | 整理后 |
| --- | --- |
| `archive/全局 AI 工作规则.md` | `rules/global.mdc` |
| `archive/全局编码规则.md` | `skills/coding-guide/` |
| `archive/全领域专家任务工作流.md` | `skills/expert-task/` |
| `archive/审查与验证.md` | `skills/evidence-review/` |
| `archive/代码清理优化.md` | `skills/cleanup-code/` |
| `archive/PC架构校验.md` | `skills/uni-review-web/` |
| `archive/Mobile架构校验.md` | `skills/uni-review-mobile/` |
| 本机已有 `code-review-common/reference/` | `skills/code-review-common/`（补了 `SKILL.md`） |

本机另外还有 `frontend-design`、`critique`，不属于本仓库，安装时不要覆盖。

## 全局 rule 规定的加载时机

| 场景 | 必须加载 |
| --- | --- |
| 写代码、改代码、实现功能 | `coding-guide` |
| 需求分析、调研、方案论证 | `expert-task`、`evidence-review` |
| 清理、优化、整理 | `cleanup-code`、`evidence-review` |

`uni-review-web` / `uni-review-mobile` / `code-review-common` 仍靠各自 `description` 匹配，不在全局表里强制。

## 安装

在 PowerShell 中（覆盖本仓库管理的 rule/skills，保留 `frontend-design` 与 `critique`）：

```powershell
Copy-Item -Force "d:\01_code\00_rules_skills\rules\global.mdc" "$env:USERPROFILE\.cursor\rules\global.mdc"
$names = @('coding-guide','expert-task','evidence-review','cleanup-code','uni-review-web','uni-review-mobile','code-review-common')
foreach ($n in $names) {
  $dest = "$env:USERPROFILE\.cursor\skills\$n"
  New-Item -ItemType Directory -Force -Path $dest | Out-Null
  Copy-Item -Recurse -Force "d:\01_code\00_rules_skills\skills\$n\*" $dest
}
```
