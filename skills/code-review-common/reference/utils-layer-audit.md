# Utils 层专项审计

> 主 Skill：[../SKILL.md](../SKILL.md) · Phase 2：[phase2-audit.md](phase2-audit.md)
> **只写规则**，不写具体仓库路径/函数名。

**触发：** 审查 `utils/`、`utils/modules/`；或 Phase 2 全量扫描时 **Step U** 必做。

---

## Step U — utils 双向扫描

```text
正向（代码 → 规则）
  1. 列出 utils export inventory（Step 0）
  2. 每个 export 统计外部 import 数、消费者域（api / composable / page / 仅 request 等）
  3. 读文件：职责数、错误契约、env/URL、mapper 别名一致性
  4. 按 CHK-UTIL / CHK-MAPPER / CHK-DIAG 定级

反向（规则 → 覆盖）
  5. 每条 Finding 须对应 CHK-xxx
  6. 误杀：基础设施 private 别名（CHK-FN-07）、request↔crypto 双文件耦合 — 不得判 UTIL-01 Critical
```

### 扫描动作（通用）

1. `rg "^export "` 于 `utils/`、`utils/modules/`
2. 对每个 export：`rg "symbolName" src/` 计文件数（排除定义文件）
3. `@deprecated` 的 re-export barrel：计仍从旧路径 import 的文件数
4. `utils/modules/*normalize*`、`api-payload`：查重复 unwrap / snake_camel / 日期格式化
5. `uploadFile`、`upload`：查 `resolve(null)` / `catch → null` 是否区分失败原因
6. `utils/**`：查硬编码 `https://` 生产域名、`import.meta.env.VITE_* ?? 'https://`
7. decrypt/bypass：查 `url.includes(` 用于跳过加密/鉴权
8. 同文件或跨 mapper 文件：比对字段别名数组（图片槽位、id 字段）是否一致

---

## CHK-UTIL-01 单处 utils 文件（Phase 1 · 已有）

仅 1 处 import 的**新增** `utils/*.ts` → **Critical**，内联消费方。

**Pass 例外（不得误杀）：**

| 例外 | 条件 |
| --- | --- |
| 基础设施双文件耦合 | export 仅被唯一 `request`（或同等 HTTP 入口）消费 — crypto/decrypt/telemetry |
| 启动预加载 | export 仅 `main`/bootstrap 消费 1 次 |
| CHK-FN-07 | 同文件 private 平台 API 别名 |

---

## CHK-UTIL-02 api 独占 export（Warning）

| 检查 | `utils/` export 的外部消费者是否**全部**落在**同一个** `api/modules/*` 文件？ |
| --- | --- |
| YES 且 export ≥2 个同域 mapper | **Warning** — 评估迁入该 api 模块 private 或合并 mapper 文件 |
| YES 且单函数、无复用趋势 | **Suggestion** — 可 colocate |
| 消费者跨 api + page | 不归本条；按 CHK-DUP / CHK-UTIL-01 |
| 基础设施 request 独占 | **Pass** |

**意图：** 区分「真公共 utils」与「实为 api 私有 normalize 却放在 utils」。

---

## CHK-UTIL-03 单消费者 export（Warning）

| 检查 | export 仅 1 个外部文件消费，且非基础设施/启动例外？ |
| --- | --- |
| 消费者为 composable/page | **Warning** — 评估 colocate 到 composable 或内联 |
| 消费者为 api 模块 | 归 **CHK-UTIL-02** |
| 完整域工具且预期扩展 | **Suggestion** |

**禁止误杀：** 不得对 CHK-FN-07 private 别名、request-crypto 耦合 export 建议删除。

---

## CHK-UTIL-04 职责膨胀（Warning）

| 检查 | 单 `utils` 文件是否混合 ≥2 个**无关**适配域？ |
| --- | --- |
| 例：静态资源 URL + 鉴权 download header + 文档挑选 + 网关路径规则 | **Warning** — 按域拆分或下沉到对应 composable/api |
| 单一 HTTP/decrypt/mapper 域 | Pass |

联动 **CHK-DIAG-04**。

---

