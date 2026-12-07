# Phase 2 — 跨文件项目审计

> 主 Skill：[../SKILL.md](../SKILL.md) Phase 2 细则。
> 诊断信号：[diagnostic-categories.md](diagnostic-categories.md)。

**职责：** 发现 Phase 1 **故意放过**的问题：跨文件重复、该抽未抽、已有 utils 仍重写、架构漂移、死代码。

**范围：** 本节只写**可迁移的审核规则与扫描方法**，不写具体仓库路径、文件名、函数名清单。

---

## 与 Phase 1 的关系

| 维度 | Phase 1 | Phase 2 |
| --- | --- | --- |
| 扫描范围 | 变更文件 / 单文件 | 全项目 grep + 消费者链 |
| 主要目标 | 防过度抽象 | 防技术债累积 |
| 长函数 | 150 行可 Pass | 不评函数行数 |
| 长文件 | 不评 | 800+ Warning，1100+ Critical |
| 单处 utils | Critical 内联 | 2 处 Warning，**3 处必须抽** |
| 已有 utils | 不查 | **本地重写 → Critical** |

---

## 双向核对流程（全局 review 必做）

```text
代码 → Skill（正向）
  1. Step 0：建立 utils/composables export inventory
  2. 按业务域跑通用 grep（见下）
  3. 对命中项按 CHK-xxx 定级，输出 Findings

Skill → 代码（反向）
  4. 每条 Critical/Warning 须能对应 CHK-xxx + 可重复扫描步骤
  5. 若仅肉眼可发现 → 补规则或扫描方法（仍保持通用表述）
  6. 若规则存在但未执行 → 标「流程缺口」
```

**禁止：** 仅对 diff 跑 Phase 1 就标 Pass。

---

## 执行清单（通用扫描步骤）

### Step 0 — export inventory（先于判局部函数）

1. 列出 `utils/`、`composables/` 的 **export** 符号。
2. 在 pages/views/api 中搜索**同名或同语义**的本地 `function` / `const`。
3. 命中 → **CHK-DUP-04**（已有 export 仍本地重写）。

### Step 1 — 跨文件重复

1. 对**当前业务域**提取关键词（状态名、域动词、normalize 前缀）。
2. 全项目搜索同名 function / 相似函数体（≥2 文件 Warning，≥3 文件 Critical）。
3. 在 `api/modules/` 间搜索重复 private helper 名 → **CHK-DUP-02**。

### Step 2 — 架构与上下文

1. 搜索 `@deprecated` 标记路径的实际 import 数 → **CHK-ARCH-01**。
2. 若项目约定 store/composable 唯一入口，对比 bypass 直引数 → **CHK-ARCH-02**。
3. 搜索 `provide(` / `inject(`；统计 provide 对象 **return key 数** 与 inject 消费者数 → **CHK-CTX-01**。
4. 搜索相同 `watch(` + 副作用 reload 模式跨页出现次数 → **CHK-DUP-03**。

### Step 3 — i18n 与硬编码

1. 搜索业务分支中的**自然语言字面量**（`.includes('…')`、`=== '中文'`、硬编码选项文案）→ **CHK-I18N-01**。
2. 搜索实体 ID → 文案/行为映射、`if (id === '…')` 补丁 → **CHK-DIAG-05**。

### Step 4 — 体积与死代码

1. 统计 pages/views 下 `.vue` / 页面 composable `.ts` 行数 → **CHK-PAGE-01**。
2. 对 `components/`、`composables/`、`pages/**/components/` 逐文件查 import 数 → **CHK-DEAD-01**。

### Step 5 — 质量门禁

```bash
npm run lint
npm run type-check
npm run test:run   # 若已配置
```

若 lint 配置 `--max-warnings 0`，warnings 与 errors 同级 → **CHK-QG-02**。

### Step U — utils 层（必做）

见 [utils-layer-audit.md](utils-layer-audit.md)：export 消费者域、mapper 别名、upload null、env/URL、crypto 缓存、deprecated barrel。

---

## CHK-DUP-01 跨文件重复逻辑

| 检查 | 同一业务规则（函数体相似或同名）是否出现在 ≥2 个文件？ |
| --- | --- |
| 2 处 | **Warning** — 禁止在第 3 处再复制 |
| ≥3 处 | **Critical** — 抽到 domain utils / api normalize / composable（≥2 页稳定复用） |

业务判断须优先 **status code / enum / 后端字段**，禁止依赖展示文案。

---

## CHK-DUP-04 已有 utils 仍本地重写（Critical）

| 检查 | `utils/` 或 `composables/` 已有同名/同义 **export**，消费方是否仍写本地实现？ |
| --- | --- |
| YES | **Critical** — 删本地实现，改 import |
| NO | Pass |

**流程要点：** 必须先 Step 0 inventory；仅 grep 函数名易漏「已有 export 未用」。

