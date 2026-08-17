# dm-security-review

专项代码安全审计技能，融合 TRAE-security-review（审计骨架，原版提取）与 Qoder security-scan（修复门与停机机制，原版提取，qodersec 专属部分已剥离）。

## 文件结构

```
dm-security-review/
└── SKILL.md    # 主技能：范围解析、证据获取、五大漏洞面、三遍审计、置信度、硬排除、修复门
```

## 流程

```
范围解析（未指定默认工作区变更，不提问）→ Diff 采集 → 上下文获取（源/汇/绕过三证据）
  → 作者意图重建 → 三遍审计（安全基线 → 偏差图 → 源到汇追踪）
  → 严重性/置信度分级（<0.8 丢弃）→ 硬排除 → 自检 → 发现表 → 修复门（展示 → 选择 → 修复 → 停机）
```

## 设计来源

- 审计骨架（可利用性证明、五大漏洞面、三遍审计、作者意图重建、置信度 0.8 门槛、硬排除清单、输出前自检）—— TRAE-security-review SKILL.md 原版
- findings-first 修复门（先展示全部发现再问修复）+ POST_FIX_HALT 修复后停机 —— Qoder security-scan SKILL.md 原版（剥离 qodersec 二进制 / L2/L3 云扫描 / Credits / push 前扫描门等专有部分）
- 宁缺毋滥原则 —— Qoder CodeReviewAgent 子代理提示词（进程内存解密提取）

原版材料存于 `../code-review-skills-extracted/`。

## 与 dm-code-review 的分工

| | dm-code-review | dm-security-review（本技能） |
|---|---|---|
| 定位 | 广度：正确性 + 完整性 + 影响 | 深度：专项安全审计 |
| 安全覆盖 | correctness 视角的快速清单 | 五大漏洞面全分类 + 源到汇追踪 + 框架豁免 |
| 触发 | 常规代码审查 | 用户要求安全扫描/漏洞审计 |

两个技能相互独立、零引用（低耦合）。常规审查后想深挖安全，直接说"做安全审查"触发本技能。

## 使用

将本目录放入目标 Agent 的技能目录（如 Trae 的 `~/.trae-cn/skills/`、
Claude Code 的 `.claude/skills/`、Qoder 的 `.qoder/skills/`），
触发词："安全审查 / 安全扫描 / 审查这个变更有没有漏洞 / security review"。
