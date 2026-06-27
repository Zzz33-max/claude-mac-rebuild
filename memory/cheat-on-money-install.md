---
name: cheat-on-money-install
description: cheat-on-money 反诈副业技能安装记录
metadata: 
  node_type: memory
  type: reference
  originSessionId: a2ae7d2e-f64d-44a7-9433-85a9f4dd48cc
---

# cheat-on-money 技能安装

- **来源**: [XBuilderLAB/cheat-on-money](https://github.com/XBuilderLAB/cheat-on-money)
- **安装日期**: 2026-06-11
- **安装路径**: `~/.claude/skills/money-*/`（软链方式）
- **本地克隆**: `C:\Users\MyPC\aica\cheat-on-money\`

## 已安装子技能（6 个）

| 技能 | 功能 |
|------|------|
| `money-init` | 首次设置：创建个人 profile（技能/时间/资金/地区/露脸意愿）+ 状态文件 |
| `money-find` | 实时搜索 + 基于 profile 的反诈过滤 |
| `money-verify` | **核心**：验证某个副业机会是否靠谱/诈骗 |
| `money-plan` | 选定机会 → 行动计划 + 最小成本验证第一步 |
| `money-retro` | 复盘实际投入/收入 vs 预期，沉淀教训 |
| `money-status` | 随时查看看板 |

## 典型流程

1. "我想搞钱" → `money-init`（建 profile）
2. "帮我找机会" → `money-find`（实时搜索 + 反诈）
3. "XX 靠不靠谱？" → `money-verify`（验证）
4. "我选 XX，给个计划" → `money-plan`（计划 + 第一步验证）
5. 执行一段后 → `money-retro`（复盘）
6. 随时 → `money-status`（看板）

## 共享参考文档

在 `shared-references/` 目录下：
- `demand-signal-method.md` — 需求信号反推法
- `anti-scam-rubric.md` — 反诈评分卡
- `user-tiers.md` — 用户分层 T0-T3
- `opportunity-taxonomy.md` — 机会分类框架