---

## CHK-DUP-02 API 模块重复 private helper

| 检查 | 同名 private normalize/coerce 函数是否在多个 `api/modules/*.ts` 重复？ |
| --- | --- |
| YES | **Warning** — 合并到共享 payload/normalize 模块 |
| NO | Pass |

---

## CHK-DUP-03 重复 side-effect 模式

| 检查 | 相同 `watch`/`useEffect` + fetch/reload 模式是否 ≥2 页？ |
| --- | --- |
| 2 处 | **Warning** |
| ≥3 处 | **Critical** — 抽 composable（参数化 reload 回调） |

**注意：** watch 触发 fetch 是合法 side-effect；此处评**复制粘贴**，不适用 CHK-DATA-02。

---

## CHK-ARCH-01 废弃路径仍被引用

| 检查 | 是否 import 带 `@deprecated` 的路径？ |
| --- | --- |
| 本次 PR 新增 | **Critical** |
| 存量 | **Warning** — 进迁移 backlog |

---

## CHK-ARCH-02 双入口漂移

| 检查 | 同一数据源是否既有 composable 包装又有 store/模块直引？ |
| --- | --- |
| 项目已规定唯一入口且 bypass | **Warning**（核心域可升 Critical） |
| 无入口约定 | **Warning** — 建议在项目约定里写死入口 |

---

## CHK-PAGE-01 页面文件体积

| 行数 | 等级 |
| --- | --- |
| ≤800 | Pass |
| 801–1100 | **Warning** — 评估平铺合并 vs 按域拆文件 |
| >1100 | **Critical** — 须有拆分方案 |

评**文件编排**，不否定 Phase 1 允许的长而顺序函数。

---

## CHK-PAGE-02 页面局部组件

| 检查 | `pages/**/components/*` 仅 1 个父页面使用，且父文件仍 >800 行？ |
| --- | --- |
| YES | **Warning** — 评估回内联或按域重组 |
| NO | Pass |

---

## CHK-CTX-01 provide/inject 上帝上下文

| 检查 | 判定 |
| --- | --- |
| provide 对象 ≤12 key 且 ≤3 个 inject 消费者 | Pass |
| 13–20 key 或 4 个 inject 消费者 | Warning |
| >20 key 或 ≥5 个 inject 消费者 | **Critical** |

**检测：** 数 composable/setup 的 `return {` 属性个数，非仅数 `provide(` 语句。

---

## CHK-I18N-01 展示文案参与业务分支

| 检查 | 是否用自然语言字面量、硬编码选项文案做业务判断？ |
| --- | --- |
| YES | **Critical** — 改用 status code / enum / i18n key |
| NO | Pass |

---

## CHK-DIAG-05 业务 ID / 文案硬编码

| 检查 | 是否存在实体 ID → 文案/行为的硬编码映射且非配置/后端返回？ |
| --- | --- |
| YES | **Warning** |
| 影响多租户/多语言核心流程 | **Critical** |

---

## CHK-DEAD-01 无引用文件

| 检查 | `components/`、`composables/`、`pages/**/components/` 下文件是否零 import？ |
| --- | --- |
| YES | **Warning** |
| 本次 PR 新增且零引用 | **Critical** |

---

## CHK-ERR-01 同域错误契约分裂

| 检查 | 同一业务域内是否混用 throw / 本地 error state / UI toast / store 静默吞错？ |
| --- | --- |
| YES | **Warning**（用户可见核心流程 → **Critical**） |

契约应由项目约定定义。

---

## CHK-QG-02 lint warnings 上限

| 检查 | 项目 eslint 配置 `--max-warnings 0` 且 warnings > 0？ |
| --- | --- |
| YES | **Critical** |
| NO | Pass |

须实际执行 lint，不能仅用 type-check 代替。

---

## CHK-LOG-02 非 logger 的 console

| 检查 | 业务 composable/页面内 `console.warn`/`log` 无项目 logger？ |
| --- | --- |
| YES | **Warning** |
| 基础设施层 decrypt/parse 失败 `console.error` | Pass |

---

## CHK-FN-06/07 与 Phase 2 的边界

基础设施/crypto 模块内 **private**、同文件 ≥2 次调用的平台 API 别名 → **CHK-FN-07 Pass**。

**禁止**因 Phase 2 grep 命中 `return platformApi.xxx(` 就建议抽公共 utils 或内联（归属 Phase 1 判定）。

---

## Phase 2 输出片段

```markdown
## Findings — Phase 2
### Critical — `path` — CHK-xxx — 问题 — 修复建议
### Warning — ...
### 迁移 backlog（存量 deprecated 等）
### Skill 反向缺口（须补通用规则项）
```

**Block：** Phase 1 或 Phase 2 任一 Critical 未修复 → 不建议合并。
