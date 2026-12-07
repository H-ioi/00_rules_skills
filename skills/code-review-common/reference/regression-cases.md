# 规则回归矩阵

> 修改 Skill 后，用**抽象场景**验证判定是否稳定 — 不绑定任何具体仓库文件。

---

## A. 抽象与透传（CHK-FN / CHK-ABSTRACT / CHK-FN-07）

| 场景 | export? | 文件域 | 同文件调用 | 预期 | 依据 |
| ---- | ------- | ------ | ---------- | ---- | ---- |
| 基础设施模块内平台 API 别名 | private | crypto/decrypt/request 底层 | ≥2 | **Pass** | CHK-FN-07 |
| 同上别名 export 到 utils | export | utils | 任意 | **Critical/Warning** | CHK-FN-03 |
| 页面内单次 API 透传 | private | 页面/composable | 1 | **Critical 内联** | CHK-FN-02 |
| 单正则包装仅 1 处消费 | private/export | 任意 | 1 | **Warning** | CHK-FN-02 |
| 完整 normalize/解密流程 | export | utils/api | ≥1 | **Pass** | 独立业务动作 |
| 多平台 `#ifdef` 适配层 | export | 任意 | ≥1 | **Pass** | 平台隔离 |

---

## B. 跨文件与 drift（Phase 2）

| 场景 | 预期 | 依据 |
| ---- | ---- | ---- |
| 同一业务规则复制到第 3 个文件 | **Critical** | CHK-DUP-01 |
| utils 已有 export，页面仍本地同名 function | **Critical** | CHK-DUP-04 |
| api/modules 间重复 private coerce/read | **Warning** | CHK-DUP-02 |
| 相同 watch+reload 第 3 页 | **Critical** | CHK-DUP-03 |
| PR 新增 import @deprecated 路径 | **Critical** | CHK-ARCH-01 |
| provide >20 key 且 ≥5 inject | **Critical** | CHK-CTX-01 |
| 页面 >1100 行 | **Critical** | CHK-PAGE-01 |
| 零引用 component/composable | **Warning** | CHK-DEAD-01 |

---

## C. 诊断类（CHK-DIAG）

| 场景 | 预期 | 依据 |
| ---- | ---- | ---- |
| fail 统一 resolve(null)，调用方无法区分原因 | **Warning～Critical** | CHK-DIAG-02 |
| snake/camel 兼容散落 ≥2 个 mapper | **Warning** | CHK-DIAG-03 |
| 单文件混合 ≥2 个无关适配域 | **Warning** | CHK-DIAG-04 |
| 实体 ID → 文案硬编码 | **Warning** | CHK-DIAG-05 |
| url.includes(base) 做信任/bypass | **Warning～Critical** | CHK-DIAG-06 |
| env 缺失静默 fallback 生产地址 | **Warning** | CHK-DIAG-07 |

---

## D. 误杀禁止（Reviewer 自检）

| 误杀模式 | 正确判定 |
| -------- | -------- |
| 基础设施 private 别名当 export 透传违规 | **Pass** — CHK-FN-07 |
| watch 触发 fetch 当 derived 同步 | **Pass** — side-effect |
| 150 行顺序完整业务函数当体积违规 | **Pass** — CHK-FN-01 |
| 仅 type-check 通过当质量门禁 Pass | **Fail 流程** — 须跑 lint |

---

## E. Utils 层（Step U）

| 场景 | 预期 | 依据 |
| ---- | ---- | ---- |
| 基础设施 private 平台 API 别名 | **Pass** | CHK-FN-07 |
| decrypt export 仅 request 消费 | **Pass** | CHK-UTIL-01 例外 |
| export 仅 1 个 api 模块消费的多 mapper | **Warning** | CHK-UTIL-02 |
| 同文件 mapper 图片 alias 不一致 | **Critical** | CHK-MAPPER-01 |
| upload 全路径 resolve null | **Warning～Critical** | CHK-UPLOAD-01 |
| env ?? 生产 origin | **Warning** | CHK-ENV-01 |
| bypass 用 url.includes | **Warning** | CHK-URL-01 |
| deprecated barrel 仍为多数 import | **Warning** | CHK-MIGRATE-01 |

---

## F. 回归通过标准

- A～D 类判定一致
- E 类 utils 8 场景判定一致，且 **CHK-FN-07 不误杀**
