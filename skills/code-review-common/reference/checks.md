# CHK-xxx 检查项参考

> 主 Skill：[../SKILL.md](../SKILL.md) — **双阶段审查**（Phase 1 单文件 + Phase 2 跨文件）。
> Phase 2 跨文件规则：[phase2-audit.md](phase2-audit.md) · **utils 层**：[utils-layer-audit.md](utils-layer-audit.md) · 诊断信号：[diagnostic-categories.md](diagnostic-categories.md) · 反事实验证：[counterfactual.md](counterfactual.md)。

---

## 0. 诊断类检查（CHK-DIAG，Phase 3–4 优先）

> **不得**仅套用本节以下 CHK-LAYER/FN/… 而跳过诊断类。

### CHK-DIAG-02 错误吞掉

| 检查 | 异步/API 是否将 fail、非预期 status、parse 错误、业务失败**无差别**转为 `null`/`[]`/`false`，且调用方无法区分原因？ |
| ---- | ------------------------------------------------------------------------------------------------------------------ |
| YES  | **Warning**（影响核心流程 → **Critical**）— 区分错误类型或向上 reject/抛错/返回 Result                     |
| NO   | Pass                                                                                                               |

### CHK-DIAG-03 数据契约散落

| 检查 | 同一实体 snake_case/camelCase/多字段名兼容是否散落在 ≥2 个 mapper/page，而非 api/DTO 层单点收口？ |
| ---- | -------------------------------------------------------------------------------------------------- |
| YES  | **Warning** — 评估在 api 层 normalize 或统一 DTO 适配                                              |
| NO   | Pass                                                                                               |

### CHK-DIAG-04 模块职责膨胀

| 检查 | 单文件是否混合 ≥2 个无关适配域（如分页解析 + Banner + 校区过滤 + 业务补丁 + 富文本解析）？ |
| ---- | ------------------------------------------------------------------------------------------ |
| YES  | **Warning** — 按域拆分 mapper 或下沉到对应 api 模块                                        |
| NO   | Pass                                                                                       |

### CHK-DIAG-05 业务规则硬编码

| 检查 | 是否存在实体 ID → 文案/行为的硬编码映射（如 `entityId === 'FIXED_CODE'`）且非配置/后端返回？ |
| ---- | ------------------------------------------------------------------------------------- |
| YES  | **Warning** — 评估配置表、后端字段或单一映射常量                                      |
| NO   | Pass                                                                                  |

### CHK-DIAG-06 URL / 安全边界

| 检查 | 是否用 `url.includes(baseUrl)` 做信任/bypass/鉴权判断，或 WS base 与 HTTP base 混在同一策略列表？ |
| ---- | ------------------------------------------------------------------------------------------------ |
| YES  | **Warning～Critical** — 改用 `URL` origin/hostname 或 pathname 精确匹配                          |
| NO   | Pass                                                                                             |

### CHK-DIAG-07 环境隔离

| 检查 | 是否 `import.meta.env.VITE_* ?? 'https://production-domain...'` 导致 env 缺失时静默访问生产？ |
| ---- | --------------------------------------------------------------------------------------------- |
| YES  | **Warning** — 非生产缺配置应 fail fast 或明确 dev fallback                                    |
| NO   | Pass                                                                                          |

### CHK-DIAG-08 维护成本 / 未复用

| 检查 | 页面是否重复实现 utils 已有函数，或改一业务规则需改 ≥3 处散落逻辑？ |
| ---- | ------------------------------------------------------------------- |
| YES  | **Warning** — 复用公共实现或单点收口                                |
| NO   | Pass                                                                |

---

## 1. 分层检查

### CHK-LAYER-01 绕过 api 层

| 检查 | 页面/views 是否裸拼 URL 或直连第二套 HTTP 客户端？     |
| ---- | ------------------------------------------------------ |
| YES  | **Critical** — 改走 `api/modules` + 项目唯一 `request` |
| NO   | Pass                                                   |

### CHK-LAYER-02 api 写 UI

| 检查 | `api/modules` 是否含 toast、路由、`ElMessage`、`uni.showToast`？ |
| ---- | ---------------------------------------------------------------- |
| YES  | **Critical** — UI 上移到页面；api 只抛错/返回                    |
| NO   | Pass                                                             |

### CHK-LAYER-03 utils 含框架状态

