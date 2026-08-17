# dm-skills

面向 AI 编程 Agent（Trae、Claude Code、Qoder 等）的技能集合。

技能设计来源：从 Trae CN 与 Qoder 的官方实现中原版提取（二进制明文 / 进程内存解密），融合两家所长后按统一哲学重构。

## Skills 一览

| 技能 | 简介 | 触发词示例 |
|---|---|---|
| [dm-code-review](./dm-code-review) | 结构化代码审查（双档）：标准档单子代理 / 深度档三视角并行 | "审查代码 / 深度审查 / review this MR" |
| [dm-security-review](./dm-security-review) | 专项安全审计：五大漏洞面 + 源到汇追踪 | "安全审查 / security review" |

## dm-code-review

结构化代码审查技能，融合 TRAE-code-review（意图识别 + Mermaid 流程图 + 降噪清单 + 修复循环）与 Qoder CodeReviewAgent（子代理隔离审查 + 按需生成简报 + 三视角编排）。

**双档路由**（范围优先于强度）：

| 档位 | 触发 | 子代理 |
|---|---|---|
| 标准档 | 常规审查且无风险信号（默认） | 1（三视角合并简报） |
| 深度档 | 强度词（深度/仔细/严格审查等）；或风险信号 ≥1（问一次，无人值守自动升级） | 3（三视角并行） |
| 全项目 | "审查所有代码"（diff 不可枚举） | 高风险三视角 + 其余分片快扫 |

风险信号：触及认证/支付/加密、公共 API 签名变更、schema/迁移、并发原语、依赖版本。

**共享主干**：范围判定 → 采集 diff → 意图识别 → Mermaid 流程图 → 派发子代理 → 合并去重 + Critical 核实 → 分级报告 → 修复循环。

详见 [dm-code-review/README.md](./dm-code-review/README.md)。

## dm-security-review

专项代码安全审计技能，融合 TRAE-security-review（审计骨架）与 Qoder security-scan（修复门与停机机制）。

**统一流程**：

```
范围解析 → Diff 采集 → 上下文获取（源/汇/绕过三证据）
  → 作者意图重建 → 三遍审计（安全基线 → 偏差图 → 源到汇追踪）
  → 严重性/置信度分级（<0.8 丢弃）→ 硬排除 → 自检 → 发现表 → 修复门
```

与 dm-code-review 分工：code-review 做广度常规审查（安全仅快速清单），security-review 做深度专项审计。两者相互独立、零引用，常规审查后想深挖安全，直接说"做安全审查"触发安全技能。

详见 [dm-security-review/README.md](./dm-security-review/README.md)。

## 安装使用

将对应技能目录复制到目标 Agent 的技能目录：

- Trae：`~/.trae-cn/skills/`
- Claude Code：`.claude/skills/`
- Qoder：`.qoder/skills/`

例如安装全部技能：

```bash
cp -r dm-code-review dm-security-review ~/.trae-cn/skills/
```

## License

[MIT](./LICENSE)
