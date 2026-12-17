# 目录与依赖边界（规则十三～十六）

由 `SKILL.md` 按需加载。核心原则、决策准则、反模式清单与审查顺序见 `SKILL.md`，本文件不重复。

适用于：新建/移动文件、调整目录、import 路径、feature 边界。含 React 项目补充。

---

### 规则十三：按业务概念聚合，依赖单向

**要求**：按 feature/页面组织代码，不按技术类型全局分层。feature 内部按 ui → hooks → api → types 分层，依赖只朝一个方向。

```
src/
  pages/                    # 或 features/
    order/
      index.ts              # 唯一对外出口
      OrderList.vue         # 页面主组件
      components/           # 只属于 order 的组件
      hooks/                # 编排逻辑
      api/                  # 接口 + 响应解析
      types.ts              # 纯类型，不依赖任何业务代码
    user/
      ...
  shared/                   # 跨 feature 复用
    components/
    hooks/
    http/                   # HTTP 基础设施
    domain/                 # 共享领域概念
  router/
  App.vue
  main.ts
```

改一个功能只动一个目录，删功能只删一个目录。

types.ts 不 import 任何业务代码，所以谁都能依赖它。

简单 feature 保持扁平，复杂了再拆层，不硬建空目录。

**检查点**：一个业务变更是否横跨多个目录？types.ts 是否引入了业务依赖？

### 规则十四：shared/ 准入门槛

**要求**：shared/ 只放至少两个 feature 在用、且不含任何 feature 业务概念的代码。组件里出现 Order、UserProfile 这类业务类型，就不该在 shared/。

先放 feature 目录，确认第二个 feature 也要用了，再下沉到 shared/。

shared/http/ 放 fetch 封装、拦截器、统一错误处理、token 注入、重试。

两个 feature 都需要的领域概念（如用户等级）下沉到 shared/domain/，不互相依赖。

**检查点**：shared/ 里是否有只被一个 feature 使用的文件？是否包含业务类型？

### 规则十五：跨 feature 调用走显式契约

**要求**：feature 之间只能从 index.ts 导入，禁止深层路径；shared/ 不依赖任何 feature。

```ts
// ✅
import { getUserProfile } from '@/features/user'

// ❌
import { getUserProfile } from '@/features/user/api/userApi'
```

共享 HTTP 基础设施放 shared/http/，不放任何 feature 的 api/。

API 响应解析留在各 feature 的 api/ 层，跨 feature 调用拿到的是已解析类型。

出现循环依赖说明 feature 边界划错了，回头检查而不是靠"允许跨功能调用"解决。

**检查点**：是否存在深层 import 其他 feature 内部文件？是否存在 feature 间循环依赖？

### 规则十六：存量项目的渐进约束

**要求**：目录规范只对新增文件强制生效，存量代码不强制一次性搬迁。

先给页面目录加 index.ts，外部只从入口导入，内部结构暂不动。

只把"明显只被一个页面用"的组件从全局 components/ 挪回页面目录。

新功能按新规范放，老代码在"正好要改"时顺手归位，不单独开重构 PR。

utils/ 只放无业务概念的纯函数，业务计算放页面或 shared/domain/。

边界规则用 ESLint（eslint-plugin-boundaries / no-restricted-imports）warning 起步，适应后升 error。

不确定归属的文件先放 shared/unsorted/，迭代边界清理。

**检查点**：是否为了目录规范单独开了大规模重构 PR？规则是否靠口头 code review 而非工具强制？

## React 项目补充

自定义 hook 是 feature 的核心编排层，hooks/ 通常比 Vue 更厚

全局状态（Redux/Zustand/Jotai）放 shared/store/，feature 私有状态不放全局

文件路由项目（Next.js/Remix）注意 page.tsx/layout.tsx 等框架约定文件与业务组件的位置关系

barrel 文件（index.ts）只在 feature 级别用，feature 内部组件之间直接相对路径导入，避免 tree-shaking 和热更新副作用

## Node 项目补充

Node 侧进程级兜底见规则十二（`process.on('uncaughtException' | 'unhandledRejection')`）。其余 Node 专属规则（优雅关闭、请求上下文、配置分层、并发控制）尚未纳入，见 `maintenance.md` 的待办清单。