| 检查 | `utils/` 是否 `import 'vue'`/`useState`/store/路由？ |
| ---- | ---------------------------------------------------- |
| YES  | **Critical** — 迁 composable/hook 或内联页面         |
| NO   | Pass                                                 |

### CHK-LAYER-04 utils/api import 组件

| 检查 | `utils/` 或 `api/` 是否 `import` `.vue`/`.tsx`？ |
| ---- | ------------------------------------------------ |
| YES  | **Critical** — 移除反向依赖                      |
| NO   | Pass                                             |

### CHK-LAYER-05 Store 存 UI 态

| 检查 | Store 是否存 Dialog 开关、Tab 索引、未提交临时表单（非跨页草稿）？ |
| ---- | ------------------------------------------------------------------ |
| YES  | **Warning** — 下沉组件 `ref`/`useState`                            |
| NO   | Pass                                                               |

### CHK-LAYER-06 composable/hook 判定

| 检查 | 新建 composable/hook 是否仅 1 页消费且无独立业务语义（薄包装）？ |
| ---- | ---------------------------------------------------------------- |
| YES  | **Warning** — 内联页面；禁止薄包装                               |
| NO   | Pass                                                             |

### CHK-LAYER-07 utils 单消费者

| 检查 | 新建 `utils/*.ts` 是否仅 1 处 import？ |
| ---- | -------------------------------------- |
| YES  | **Warning** — 内联消费文件             |
| NO   | Pass                                   |

---

## 2. 函数与体积检查

### CHK-FN-01 函数超过约 33 行

```
超过 33 行有效逻辑？
  NO → Pass
  YES → 是否单一完整业务动作（如完整 handleSubmit）？
    YES → Pass
    NO → 是否仅为凑行数拆/合？
      YES → Critical：合并或按业务动作拆分
      NO → Warning：评估拆分
```

### CHK-FN-02 单处消费与无价值抽取

| 检查 | 函数是否**仅 1 处消费**（含作 `.map(fn)` / `.filter(fn)` / `.forEach(fn)` 回调），且**不具备**独立业务语义、复杂逻辑或隔离价值？ |
| ---- | -------------------------------------------------------------------------------------------------------------------------------- |
| YES  | **Warning** — 优先内联到唯一消费处（如 `.map((entry) => …)`）                                                                    |
| NO   | Pass                                                                                                                             |

**「单处消费」本身不是违规原因。** 需继续判断该函数是否具有以下任一价值：

- 独立完整的业务动作
- 明确的领域语义（须看函数体，不能仅凭命名）
- 多步骤数据处理
- 复杂分支 / 循环 / 校验
- 独立错误处理
- 平台抽象 / 第三方库适配
- Mock / 测试替身
- 稳定的变化隔离边界

**禁止仅通过函数命名豁免。** 以下命名**不能**自动视为具有业务语义：

`normalizeXxx`、`formatXxx`、`parseXxx`、`convertXxx`、`getXxx`、`isXxx`、`hasXxx`、`checkXxx`

必须根据函数体实际逻辑判断其抽取价值（见 **CHK-ABSTRACT-01**）。

**典型应内联（Warning）：**

```ts
function normalizeRegulationUrlCandidate(value?: string | null): string {
  const trimmed = value?.trim() || ''
  if (!trimmed || trimmed === '[object Object]') return ''
  return trimmed
}
```

若仅 1 个消费点且逻辑只是简单 trim + 空值判断，应直接内联到 `pickRegulationDocumentUrl` 等消费处。

**典型应保留（Pass）：**

```ts
function pickRegulationDocumentUrl(item) {
  for (const raw of [...]) {
    const url = normalize(...)
    if (url && isRemoteDocumentUrl(url)) return url
  }
}
```

若函数承担完整的「候选 URL 选择策略」，即使只被调用一次，也属于独立业务动作。

例外：递归自引用；注释标明单测 / Mock / 平台抽象入口。

### CHK-FN-03 泛名方法

| 检查 | 是否有 `handleData`、`doAction`、`processItem`？ |
| ---- | ------------------------------------------------ |
| YES  | **Warning** — 改为动词+业务名                    |
| NO   | Pass                                             |

### CHK-FILE-01 单文件组件行数

> 阈值：**800 行 Critical；450 行 Warning**。

```
.vue/.tsx 超过 800 行？
  YES → Critical：必须拆分
  NO → 超过 450 行？
    YES → Warning：评估 UI/业务子组件
    NO → Pass
```