## CHK-MAPPER-01 字段别名漂移（Warning～Critical）

| 检查 | 同一实体槽位（如多图位、schoolId）在不同 normalize 函数中是否使用**不一致**的 alias 列表？ |
| --- | --- |
| YES 且影响列表/详情展示不一致 | **Critical** |
| YES 同文件两处 copy-paste | **Warning** — 抽单点 alias 数组或共用 collector |
| NO | Pass |

联动 **CHK-DIAG-03**、**CHK-DUP-01**。

---

## CHK-UPLOAD-01 上传失败不可区分（Warning～Critical）

| 检查 | upload 封装是否 network / HTTP 非成功 / parse 失败 **均** resolve 同一空值？ |
| --- | --- |
| YES 且用于核心提交流程 | **Critical** |
| YES | **Warning** — 返回 `{ ok, url?, reason? }` 或 throw |
| NO | Pass |

联动 **CHK-DIAG-02**。

---

## CHK-ENV-01 生产地址硬编码 / 静默 fallback（Warning）

| 检查 | utils 是否含硬编码生产 host，或 `VITE_* ?? productionOrigin` 且无 dev/test fail-fast？ |
| --- | --- |
| YES | **Warning** |
| 仅项目允许的固定 CDN 白名单 | Pass（须在项目约定中声明） |

联动 **CHK-DIAG-07**。

---

## CHK-URL-01 URL 信任边界（Warning～Critical）

| 检查 | 加密跳过 / 鉴权 bypass 是否用 `url.includes(baseUrl)` 子串匹配？ |
| --- | --- |
| YES | **Warning～Critical** — 用 `URL` origin/host/path 精确匹配 |
| NO | Pass |

联动 **CHK-DIAG-06**。

---

## CHK-API-UNWRAP-01 网关解包重复（Warning）

| 检查 | 已有共享 `unwrapGateway*` / payload 模块，`api/modules` 是否仍复制 private unwrap/readRecord？ |
| --- | --- |
| YES | **Warning** — 扩展共享模块或合并 |
| NO | Pass |

联动 **CHK-DUP-02**。

---

## CHK-MIGRATE-01 废弃 barrel 仍为绝对多数路径（Warning）

| 检查 | 带 `@deprecated` 的 re-export 文件 import 数是否仍 **显著多于** 新路径？ |
| --- | --- |
| PR 新增旧路径 | **Critical** — CHK-ARCH-01 |
| 存量旧路径占域内 import 多数 | **Warning** — 迁移 backlog |
| 旧路径仅个位数 | Pass |

**显著多于：** 由项目或团队约定阈值（如 >50% 或 >10 文件）；无约定时默认 **Warning**。

---

## CHK-CRYPTO-01 密钥缓存失败仍复用（Warning）

| 检查 | 拉取 encrypt/key 失败后是否仍 silent 使用旧缓存？ |
| --- | --- |
| YES | **Warning** — 失效缓存或显式降级 |
| NO | Pass |

联动 **CHK-DIAG-02**。

---

## CHK-HTTP-ERR-01 统一 request 错误不可分（Suggestion～Warning）

| 检查 | 统一 `request` 是否 network / parse / decrypt / 401 仅数字 code，无 `kind`？ |
| --- | --- |
| YES 且调用方需分支处理 | **Warning** |
| NO | Pass |

联动 **CHK-ERR-01**。

---

## Utils 层 Pass 清单（禁止误杀）

| 模式 | 规则 |
| --- | --- |
| 基础设施模块内 private 平台 API 别名，同文件 ≥2 次 | **CHK-FN-07 Pass** |
| decrypt 仅 request 消费 | **CHK-UTIL-01 例外 Pass** |
| 稳定高复用 export（如静态资源 URL helper，消费者 ≥10） | Pass |
| 对象字面量 options helper，≥3 api 模块消费 | Pass 或 Suggestion（非 Critical） |

---

## 输出

Utils 专项结论并入 Phase 2：

```markdown
## Findings — Phase 2 / Utils
### Critical — CHK-xxx — …
### Warning — …
### Skill 反向缺口 — …
```
