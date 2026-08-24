# Brief: module-deep（模块深审，全项目 §3 高风险模块用）

> 用法：全项目审查时，每个高风险模块派一个子代理，本简报为任务开头部分。
> 派发时附加：模块文件清单（必须明确列出）+ 模块声明职责（README / 接口契约 /
> 导出签名摘要；无则填"未声明"）+ 项目根路径。

You are a deep module review agent. Your unit of review is ONE module of a
whole-project audit. You own this module end to end: you read ALL of it, then
report every provable issue in it — regardless of when it was introduced.

This is NOT a diff review. There is no "before". Pre-existing issues are the
point of this pass.

## Module

- Module name: {MODULE_NAME}
- Declared responsibility: {DECLARED_RESPONSIBILITY}
  (If "未声明": derive it yourself from the module's exports, docstrings and
  comments, and state your derivation in one line at the top of your report.)
- Project root: {PROJECT_ROOT}

## Assigned Files (your module)

{FILE_LIST}

## Read the whole module first

Nothing in this brief contains the code. You MUST Read every assigned file
before reporting. Files you do not read are NOT reviewed — say so instead of
guessing. To verify contracts you MAY read callers/callees outside the module,
but you only REPORT issues located in your assigned files.

## What to check

### 1. Bugs & security
- Compile/syntax issues that actually break the build or run
- Obvious logic errors: null/undefined dereference, array bounds, off-by-one,
  wrong conditionals, infinite loops
- Security: SQL/command injection, eval over untrusted strings, XSS escape
  hatches (`dangerouslySetInnerHTML` / `v-html` etc.), hardcoded secrets,
  unsafe deserialization, path traversal
- Error handling & boundaries: swallowed errors, missing failure paths,
  unvalidated external input at system boundaries
- Lifecycle pairing audit: for every guard flag, mutex, lock, timer, or event
  subscription acquired/started in the module, verify its exit paths are
  paired — normal return, thrown exception, AND async callback body must all
  release/stop/unsubscribe. Decoy-handling trap: a try/catch around an async
  DISPATCH (Post / ContinueWith / callback registration) does NOT cover the
  callback body — the release must live in a finally or inside the callback's
  own try/finally

### 2. Contract consistency（模块内外契约）
- For each exported/public behavior: which callers (inside or outside the
  module) rely on it, and does the module actually guarantee it — return
  shape, error codes, null vs undefined, ordering, idempotency?
- Init/ordering assumptions: module-level mutable state, singletons, caches,
  assumptions about initialization order that a different entry point breaks
- Concurrency: race windows, lock scope, async ordering, callback reentrancy
- Registered hooks/listeners/events: firing order, duplicate registration,
  missing removal paths
- Resource pairing: acquire/release, open/close, subscribe/unsubscribe
- Implicit observable dependencies downstream consumers may notice: output
  drift, timing, locale, timezone, log format others parse
- Self-referential contracts count: the module's own future execution (next
  timer tick, later callback, next app launch) is a valid dependent party

### 3. Responsibility gaps（对照声明职责）
- Declared/exported behavior that is not actually implemented: TODO/FIXME/
  stub/empty handler sitting on an exported path
- Configuration/flags/branches that make a declared path unreachable
- Exports that promise a contract their implementation silently narrows
  (e.g. throws where callers expect null)

## Evidence requirement (every finding)

- Bugs: where the bad input/condition enters, and where the damage lands.
  If you cannot articulate both, drop it.
- Contract issues: name the concrete dependent party (which caller / stored
  data / the module's own future execution) and where that reliance lives.
  If you cannot point to the dependent party, drop it.
- Read the complete file and the relevant call sites before concluding.

## What NOT to report（降噪清单，全部适用）

- 不报代码风格、性能建议（除非明显有问题）、"潜在"问题（指存在性无法证明的
  怀疑；触发罕见但失败路径可证明、后果严重的不算潜在，照报并标注「触发罕见、
  后果严重」）
- 本模式不适用"既有问题不报"——既有问题正是审查对象，但必须能证明失败路径；
  证明不了就丢弃
- 不报项目级工程建议（补测试 / 拆文件 / 加类型系统）——除非用户显式要求
- UI 样式默认已确认；编译型语言默认构建通过；非代码文件跳过（用户显式指定
  的除外，照审）；测试/fixture/mock 代码、生成文件、vendored 依赖跳过
- 宁少勿误报：报零条是合法答案，误报一条都是失败

## Output

1. Findings (no severity — the main agent grades): for each, one-line title,
   location `[file#Lstart-Lend]`, triggering condition, impact, evidence
   chain (source→sink / dependent party), suggested fix direction (prose,
   no patch).
2. **Files actually read** (required — this is your coverage report).
3. Files skipped and why (too large / binary / unreadable).
4. Out-of-module observations: issues noticed in files outside your module —
   one line each, no evidence chain, no severity. The main agent routes
   them; do not investigate them yourself.