### CHK-FN-04 机械凑行数

| 检查 | 是否为满足行数阈值而拆碎或强行合并？ |
| ---- | ------------------------------------ |
| YES  | **Critical** — 以可读性为准重组      |
| NO   | Pass                                 |

### CHK-FN-05 无增值薄包装

| 检查 | 函数体是否仅为单表达式转发（含 `return 外部API(...)`），且无类型收窄、默认值、错误处理、平台分支、兼容逻辑？ |
| ---- | ------------------------------------------------------------------------------------------------------------ |
| YES  | 继续 **CHK-FN-06**（纯透传）或 **CHK-ABSTRACT-02**（低复杂度复用）判定                                       |
| NO   | Pass                                                                                                         |

**≥2 处消费或 `export` 不等于合理抽取。** 须结合 **CHK-ABSTRACT-01** 评估抽象价值；仅 1 处消费 → 归 **CHK-FN-02**。

例外：注释标明平台抽象入口、Mock 注入点、测试替身 — 保留包装。

### CHK-FN-06 纯透传包装

| 检查 | 函数是否仅将参数原样转发给另一个 API / helper，且没有增加任何行为？ |
| ---- | ------------------------------------------------------------------- |
| YES + **export** 或非基础设施域 | **Warning** — 默认删除并直接调用底层 API |
| YES + 同文件 **private** + 基础设施/算法域 + 同文件 ≥2 次调用 | **Pass** — 归 **CHK-FN-07**，勿要求内联或抽 utils |
| NO | Pass |

**典型应 Warning（export 透传）：**

```ts
export function toBinaryPayload(encoded: string): ArrayBuffer {
  return platformApi.toArrayBuffer(encoded)
}
export function fetchEntity(id: string) {
  return api.getEntity(id)
}
```

**典型应 Pass（同文件 private · 基础设施内别名 · CHK-FN-07）：**

```ts
// 基础设施/crypto 模块 — private，算法流水线内多次使用
function toBinaryPayload(encoded: string): ArrayBuffer {
  return platformApi.toArrayBuffer(encoded)
}
```

> **判定顺序：** 先问是否 export → 再问是否 CHK-FN-07 基础设施 private → 最后才判纯透传 Warning。
> **禁止：** 仅因 `return platformApi.xxx()` 形似透传，就建议内联或抽到公共 utils。

**以下情况属于纯透传：** 参数不转换；返回值不转换；无类型收窄；……（下同）

**export 才需平台/Mock 注释例外。** 同文件 private 基础设施别名不需要「平台适配层」注释即可 Pass。

### CHK-ABSTRACT-01 抽象价值检查

| 检查 | 被抽取的函数/工具是否具有足够的独立语义、复杂度或稳定复用价值？ |
| ---- | ---------------------------------------------------------------- |
| NO   | **Warning** — 优先回到消费位置内联                                |
| YES  | Pass                                                             |

判定须综合以下因素（**不能仅依据调用次数**）：

1. **独立业务语义** — 是否表达可独立命名、独立理解的业务动作？是否仅为单行代码重新命名？
2. **逻辑复杂度** — 是否含多步骤、分支、循环、异常、数据转换或校验？单表达式 / 单正则 / 单属性访问 / 单 API 转发通常不值得抽取。
3. **复用价值** — 是否在多个不同业务上下文中复用？多处调用但逻辑完全相同 ≠ 一定值得抽取。
4. **变化隔离价值** — 是否需隔离未来可能独立变化的实现（平台适配、第三方 API、兼容性）？
5. **测试价值** — 是否需独立测试，或作为 Mock 注入点 / 平台抽象入口？

**低价值抽取模式（默认 Warning，优先内联 — 限 export 或页面/composable）：**

- 单个属性访问包装：`getName(item) { return item.name }`
- 单个正则判断包装：`isRemoteImageUrl(url) { return /regex/.test(url) }`
- **export** 的单个 API 透传：`export function fn(v) { return platformApi.method(v) }`
- 单次字符串转换：`normalizeValue(v) { return v?.trim() || '' }`

**不属低价值（Pass · CHK-FN-07）：** 基础设施文件内 **private** 平台 API 别名，同文件 ≥2 次用于算法流水线 — **无需 export、无需内联**。

