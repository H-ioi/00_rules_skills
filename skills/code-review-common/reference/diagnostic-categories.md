# 诊断类别参考（Phase 2 补充）

> 主 Skill：[../SKILL.md](../SKILL.md) — 双阶段审查。
> 结构化 CHK 规则：[phase2-audit.md](phase2-audit.md) · 完整索引：[checks.md](checks.md)。

审查时**主动搜索**以下信号，不得仅等待 CHK 规则命中。

---

## §2 结构扫描清单

对变更文件及其**全项目消费者**，建立：

```text
文件 → 导出成员 / 内部函数 / 文件行数与职责数
函数 → 调用者（import 与实际调用）
函数 → 被调用者
类型 → 后端 DTO / 前端派生 / enrich 污染
API 模块 → 页面/composable 调用链
常量 / env → 使用位置与 fallback
业务规则（ID、映射、特殊分支）→ 全项目重复搜索
```

**职责膨胀信号：** 单文件同时出现 ≥2 个无关域，例如：

- 分页解析 + Banner 聚合 + 校区过滤 + 富文本解析 + 学校名称补丁
- 上传 + 鉴权 + URL 解析 + 文档类型判断

---

## CHK-DIAG-01 正确性

| 信号 | 须问 |
| ---- | ---- |
| 仅判断 `statusCode === 200` | 201/204/业务码是否合法？ |
| 假设 `res.data` 为 string | 各端返回类型是否一致？ |
| 空值链 | `?.` 后是否仍有非法默认值？ |
| 条件顺序 | 早返回是否跳过必要分支？ |
| 异步 | 卸载后 setState、竞态、无 abort |

---

## CHK-DIAG-02 错误处理

| 信号 | 等级 | 须问 |
| ---- | ---- | ---- |
| `fail: () => resolve(null)` | Warning～Critical | 网络/权限/超时是否不可区分？ |
| catch 后统一 `null` / `[]` / `false` | Warning | 上层能否重试、提示、记日志？ |
| Promise 仅 resolve 无 reject | Warning | 是否伪成功？ |
| api 层一律 toast | Warning | 是否应由页面决定？ |

**典型模式：** upload 封装在 HTTP 非 200、JSON 解析失败、网络 fail 时均 resolve 同一空值。

---

## CHK-DIAG-03 数据契约

| 信号 | 须问 |
| ---- | ---- |
| `item.cn_name ?? item.cnName` 多处重复 | 是否应在 api/DTO 层统一 normalize？ |
| `schoolId ?? school_id` 散落 | 兼容策略是否应单点收口？ |
| `as { url?: string }` 无运行时校验 | 契约变更是否静默失败？ |
| 输入输出同型 DTO + enrich 字段 | 是否应 `EnrichedX = X & { derived }`？ |

**典型模式：** 多个 normalize mapper 中重复 snake/camel 字段兼容。

---

## CHK-DIAG-04 架构边界

| 信号 | 等级 |
| ---- | ---- |
| Mapper 内硬编码学校/业务 ID 分支 | Warning |
| utils 含页面路由/toast | Critical |
| 解密层内维护 bypass URL 列表 | Warning |
| 页面裸拼 API URL | Critical |
| 加密策略与请求 URL 强耦合在 decrypt 函数内 | Warning |

**须问：** 该逻辑应位于 api / DTO / domain / viewModel / 页面 哪一层？

---

## CHK-DIAG-05 业务规则

| 信号 | 须问 |
| ---- | ---- |
| `if (entityId === 'FIXED') { item.label = '...' }` | 是否应后端返回？是否配置化？新增实体是否继续堆 if？ |
| 同一 ID→文案映射多处出现 | 是否应单一映射表？ |
| 「对齐旧端」注释 + 永久补丁 | 是否临时兼容已永久化？ |

---

## CHK-DIAG-06 安全

| 信号 | 等级 | 须问 |
| ---- | ---- | ---- |
| `url.includes(baseUrl)` 做信任/bypass | Warning～Critical | 是否应用 `URL` origin/hostname？ |
| WS URL 与 HTTP URL 混在同一 bypass 列表 | Warning | 职责是否混淆？ |
| `Math.random()` 用于 session/安全标识 | Warning | 是否应 crypto/randomUUID？ |
| 生产 CDN/API 硬编码 + env `??` fallback | Warning | 测试 env 缺失是否静默打生产？ |
| token/key 入库或 console | Critical |

**典型模式：** decrypt 层 bypass 列表用 `includes` 匹配 URL；媒体 URL helper 在 env 缺失时 fallback 生产域名。

---

## CHK-DIAG-07 环境与平台

| 信号 | 须问 |
| ---- | ---- |
| `VITE_* ?? 'https://production...'` | 非生产环境缺失配置时的行为？ |
| 自定义 `isWeapp()` vs 框架 `UNI_PLATFORM` | 是否重复封装？项目是否已有 platform 工具？ |
| 平台 API 散落 vs 注释说明的适配层 | 是否真有多平台差异需求？ |

---

## CHK-DIAG-08 维护成本

| 信号 | 须问 |
| ---- | ---- |
| 改一个业务规则需改 N 个文件 | N 能否降为 1？ |
| 单文件 export 函数 >8 且跨多个业务域 | 是否应拆分 mapper？ |
| 页面本地复制 utils 已有函数 | 为何未复用？ |

---

## CHK-DIAG-09 抽象（与 §0 联动）

| 信号 | 参考 |
| ---- | ---- |
| 单处 trim/normalize 抽取 | CHK-FN-02 |
| ≥2 处单正则包装 | CHK-ABSTRACT-02 |
| `return uni.xxx()` 透传 | CHK-FN-06 |
| 双语言 fallback 仅两分支 | 业务规则是否完整？是否应对齐 i18n 策略？ |

抽象回归：[regression-cases.md](regression-cases.md)
