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

只有一份 alwaysApply 规则。Rule 与各 Skill **互不引用**：各自写全自己的内容，靠 `description` 被发现，正文里不写「去看某某 Skill / Rule」。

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

## 文件一览（彼此独立）

| 何时会被用到 | 文件 |
| --- | --- |
| 所有对话 | `rules/global.mdc` |
| 复杂 / 模糊 / 多方案 / 高风险 | `skills/expert-task/` |
| 写或改 TS / Vue / React | `skills/coding-guide/` |
| 核验结论、验收、重要判断 | `skills/evidence-review/` |
| 清理死代码 / 补注释 | `skills/cleanup-code/` |
| admin-web / uni-ui-lib | `skills/uni-review-web/` |
| customer-mobile / uni-app | `skills/uni-review-mobile/` |
| 代码评审 / Critical 判定 | `skills/code-review-common/` |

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
