# 函数级规范（规则一～十二）

由 `SKILL.md` 按需加载。核心原则、决策准则、反模式清单与审查顺序见 `SKILL.md`，本文件不重复。

适用于：写/审函数、错误处理、状态建模、校验、API 调用、幂等初始化、副作用清理。

---

### 规则一：卫语句早退

**要求**：函数开头的校验用 `if (失败条件) { 处理; return }`，禁止用嵌套 if/else 包裹主流程。

```ts
// ✅
function handleSubmit() {
  const error = validate()
  if (error) { showError(error); return }
  try {
    await submit()
  } finally {
    submitting.value = false
  }
}

// ❌
function handleSubmit() {
  if (validate() === null) {
    await submit()
  } else {
    showError(validate())
  }
}
```

**检查点**：主流程缩进是否超过 2 层？错误分支是否都 return？提前 return 后副作用状态是否仍会复位（见规则八）？

### 规则二：校验抽成纯函数

**要求**：把"判断"从"执行"里拆出来，校验函数输入表单/数据，输出错误消息或 null，不碰 DOM、不调接口。

```ts
function validate(form: Form): string | null {
  if (!form.name.trim()) return '请填写姓名'
  if (!/^1\d{10}$/.test(form.phone)) return '手机号格式不对'
  return null
}
```

**检查点**：校验逻辑能否脱离组件单测？是否混入了 alert/router 等副作用？

### 规则三：自定义 Error + 结构化字段分流

**要求**：错误需要**跨层传播到统一错误边界**、或 catch 里出现字符串匹配时，定义 Error 子类并携带可序列化的结构化字段（`kind`/`code`）。同层消费的校验失败按规则五返回 Result，不要抛。

必须设置 `this.name`；编译目标为 ES5 时还要 `Object.setPrototypeOf(this, new.target.prototype)`，否则原型链断裂。

**分流以结构化字段为主、`instanceof` 为辅**：`instanceof` 在 iframe、微前端多 bundle 副本、错误被序列化或结构化克隆之后会失效，单靠它会把已知错误误判为未知错误。用归一化函数把外部错误收进统一形状。

```ts
type AppErrorKind = 'validation' | 'permission' | 'network'

class AppError extends Error {
  constructor(message: string, readonly kind: AppErrorKind) {
    super(message)
    this.name = 'AppError'
    Object.setPrototypeOf(this, new.target.prototype) // ES5 target 必需
  }
}

// 跨 realm / 序列化后 instanceof 会失效，用结构化字段归一化
function toAppError(error: unknown): AppError | null {
  if (error instanceof AppError) return error
  if (typeof error !== 'object' || error === null) return null
  if (!('kind' in error) || !('message' in error)) return null
  const { kind, message } = error
  if (typeof message !== 'string') return null
  if (kind !== 'validation' && kind !== 'permission' && kind !== 'network') return null
  return new AppError(message, kind) // 从结构化字段重建，不用 as
}

try {
  await submitOrder(form)
} catch (error) {
  const e = toAppError(error)
  if (!e) return reportUnexpected(error) // 未知错误兜底
  switch (e.kind) {
    case 'validation': return highlightField(e.message)
    case 'permission': return showNoPermission(e.message)
    case 'network': return showRetry()
    default: { const exhaustive: never = e.kind; return exhaustive }
  }
}
```

字段级信息（如 `field`、`requiredRole`）放在子类的可序列化 `meta` 上，归一化时一并重建，不要让分流依赖 `error.message` 的文本。

**检查点**：是否用 `error.message.includes(...)` 判断错误类型？是否只依赖 instanceof 分流？是否设置了 `name` 并在 ES5 目标下修复了原型链？是否有未知错误兜底？同层消费的校验失败是否误用了抛错？

### 规则四：判别联合代替布尔标志

**要求**：互斥状态用带 type/status 字段的联合类型，禁止用多个可选布尔字段建模。

```ts
// ✅
type LoadState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: Order[] }
  | { status: 'error'; message: string }

// ❌
interface State { isLoading?: boolean; isError?: boolean; data?: Order[]; error?: string }
```

**检查点**：是否存在"两个状态标志同时为 true"的非法组合可能？switch 是否有 never 穷尽检查？

### 规则五：Result 风格返回值

**要求**：预期内、且由调用方在当前层消费的失败（校验、业务码非 0、解析失败）返回 `{ ok: true, value } | { ok: false, error }`，不 throw。需要跨层到统一错误边界的失败按决策准则抛结构化 Error。异常只留给真正意外的情况。

```ts
function parseConfig(raw: string): Result<Config, string> {
  try {
    const parsed: unknown = JSON.parse(raw)
    if (!isConfig(parsed)) return { ok: false, error: '配置字段缺失' }
    return { ok: true, value: parsed }
  } catch {
    return { ok: false, error: 'JSON 解析失败' }
  }
}
```

**检查点**：catch 里是否在抛预期内的业务错误？调用方是否用 `if (!result.ok) return` 早退？这个失败是否真的需要跨层（若是，应改用规则三的结构化 Error）？

### 规则六：类型守卫与 unknown

**要求**：外部输入（API 响应、JSON.parse、localStorage）用 unknown 接收，通过类型谓词函数收窄，禁止 as 强转和 any。守卫必须校验字段**类型**，不能只检查字段存在。