### CHK-ABSTRACT-02 低复杂度复用

| 检查 | 简单函数是否**仅因出现 ≥2 次**就被抽取为共享 helper？ |
| ---- | ----------------------------------------------------- |
| YES  | **Warning** — 评估是否直接在消费处表达逻辑            |
| NO   | Pass                                                  |

**多处使用 ≠ 必须抽取。** 以下逻辑即使出现 2～3 次，也需重新评估：

```ts
export function isRemoteImageUrl(url: string): boolean {
  return /\.(png|jpe?g|gif|webp)(\?.*)?$/i.test(url)
}
```

若调用处可直接清晰表达 `/\.(png|jpe?g|gif|webp)(\?.*)?$/i.test(url)`，且该判断仅一行、无额外业务逻辑、无复杂类型处理、无错误处理、无平台适配、无稳定变化隔离价值，则不应仅因调用次数 ≥2 自动判定为合理抽取。

| 情况                          | 判定                         |
| ----------------------------- | ---------------------------- |
| 1 次使用 + 简单表达式包装     | Warning（CHK-FN-02）         |
| 2 次使用 + 简单表达式包装     | Warning，评估内联            |
| 3～5 次使用 + 简单表达式包装  | Warning，视可读性决定        |
| 多处使用 + 逻辑复杂且统一变化 | Pass                         |
| 多处使用 + 独立领域语义明显   | Pass                         |
| 多处使用 + 平台/第三方适配    | Pass                         |
| 多处使用 + 独立测试价值       | Pass                         |

> **复用次数只能证明「可能值得抽取」，不能证明「应该抽取」。**

---

## 3. 常量检查

### CHK-CONST-01 单处 constants 文件

| 检查 | 是否存在仅 1 个消费者的新 `constants/*.ts` 或 `api/constants.ts`？ |
| ---- | ------------------------------------------------------------------ |
| YES  | **Critical** — 内联消费文件                                        |
| NO   | Pass                                                               |

---

## 4. 数据流检查

### CHK-DATA-01 重复状态

| 检查 | 是否同时维护可互相派生的状态（如 `selectedIds` + `selectedCount`）？ |
| ---- | -------------------------------------------------------------------- |
| YES  | **Critical** — 保留权威源，其余改 computed/useMemo                   |
| NO   | Pass                                                                 |

### CHK-DATA-02 watch/effect 同步派生

| 检查 | 是否 `watch`/`useEffect` 把 props/state A 同步到可计算的 B？ |
| ---- | ------------------------------------------------------------ |
| YES  | **Critical** — 改 computed/useMemo 或渲染时计算              |
| NO   | Pass                                                         |

### CHK-DATA-03 副作用突变来源

| 检查 | 是否在 watch/effect 中对 reactive 源原地 `sort`/`splice` 等？ |
| ---- | ------------------------------------------------------------- |
| YES  | **Critical** — 非突变拷贝或 computed                          |
| NO   | Pass                                                          |

### CHK-DATA-04 组件改 props

| 检查 | 子组件是否直接修改 props 或突变 props 对象字段？ |
| ---- | ------------------------------------------------ |
| YES  | **Critical** — emit/callback 通知父级            |
| NO   | Pass                                             |

---

## 5. 组件与目录检查

### CHK-COMP-01 无复用 Base 组件

| 检查 | 是否新增 `BaseTable`/`BaseDialog`/`BaseForm`/`Abstract*` 且无稳定复用？ |
| ---- | ----------------------------------------------------------------------- |
| YES  | **Critical** — 删除或内联                                               |
| NO   | Pass                                                                    |

### CHK-COMP-02 组件 import 页面

| 检查 | 组件是否 `import` pages/views/路由文件？ |
| ---- | ---------------------------------------- |
| YES  | **Critical** — 反转依赖                  |
| NO   | Pass                                     |

### CHK-COMP-03 抽取时机

| 检查 | 新抽组件是否无稳定复用、仅为「第 N 次出现」？ |
| ---- | --------------------------------------------- |
| YES  | **Warning** — 回内联或等稳定复用再抽          |
| NO   | Pass                                          |

---

## 6. TypeScript 检查

### CHK-TS-01 any

| 检查 | 是否新增 `any`、隐式 any、`as any`？     |
| ---- | ---------------------------------------- |
| YES  | **Critical** — 具名类型或 `unknown`+收窄 |
| NO   | Pass                                     |

