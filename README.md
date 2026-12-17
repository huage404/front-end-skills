# 工程规范 Skills 集合

一套遵循**开放 Agent Skills 标准**的规范 skill 集合，把散落在 code review 里的经验固化为可判定的规则。不绑定任何特定客户端：只要该客户端支持 `SKILL.md` + YAML frontmatter 的 skill 格式，即可安装使用。

当前包含两个独立 skill：

| Skill | 用途 | 触发场景 |
| --- | --- | --- |
| `frontend-node-conventions` | 前端 / Node 业务代码工程规范 | 写或审查 Vue / React / Node 业务代码 |
| `git-commit-conventions` | Git 提交信息规范 | 写或审查 commit message |

两者领域不同、触发时机不同，各自独立，互不干扰。

---

## Skill 一：前端 / Node 业务代码工程规范

用于生成或审查 Vue / React / Node 业务代码，覆盖表单提交、权限守卫、数据加载、事件处理、API 调用、错误处理、状态建模、目录组织与依赖边界。

### 它解决什么问题

- 函数写得更稳：早退、Result / 结构化 Error 分流、判别联合状态、finally 复位、异步幂等、穷尽检查。
- 错误不再乱吞：`instanceof` 失效的边界、错误边界的真实能力范围、全局兜底。
- 目录有边界：feature 聚合、shared 准入门槛、跨 feature 显式契约、存量渐进迁移。
- 上下文友好：入口常驻，规则正文按任务按需读取，不一次性塞满上下文。

### 目录结构

```
frontend-node-conventions/          # 可直接复制到任意客户端的 skills 目录
├── SKILL.md                        # 入口：frontmatter + 路由 + 核心原则 + 决策准则 + 反模式 + 审查顺序
└── references/
    ├── function-rules.md           # 规则一～十二（函数级）
    ├── structure-rules.md          # 规则十三～十六 + React/Node 补充
    └── maintenance.md              # 维护说明、修订记录、待办
```

三级加载设计：

| 层级 | 内容 | 加载时机 |
| --- | --- | --- |
| 元数据 | `SKILL.md` 的 `name` + `description` | 始终在上下文（约百字），用于判断是否触发 |
| 入口正文 | `SKILL.md` 主体 | skill 被触发时读取 |
| 参考文档 | `references/*.md` | 按任务类型按需读取，不读则不占上下文 |

### 使用

当请求命中该 skill 的 `description` 场景时，客户端自动触发：

- "按规范帮我写一个提交订单的函数"
- "审查这段错误处理代码有没有问题"
- "给这个 feature 调整目录结构，别破坏依赖边界"

触发后先读 `SKILL.md`，再按其中的路由读取参考文档：

- 写/审函数、错误处理、状态建模、校验、幂等 → `references/function-rules.md`
- 目录、import、feature 边界、React/Node 结构 → `references/structure-rules.md`
- 维护 skill 本身 → `references/maintenance.md`

两类任务都涉及时并行读取。

### 触发边界

启用：涉及错误处理、状态建模、表单校验、异步幂等、副作用清理、feature 边界、文件目录调整的业务代码生成或审查。

不启用：纯样式/布局调整、一次性脚本与 demo、概念问答、依赖升级与构建配置、存量代码批量搬迁（规范只对新增生效）。

类型相关规则（规则四、六、九）假设 TypeScript，纯 JS 项目跳过这三条。

### 规则一览

| # | 规则 | 位置 |
| --- | --- | --- |
| 一 | 卫语句早退 | function-rules |
| 二 | 校验抽成纯函数 | function-rules |
| 三 | 自定义 Error + 结构化字段分流 | function-rules |
| 四 | 判别联合代替布尔标志 | function-rules |
| 五 | Result 风格返回值 | function-rules |
| 六 | 类型守卫与 unknown | function-rules |
| 七 | 异步幂等守卫（缓存 Promise） | function-rules |
| 八 | finally 复位副作用状态 | function-rules |
| 九 | switch 穷尽检查 | function-rules |
| 十 | 边界解析一次，内部信任 | function-rules |
| 十一 | 纯函数 + 薄壳 | function-rules |
| 十二 | 错误边界与全局兜底 | function-rules |
| 十三 | 按业务概念聚合，依赖单向 | structure-rules |
| 十四 | shared/ 准入门槛 | structure-rules |
| 十五 | 跨 feature 调用走显式契约 | structure-rules |
| 十六 | 存量项目的渐进约束 | structure-rules |

---

## Skill 二：Git 提交信息规范

用于生成或审查 commit message，统一三段式格式、类型表与硬性约束。单文件 skill，无需 `references/`。

### 目录结构

```
git-commit-conventions/
└── SKILL.md        # frontmatter + 三段式格式 + 类型表 + 硬性约束 + 示例 + 审查清单
```

### 核心规则速览

- **格式**：`类型(范畴): 简短描述` 首行，空行后接详情，再空行接注解。
- **类型**：`feat` / `fix` / `chore` / `test` / `refactor` / `style` / `cosm` / `perf` / `docs` / `build`。
- **边界**：`style` 管代码排版，`cosm` 管视觉呈现，`refactor` 管结构改动。
- **约束**：不用 emoji、中文描述、首行 60 字符内、多行必须空行分隔、一个提交一件事。

### 使用

当请求命中 `description` 场景时自动触发，例如"帮我写这条提交的 commit message""检查这个提交信息是否符合规范"。

---

## 安装

把需要的 skill 目录整个复制到目标客户端的 skills 目录即可。目录名与各自 `SKILL.md` 中的 `name` 保持一致。可按需只装其中一个，也可两个都装。

### Claude Code

- 个人级（所有项目可用）：复制到 `~/.claude/skills/<skill-name>/`
- 项目级（随仓库共享）：复制到项目的 `.claude/skills/<skill-name>/`

```bash
mkdir -p ~/.claude/skills
cp -R frontend-node-conventions git-commit-conventions ~/.claude/skills/
```

重启客户端后自动发现，无需额外注册。

### WorkBuddy / CodeBuddy

- 用户级：`~/.workbuddy/skills/<skill-name>/`（CodeBuddy 为 `~/.codebuddy/skills/`）
- 项目级：项目的 `.workbuddy/skills/<skill-name>/`

```bash
mkdir -p ~/.workbuddy/skills
cp -R frontend-node-conventions git-commit-conventions ~/.workbuddy/skills/
```

### 其他客户端

任何遵循同一 `SKILL.md` 规范的客户端（如支持自定义 skill 的 Cursor、Codex 等），把目录放到其文档中指定的 skills 路径即可。若客户端要求打包分发，可用各自带的打包脚本生成为 zip。

---

## 维护

- 每个 skill 的 `name`、目录名、README 中的路径三者保持一致。
- `frontend-node-conventions`：规则正文只在 `references/` 下维护，`SKILL.md` 不放全文，只保留共享视图与路由；改规则后需同步规则索引、反模式清单、审查顺序，并在 `references/maintenance.md` 的修订记录追加一条。待办事项（加载竞态、Node 专属规则、ESLint 可抄配置等）也见该文件。
- `git-commit-conventions`：单文件 skill，规则与示例都在 `SKILL.md` 内；修改类型表或约束时，同步更新示例与审查清单。
- 新增 skill 时：复制现有结构、写 `name` + `description` frontmatter，并在本 README 的安装命令与 skill 表格中补上目录名。