```ts
function isOrder(value: unknown): value is Order {
  if (typeof value !== 'object' || value === null) return false
  if (!('id' in value) || !('amount' in value)) return false
  return typeof value.id === 'number' && typeof value.amount === 'number'
}

const data: unknown = await res.json()
if (!isOrder(data)) return showError('数据格式异常')
```

**检查点**：守卫是否验证了字段类型而非仅 `'field' in obj`？是否有 as SomeType 压报错？any 是否出现在边界解析处？

### 规则七：异步幂等守卫（缓存 Promise，而非布尔标志）

**要求**：只能执行一次的异步操作（全局初始化、连接建立、监听注册）必须缓存并复用同一个 Promise。布尔标志会破坏并发安全性：标志在 `await` 之前置位时，并发调用会拿到"假成功"直接返回，而初始化其实还没完成。

失败时清空缓存以允许重试；同步操作仍可用布尔标志。

```ts
// ✅ 异步操作：缓存 Promise
let initPromise: Promise<void> | null = null
function init(): Promise<void> {
  if (initPromise) return initPromise
  initPromise = connect().catch((error) => {
    initPromise = null // 失败回滚，允许重试
    throw error
  })
  return initPromise
}

// ❌ 并发调用不安全：第二次调用在 connect 完成前就返回
let initialized = false
async function initBad() {
  if (initialized) return
  initialized = true
  try { await connect() } catch (e) { initialized = false; throw e }
}
```

**检查点**：并发调用是否共享同一个 Promise（而非只共享布尔标志）？失败后缓存是否被清空以允许重试？调用方 await 之后是否能确定初始化已完成？

### 规则八：finally 复位副作用状态

**要求**：loading/submitting/uploading 等状态必须在 finally 复位，禁止在每个分支手动复位。

```ts
submitting.value = true
try {
  const res = await submitOrder(form)
  if (res.code !== 0) return showError(res.message)
  router.push('/success')
} catch (e) {
  showError('网络错误')
} finally {
  submitting.value = false
}
```

**检查点**：是否存在分支提前 return 导致状态未复位？规则一的早退示例是否也配了 finally？

### 规则九：switch 穷尽检查

**要求**：联合类型分支用 switch，default 用 never 做穷尽性检查。

```ts
switch (state.status) {
  case 'idle': return
  case 'loading': return showSpinner()
  case 'success': return render(state.data)
  case 'error': return showError(state.message)
  default: {
    const exhaustive: never = state
    return exhaustive
  }
}
```

**检查点**：新增联合类型成员时，编译器是否会在 default 报错？（需开启 TS strict）

### 规则十：边界解析一次，内部信任

**要求**：在 API 响应、URL 参数、环境变量、localStorage 入口做一次解析/校验，之后内部代码直接使用解析后的类型，不再重复防御性判断。

```ts
const EnvSchema = z.object({ API_URL: z.string().url(), TIMEOUT: z.coerce.number().positive() })
export const env = EnvSchema.parse(import.meta.env)
// 内部直接用 env.TIMEOUT
```

启动期配置解析属于 fail-fast 例外：解析失败是"程序无法运行"的意外，可以 throw；运行时用户输入仍按规则五返回 Result。

**检查点**：同一字段是否在多个使用点重复判断 undefined/格式？运行时输入是否误用了 fail-fast 的 throw？

### 规则十一：纯函数 + 薄壳

**要求**：业务计算写成纯函数（输入 → 输出），副作用（请求、存储、DOM）收在薄壳函数里。

```ts
function computeDiscount(items: CartItem[], coupon: Coupon | null): number { /* 纯 */ }

async function applyCoupon(couponId: string) {
  const coupon = await fetchCoupon(couponId)
  if (!coupon) return showError('优惠券不存在')
  discount.value = computeDiscount(cart.value, coupon)
}
```

**检查点**：核心计算能否脱离环境单测？

### 规则十二：错误边界只覆盖它能捕获的范围，并配全局兜底

**要求**：错误边界不是"任意层级统一出口"，各机制的能力边界如下：

| 机制 | 能捕获 | 捕获不到 |
| --- | --- | --- |
| React `ErrorBoundary` | 后代组件的 render / 生命周期 / constructor 抛错 | 事件处理器、`setTimeout`/Promise 异步代码、SSR、边界自身 |
| Vue `app.config.errorHandler` | 组件渲染、生命周期、watcher、同步事件处理器 | 异步回调、Promise rejection |
| 全局监听 | 上述漏网的运行时错误 | 已被内部吞掉的错误 |

必须三层组合：

1. **组件边界**：React `ErrorBoundary` / Vue `app.config.errorHandler` 负责降级 UI。
2. **全局兜底**：浏览器 `window.addEventListener('error' | 'unhandledrejection')`；Node `process.on('uncaughtException' | 'unhandledRejection')`。负责统一上报。
3. **显式处理**：事件处理器和异步流程里的预期错误，按决策准则用 Result 或结构化 Error 显式处理，不要指望边界自动捕获。

边界内按 `kind`/`code` 分流（见规则三），`instanceof` 仅作辅助；未知错误统一 `reportUnexpected()` 并展示降级 UI。

**检查点**：事件处理器/异步代码里的错误是否有显式处理或全局兜底？是否注册了全局 error/unhandledrejection 监听？是否有降级 UI？边界内是否只依赖 instanceof 分流？
