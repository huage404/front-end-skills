---
name: frontend-node-conventions
description: 前端与 Node 业务代码工程规范，用于生成或审查 Vue/React/Node 业务代码。覆盖表单提交、权限守卫、数据加载、事件处理、API 调用、错误处理、状态建模、目录组织与依赖边界。当任务涉及错误处理、状态建模、表单校验、异步幂等、副作用清理、feature 边界或文件目录调整时启用；纯样式调整、一次性脚本、概念问答、构建配置与存量代码批量搬迁不适用。
---

# 前端 / Node 业务代码工程规范

本 skill 提供一套可判定的工程规则，用于生成或审查 Vue/React/Node 业务代码。规则按使用频率分层存放，按本文件的路由按需读取，避免一次性占用上下文。

## 何时启用

命中任一即启用：

- 用户要求"按规范生成/审查"Vue/React/Node 业务代码
- 任务涉及：表单提交、权限守卫、数据加载、多步流程、事件处理、API 调用、错误处理、状态建模
- 新建/移动文件、调整 feature 边界或 import 路径
- 审查或重构现有业务代码

不启用：

- 纯样式、动画、布局调整（不涉及业务逻辑）
- 一次性脚本、demo、算法题、代码片段
- 概念问答或 API 用法咨询（不产出/审查业务代码）
- 依赖升级、构建配置、CI 配置（除非同时涉及上述主题）
- 存量代码批量格式化或搬迁（本规范只对新增生效）

## 技术栈说明

类型相关规则（规则四、六、九）假设 TypeScript。纯 JS 项目跳过这三条，其余规则仍适用。

## 路由：按需读取参考文档

先读完本文件，再按当前任务读取对应参考文档，不要一次性加载全部：

| 任务类型 | 读取文件 |
| --- | --- |
| 写/审函数、错误处理、状态建模、校验、API 调用、幂等初始化、副作用清理 | `references/function-rules.md` |
| 新建/移动文件、调整目录、import 路径、feature 边界、React/Node 项目结构 | `references/structure-rules.md` |
| 维护本 skill 自身（改规则、调整结构） | `references/maintenance.md` |

两类任务都涉及时，并行读取对应文档。规则正文只在参考文档中维护，本文件只保留核心原则、决策准则、反模式清单、审查顺序等跨规则共享视图。

## 核心原则（优先级从高到低）

1. **命中即短路**：不满足条件的情况尽早 return，主路径保持扁平。
2. **类型代替字符串/布尔标志**：错误分类用结构化字段，状态用判别联合，不确定输入用 unknown + 类型守卫。
3. **预期失败同层用 Result、跨层用结构化 Error，意外才抛**：校验失败、业务码非 0 返回 Result；需要穿透到统一错误边界的错误抛带 `kind`/`code` 的 Error。
4. **副作用收口，清理用 finally**：loading/submitting 等状态必须在 finally 复位。
5. **解析一次，内部信任**：在边界（API 响应、URL 参数、环境变量）做一次解析，内部不再重复防御。
6. **按业务概念组织代码，依赖单向**：feature 聚合、显式入口、共享层有准入门槛。

## 决策准则：用 Result 还是抛错？

按"错误在哪里被消费"区分，不要按错误数量或主观严重程度区分：

| 场景 | 做法 | 典型例子 |
| --- | --- | --- |
| 调用方在同一层立即分支处理 | 返回 `Result`，不 throw | `validate()`、`parseConfig()`、业务码非 0 |
| 需要穿透多层到达统一错误边界 | 抛自定义 Error，携带结构化 `kind`/`code` | 权限不足、跨 feature 的领域错误 |
| 真正意外（非法状态、外部服务崩溃） | throw 原生 Error，交全局兜底 | 未预期的空值、断言失败 |

判定顺序：

1. 调用方是否在同一个函数里处理它？→ 是则用 Result。
2. 是否需要跨层到统一错误边界？→ 是则抛结构化 Error。
3. 两者都不是 → 属于意外错误，直接抛，由全局监听上报。

## 规则索引

| # | 规则 | 所在参考文档 |
| --- | --- | --- |
| 一 | 卫语句早退 | `references/function-rules.md` |
| 二 | 校验抽成纯函数 | `references/function-rules.md` |
| 三 | 自定义 Error + 结构化字段分流 | `references/function-rules.md` |
| 四 | 判别联合代替布尔标志 | `references/function-rules.md` |
| 五 | Result 风格返回值 | `references/function-rules.md` |
| 六 | 类型守卫与 unknown | `references/function-rules.md` |
| 七 | 异步幂等守卫（缓存 Promise） | `references/function-rules.md` |
| 八 | finally 复位副作用状态 | `references/function-rules.md` |
| 九 | switch 穷尽检查 | `references/function-rules.md` |
| 十 | 边界解析一次，内部信任 | `references/function-rules.md` |
| 十一 | 纯函数 + 薄壳 | `references/function-rules.md` |
| 十二 | 错误边界与全局兜底 | `references/function-rules.md` |
| 十三 | 按业务概念聚合，依赖单向 | `references/structure-rules.md` |
| 十四 | shared/ 准入门槛 | `references/structure-rules.md` |
| 十五 | 跨 feature 调用走显式契约 | `references/structure-rules.md` |
| 十六 | 存量项目的渐进约束 | `references/structure-rules.md` |

## 反模式清单（出现即视为违规）

### 函数级

- `catch (e) { console.log(e) }` 或空 catch
- catch 里 `next()` 无条件放行（fail-open）
- 用 `error.message.includes(...)` 判断错误类型
- 只依赖 `instanceof` 分流错误（跨 realm 失效）
- 把 ErrorBoundary / errorHandler 当成全量兜底，不配全局监听
- 用布尔标志做异步幂等守卫（并发调用拿到假成功）
- 用 `as SomeType` 压掉类型报错
- 用多个可选布尔字段建模互斥状态
- `loading = true` 后只在成功分支复位
- 校验逻辑里直接 alert/router.push
- 同一字段在多个使用点重复判断格式
- 同层消费的校验失败抛成 Error，或跨层传播的业务错误返回 Result

### 目录级

- 按技术类型全局分层（所有组件堆 components/、所有接口堆 api/）
- 外部深层 import 其他 feature 内部文件
- shared/ 里出现只被一个 feature 使用的文件或业务类型
- feature 间循环依赖
- 为目录规范单独开大规模重构 PR
- 靠 code review 口头提醒边界，不用工具强制

## 审查顺序

### 函数级

1. 主流程缩进是否 ≤ 2 层？错误分支是否都 return？
2. 状态建模是否有非法组合可能？
3. catch 是否在吞错或字符串匹配？是否只依赖 instanceof？
4. 副作用状态是否在 finally 复位？
5. 外部输入是否用 unknown + 类型守卫（含字段类型）而非 as/any？
6. 预期失败是否按决策准则选 Result 或结构化 Error？
7. 异步幂等是否缓存 Promise、失败是否可重试？
8. 错误边界是否配合全局监听？事件/异步错误是否有显式处理？
9. 新增联合类型成员时编译器是否会报错？

### 目录级

1. 一个业务变更是否横跨多个目录？
2. 是否存在深层 import 其他 feature 内部文件？
3. shared/ 是否混入单 feature 使用或含业务概念的文件？
4. 是否存在 feature 间循环依赖？
5. 边界规则是否由 ESLint 强制，而非口头约定？