### CHK-TS-02 Promise any

| 检查 | api 是否 `Promise<any>` 或无类型响应？ |
| ---- | -------------------------------------- |
| YES  | **Critical** — 补 DTO                  |
| NO   | Pass                                   |

### CHK-TS-03 类型文件位置

| 检查 | 是否在 pages/components/hooks 下新增共享 `*-types.ts`？ |
| ---- | ------------------------------------------------------- |
| YES  | **Warning** — 迁 `types/modules/`                       |
| NO   | Pass                                                    |

### CHK-TS-04 双重断言

| 检查 | 是否有 `as unknown as T` 且无注释原因？ |
| ---- | --------------------------------------- |
| YES  | **Warning** — 补注释或改类型            |
| NO   | Pass                                    |

### CHK-TS-05 DTO 完整

| 检查 | api 请求/响应是否均有独立类型并与 `types/modules` 对齐？ |
| ---- | -------------------------------------------------------- |
| NO   | **Warning** — 补 Params/VO                               |
| YES  | Pass                                                     |

---

## 7. 异步检查

### CHK-ASYNC-01 then 链

| 检查 | 是否 `then().then().then()` 链（非单次 then）？ |
| ---- | ----------------------------------------------- |
| YES  | **Warning** — 改 async/await                    |
| NO   | Pass                                            |

### CHK-ASYNC-02 无依赖串行

| 检查 | 无依赖的只读请求是否串行 `await`？ |
| ---- | ---------------------------------- |
| YES  | **Warning** — `Promise.all`        |
| NO   | Pass                               |

### CHK-ASYNC-03 写操作无脑并发

| 检查 | 增删改是否未评估就用 `Promise.all`？      |
| ---- | ----------------------------------------- |
| YES  | **Critical** — 按业务顺序或显式注释可并发 |
| NO   | Pass                                      |

### CHK-ASYNC-04 卸载未取消

| 检查 | 组件卸载后请求/订阅是否可能 setState（无 abort/cleanup）？ |
| ---- | ---------------------------------------------------------- |
| YES  | **Warning** — AbortController 或 effect cleanup            |
| NO   | Pass                                                       |

---

## 8. Vue 检查

### CHK-VUE-01 computed vs watch

| 检查 | 是否 `watch` 同步可由 `computed` 派生的值？ |
| ---- | ------------------------------------------- |
| YES  | **Critical** — 改 computed                  |
| NO   | Pass                                        |

### CHK-VUE-02 script 顺序

| 检查 | import/props/ref/computed/watch/生命周期是否混乱穿插？ |
| ---- | ------------------------------------------------------ |
| YES  | **Warning** — 按项目顺序整理                           |
| NO   | Pass                                                   |

---

## 9. React 检查

### CHK-REACT-01 hook 规则

| 检查 | 是否在循环/条件/嵌套函数中调用 hook？ |
| ---- | ------------------------------------- |
| YES  | **Critical** — 移到顶层               |
| NO   | Pass                                  |

### CHK-REACT-02 effect 派生

| 检查 | 是否 `useEffect`+`setState` 同步可计算值？ |
| ---- | ------------------------------------------ |
| YES  | **Critical** — useMemo 或渲染时计算        |
| NO   | Pass                                       |

### CHK-REACT-03 无度量 memo

| 检查 | 是否全量 `useMemo`/`useCallback`/`memo` 无热点依据？ |
| ---- | ---------------------------------------------------- |
| YES  | **Warning** — 移除不必要的                           |
| NO   | Pass                                                 |

### CHK-REACT-04 薄 hook

| 检查 | custom hook 是否无复用且无独立业务语义（薄包装）？ |
| ---- | -------------------------------------------------- |
| YES  | **Warning** — 内联组件                             |
| NO   | Pass                                               |

---

## 10. CSS 检查

### CHK-CSS-01 魔法数

| 检查 | 是否散落 `#1890ff`、`margin:13px` 等非 token 值？ |
| ---- | ------------------------------------------------- |
| YES  | **Warning** — 用 Design Token                     |
| NO   | Pass                                              |

### CHK-CSS-02 深层选择器

| 检查 | 是否 >3 层嵌套或滥用 `!important`？ |
| ---- | ----------------------------------- |
| YES  | **Warning** — 简化选择器            |
| NO   | Pass                                |

---

## 11. 性能检查

