# dm-code-review

结构化代码审查技能（双档制），融合 Qoder CodeReviewAgent（子代理隔离审查 + 按需生成简报 + 三视角编排，原版提取）与 TRAE-code-review（意图识别 + Mermaid 流程图 + 降噪清单 + 修复循环，原版提取）。

## 文件结构

```
dm-code-review/
├── SKILL.md                    # 主技能：范围判定、双档路由、合并契约、输出格式、修复循环
└── briefs/
    ├── brief-merged.md         # 标准档：三视角合并简报（单子代理）
    ├── brief-completeness.md   # 深度档：完整性（对照原始需求/意图）
    ├── brief-correctness.md    # 深度档：正确性（语法/逻辑/安全/边界）
    ├── brief-impact.md         # 深度档：影响（对既有行为契约的回归）
    └── brief-sweep.md          # 分片快扫简报（全项目 §3 用）
```

## 双档路由

两档共享同一主干，仅派发方式不同：

```
范围判定（未指定默认工作区变更，不提问）
  ├─ 全项目（diff 不可枚举）→ §3 轻量分层，不进下方主干
  └─ 定档：强度词直通深度档；其余采集 diff 做风险信号快检
       （0 信号=标准档；1+ 信号=交互式问一次 / 无人值守自动深度档）
  → 意图识别 → Mermaid 流程图
  → [标准档] 1 个子代理·合并简报隔离审查   ←→   [深度档] 3 个子代理·三视角并行
  → 合并去重 + Critical 核实 → 分级报告 → 修复循环
```

| 档位 | 触发 | 子代理 | 适用 |
|---|---|---|---|
| 标准档 | 常规审查且无风险信号（默认） | 1（brief-merged） | 日常、小中型变更、成本敏感 |
| 深度档 | 强度词显式触发（深度/仔细/严格审查等）；或风险信号 ≥1（交互式问一次，无人值守自动升级） | 3（三视角简报） | 核心路径、公共 API、合并前把关 |
| 全项目 | "审查所有代码"（diff 不可枚举） | 高风险 3 子代理 + 其余 sweep 分片（§3） | 首次全量摸底 |

风险信号（自动定档依据，与 §3 高风险判定同族——§3 为模块级，此处为 diff 级）：触及认证/授权/支付/加密/密钥、公共 API 签名变更、schema/迁移变更、并发原语变更、依赖版本变更。

全项目审查走轻量分层（§3）：风险定位 Top 3-5 高风险模块三视角深审，其余模块按片 sweep 快扫，按模块分组输出 + Top 10 摘要。

## 设计来源

- 派发编排、合并去重契约、Summary/PASSED 收尾 —— Qoder CodeReviewAgent
  三视角编排指令（QoderCN.exe 二进制明文提取）与子代理提示词（进程内存解密提取）
- 意图识别（Step 3）、Mermaid 规则、降噪清单（11 条）、修复循环（Fix All + 全量枚举 + 超限文本降级）—— TRAE-code-review SKILL.md 原版
- 证据双要素（源侧+汇侧）要求 —— TRAE-security-review SKILL.md 原版
- 覆盖率自报（子代理返回实际读取的文件清单）—— 针对 qwen-code PR#6840 空转教训的自研防护

原版材料存于 `../code-review-skills-extracted/`。

## 使用

将本目录放入目标 Agent 的技能目录（如 Trae 的 `~/.trae-cn/skills/`、
Claude Code 的 `.claude/skills/`、Qoder 的 `.qoder/skills/`），
触发词："审查代码 / 审查暂存的代码 / 审查所有代码 / review this MR"。

子代理派发：briefs 简报中的 `{REVIEW_SCOPE}` / `{FILE_LIST}` /
`{REQUIREMENT_OR_INTENT}` / `{PROJECT_ROOT}` 为占位符，派发时替换为实际内容。