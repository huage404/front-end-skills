# 维护说明

仅维护本 skill 时阅读。执行业务任务时不要加载本文件。

## 结构说明

本 skill 遵循开放的 Agent Skills 结构（frontmatter + 入口 + `references/` 按需加载），不依赖任何客户端专有机制：

```
frontend-node-conventions/
├── SKILL.md                      # 入口：frontmatter + 路由 + 共享视图
└── references/
    ├── function-rules.md         # 规则一～十二正文与正反例
    ├── structure-rules.md        # 规则十三～十六 + React/Node 补充
    └── maintenance.md            # 落地建议、修订记录、待办（本文件）
```

| 文件 | 角色 | 何时加载 |
| --- | --- | --- |
| `SKILL.md` | 入口：frontmatter、触发条件、加载路由、核心原则、决策准则、规则索引、反模式清单、审查顺序 | 命中触发条件时始终加载 |
| `references/function-rules.md` | 规则一～十二正文与正反例 | 写/审函数相关代码时 |
| `references/structure-rules.md` | 规则十三～十六正文与 React/Node 补充 | 涉及目录、import、feature 边界时 |
| `references/maintenance.md` | 落地建议、修订记录、待办 | 仅维护本 skill 时 |

维护约定：

- frontmatter 只保留 `name` 与 `description` 两个通用必填字段；不写 `agent_created` 等客户端专有字段，保证跨客户端兼容。`description` 必须同时说明"做什么"和"何时用"。
- `SKILL.md` 中的规则索引、反模式清单、审查顺序必须与 `references/` 下的两份规则文件保持同步。规则正文只在参考文档里维护，入口不放全文。
- 新增规则时：写入对应参考文档 → 更新 `SKILL.md` 的规则索引 → 按需更新反模式清单与审查顺序 → 在本文件修订记录追加一条。
- 触发条件收窄后，仅在命中明确任务信号时加载本 skill，避免常驻占用上下文。
- 目录名与 `name` 保持一致（`frontend-node-conventions`），便于在各客户端的安装目录中直接复制。

## 落地建议

上下文充足时用完整版：规则带正反例和可判定检查点，遵守率最高；越是反直觉的规则（判别联合、Result、自定义 Error），越需要正反例锚定。

上下文紧张时用压缩版：只保留"核心原则 + 决策准则 + 反模式清单 + 检查点"，但遵守率会下降。

目录规则单独成文：函数级规范在生成函数时生效，目录规范在新建文件/目录时生效，混在一起会稀释具体性。（本版已拆分落地。）

规则只对新增生效：存量项目渐进迁移，不推倒重来；工具强制边界，减少口头沟通成本。

## 修订记录

本版仅处理上一轮审查中的 4 项 P0，其余内容保持原样，P1/P2 留待后续：

1. **规则七**：布尔标志幂等守卫改为缓存 Promise，修复并发调用拿到"假成功"的竞态；失败回滚后仍可重试。
2. **规则十二**：删去"任意层级收敛到一个出口"的过度承诺；用表格明确 ErrorBoundary / errorHandler 的能力边界，补充全局监听与显式处理三层组合。
3. **规则三**：分流改为"结构化 `kind`/`code` 为主、`instanceof` 为辅"，新增 `toAppError` 归一化示例；补充 ES5 目标的 `Object.setPrototypeOf` 修复；同时去掉武断的"错误种类超过 3 种"阈值，改为"是否跨层传播"。
4. **规则三 vs 规则五**：新增"决策准则"小节，按"错误在哪里被消费"给出 Result / 结构化 Error / 原生 throw 的判定顺序；核心原则第 3 条同步修订。

连带的小幅一致性调整：规则六示例补上字段类型校验；规则一示例补 finally 以与规则八一致；反模式清单与审查顺序同步加入上述检查点。

**通用化改造（本次）**：

1. 入口加 YAML frontmatter，`name: frontend-node-conventions`，`description` 含"做什么 + 何时用 + 不适用场景"；移除客户端专有的 `agent_created` 等字段。
2. 目录改为开放标准的 `references/` 约定：`rules-function.md` → `references/function-rules.md`，`rules-structure.md` → `references/structure-rules.md`，`maintenance.md` → `references/maintenance.md`。
3. 路由、规则索引中的路径全部改指 `references/`；路由写成"按需读取"的通用指令，依赖 agent 读取文件系统的原生能力，不依赖任何客户端专有加载器。
4. 触发条件写入 `description`，使支持 SKILL.md 规范的各客户端都能据此判断是否触发。

## 待办（P1/P2）

- 运行时加载竞态：过期响应覆盖、卸载后 setState、AbortController 取消。
- Node 专属规则：进程级兜底（已纳入规则十二）、优雅关闭、请求上下文、配置分层、并发控制。
- 目录边界的 ESLint 可抄配置（`eslint-plugin-boundaries` / `no-restricted-imports`）。
- 原则与规则编号的映射关系。
- 上下文压缩版的成文版本（目前只有描述）。