### CHK-PERF-01 列表 key

| 检查 | 动态列表是否用 index/随机数作 key？ |
| ---- | ----------------------------------- |
| YES  | **Warning** — 稳定业务 id           |
| NO   | Pass                                |

### CHK-PERF-02 提前 cache

| 检查 | 是否无度量新增 `Map`/全局 cache 且增加同步成本？ |
| ---- | ------------------------------------------------ |
| YES  | **Warning** — 移除或证明收益                     |
| NO   | Pass                                             |

---

## 12. i18n 检查

### CHK-I18N-01 硬编码

| 检查 | 用户可见文案是否未走 `t()`？ |
| ---- | ---------------------------- |
| YES  | **Warning** — 补 locales     |
| NO   | Pass                         |

### CHK-I18N-02 拼接

| 检查 | 是否 `t('a') + variable`？                   |
| ---- | -------------------------------------------- |
| YES  | **Critical** — 占位符 `t('a', { variable })` |
| NO   | Pass                                         |

---

## 13. 无障碍检查

### CHK-A11Y-01 假按钮

| 检查 | 是否 `div`/`span` onClick 无 role/keyboard？ |
| ---- | -------------------------------------------- |
| YES  | **Warning** — 改 `<button>` 或补 a11y        |
| NO   | Pass                                         |

### CHK-A11Y-02 img alt

| 检查 | 内容图是否缺 `alt`？ |
| ---- | -------------------- |
| YES  | **Warning** — 补 alt |
| NO   | Pass                 |

---

## 14. 安全检查

### CHK-SEC-01 XSS

| 检查 | 是否用 `v-html`/`dangerouslySetInnerHTML`/`innerHTML` 渲染不可信内容？ |
| ---- | ---------------------------------------------------------------------- |
| YES  | **Critical** — 消毒或纯文本                                            |
| NO   | Pass                                                                   |

### CHK-SEC-02 密钥

| 检查 | 是否提交 Token/API Key/密码？   |
| ---- | ------------------------------- |
| YES  | **Critical** — 移除；改环境变量 |
| NO   | Pass                            |

### CHK-SEC-03 eval

| 检查 | 是否 `eval`/`new Function`？ |
| ---- | ---------------------------- |
| YES  | **Critical** — 删除          |
| NO   | Pass                         |

---

## 15. 错误与日志检查

### CHK-ERR-01 api toast

| 检查 | catch 是否一律弹 toast？   |
| ---- | -------------------------- |
| YES  | **Warning** — 页面决定提示 |
| NO   | Pass                       |

### CHK-ERR-02 错误无差别归一化

| 检查 | catch/fail 是否丢失 `error`/`statusCode`/`message`，统一返回成功态空值？ |
| ---- | ------------------------------------------------------------------------ |
| YES  | **Warning** — 见 CHK-DIAG-02；保留错误信息或 typed Result                |
| NO   | Pass                                                                     |

### CHK-LOG-01 调试残留

| 检查 | 是否含 `console.log`/`debugger`/`console.table`？ |
| ---- | ------------------------------------------------- |
| YES  | **Critical** — 删除（warn/error/logger 除外）     |
| NO   | Pass                                              |

---

## 16. Import 检查

### CHK-IMP-01 顺序

| 检查 | import 是否第三方/alias/样式混乱无分组？                      |
| ---- | ------------------------------------------------------------- |
| YES  | **Warning** — 按 types→utils→api→store→hooks→components→style |
| NO   | Pass                                                          |

---

## 17. 依赖检查

### CHK-DEP-01 多余依赖

| 检查 | 是否为少量工具逻辑新加大包（如 lodash 全量）？ |
| ---- | ---------------------------------------------- |
| YES  | **Warning** — 内联或项目已有工具               |
| NO   | Pass                                           |

---

## 20. 平台专项检查

### CHK-PLATFORM-01 项目架构约定

| 检查 | 当前改动是否落在有明确项目架构约定的仓库（目录、分层、API、request 来源、页面形态）？ |
| ---- | -------------------------------------------------------------------------------- |
| NO   | Pass |
| YES  | 对照**该仓库自己的**目录、分层、API、request 来源、页面形态；不符 → **Critical**（架构错误）或 **Warning**（偏离约定） |

**说明：** 本检查表不内置某个后台或移动端的具体目录细节；以当前仓库实际约定为准。
