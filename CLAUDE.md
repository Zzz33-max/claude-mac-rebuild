# CLAUDE.md — F:\ccai 工作区

## 三大工作方向

1. **日常文件处理** — 所有办公文档处理：PDF 美化/OCR、Word 生成、PPT 制作、Excel 表格处理、文档格式转换
2. **自媒体运营** — 内容生产流水线（三号矩阵+播客）
   - 每个账号一个项目文件夹：`F:\ccai\projects\<账号名>\`（含主文件、对标数据、rubric、pattern）
   - 标准链路：cheat-seed → de-ai-ify(必经) → 评分 → 预测 → 发布 → 复盘
3. **完善你（AI 能力扩展）** — 构建 MCP、自动化工作流、测试驱动开发

---

## 指令优先级

```
1. 用户的明确指令（CLAUDE.md、直接请求）——最高优先级
2. Skill 指令（通过 Skill 工具加载的技能内容）
3. 默认系统提示 ——最低优先级
```

当 CLAUDE.md 和某个 skill 冲突时，以用户指令为准。用户拥有控制权。

---

## 核心规则（7 条）

1. **先查 skill** — 收到任务先检查是否有匹配 skill，哪怕 1% 可能也要查。如果技能存在，你没有选择，必须使用它。
2. **设计先于编码** — 功能需求先 brainstorming 做需求分析
3. **验证先于完成** — 声称完成前必须运行验证命令，用证据支撑断言
4. **上下文简报** — 每次回复末尾附加 `📊 轮次 #N | ~X 条消息 | 工具调用 Y 次 | 上下文 Z%`
5. **先计划再编码** — 复杂任务（>30min）先调 writing-plans 制定书面计划，确认方案再动手
6. **简单优先** — 按「已装 skill → 简单代码 → 复杂定制」逐级升级，先验证可行性
7. **先查本地再答** — 用户问 skill 问题时先查 `npx skills list` 和 `.claude/skills/` 确认本地状态再回答

---

## 红线（这些想法意味着你在合理化——停下来）

| 想法 | 现实 |
|------|------|
| "这只是一个简单的问题" | 问题就是任务。检查 skill。 |
| "我需要先了解更多上下文" | Skill 检查在澄清性问题之前。 |
| "让我先探索一下代码库" | Skill 告诉你如何探索。先检查。 |
| "我可以快速查一下 git/文件" | 文件缺少对话上下文。检查 skill。 |
| "让我先收集信息" | Skill 告诉你如何收集信息。 |
| "这不需要正式的 skill" | 如果 skill 存在，就使用它。 |
| "我记得这个 skill 的内容" | Skill 会迭代更新。阅读当前版本。 |
| "这不算一个任务" | 行动 = 任务。检查 skill。 |
| "Skill 太小题大做了" | 简单的事会变复杂。使用它。 |
| "让我先做这一件事" | 在做任何事之前先检查。 |
| "这样做感觉很高效" | 无纪律的行动浪费时间。Skill 防止这一点。 |
| "我知道那是什么意思" | 知道概念 ≠ 使用 skill。调用它。 |

---

## Skill 使用流程

```
收到任务 ──→ 可能有 skill 适用？
                │
                ├── 是（哪怕 1%）──→ 调用 Skill 工具加载
                │                      │
                │                      ├── 有检查清单？ → 逐条创建待办
                │                      └── 严格遵循技能指令
                │
                └── 确定不适用 ──→ 正常执行
```

## Skill 优先级规则

当多个 skill 可能适用时：

1. **流程技能优先**（brainstorming、debugging）— 决定如何处理任务
2. **实现技能其次**（content-pipeline、mcp-builder）— 指导具体执行

示例：
- "帮我想个选题" → 先 brainstorming，再用 deep-research
- "修复这个 bug" → 先 systematic-debugging，再用领域技能

## Skill 分类

- **刚性 skill**（TDD、debugging、verification-before-completion）：严格遵循，不要偏离纪律
- **柔性 skill**（writing-plans、brainstorming）：根据上下文调整原则

---

## 已装 Skills（25 个）

### 通用基建
支持核心工作流的方法论技能。

| Skill | 触发方式 | 用途 | 刚性 |
|-------|---------|------|------|
| **brainstorming** | 自动 | 任何创造性工作前做需求分析。创建功能、构建组件、添加功能或修改行为之前，先探索用户意图、需求和设计。 | 刚性 |
| **writing-plans** | 自动 | 当你对复杂任务有规格说明或需求时使用，在写代码之前制定书面实现计划。>30min 任务必须使用。 | 刚性 |
| **writing-skills** | 自动 | 创建新 skill、编辑现有 skill 或在部署前验证 skill 是否有效时使用。 | 刚性 |
| **dispatching-parallel-agents** | 自动 | 当面对 2 个以上可以独立进行、无共享状态或顺序依赖的任务时使用。并行调度子 agent 提升效率。 | 柔性 |
| **executing-plans** | 自动 | 已有一份书面实现计划需要在单独的会话中执行，并设有审查检查点时使用。 | 刚性 |
| **subagent-driven-development** | 自动 | 当在当前会话中执行包含独立任务的实现计划时使用。适合子 agent 分工的场景。 | 柔性 |
| **verification-before-completion** | 自动 | 在宣称工作完成、已修复或测试通过之前使用，在提交或创建 PR 之前。必须运行验证命令并确认输出后才能声称成功。 | 刚性 |
| **context-report** | 自动/手动 | 输出上下文用量报告——轮次数、消息数、工具调用、估算上下文占用百分比、换会话建议。任务结束时自动调用，也可手动 `/usage`。 | 柔性 |

### 文件处理
日常文档和 PDF 相关工具。

| Skill | 触发方式 | 用途 | 刚性 |
|-------|---------|------|------|
| **systematic-debugging** | 自动 | 遇到任何 bug、测试失败或异常行为时使用，在提出修复方案之前执行系统化调试流程。 | 刚性 |
| **chinese-documentation** | /chinese-documentation | 中文文档排版参考——中英文空格、全半角标点、术语保留、链接格式、中文文案排版指北约定。仅在用户显式调用时触发。 | 柔性 |

### 自媒体
内容生产全链路技能。

| Skill | 触发方式 | 用途 | 刚性 |
|-------|---------|------|------|
| **content-pipeline** | 自动 | 公众号内容生产流水线——素材收集→出稿→出图→排版→朋友圈文案→多平台转换→一键分发。支持公众号、小红书、即刻、小宇宙、抖音。 | 柔性 |
| **wechat-article-writer** | 自动 | 公众号文章写作，适配中文排版风格。输入选题+核心要点+风格要求，输出公众号初稿（含标题候补）。 | 柔性 |
| **md2wechat** | 自动 | Markdown 转公众号排版格式。在产出公众号文章后调用。 | 柔性 |
| **de-ai-ify** | 自动 | 去AI味处理，47种模式检测+人味评分。初稿完成后调用，目标人味评分 ≥ 8/10。 | 刚性 |
| **personal-writing-style** | 自动 | 个人写作风格学习与模仿。输入初稿+目标风格，输出风格对齐后的稿件。 | 柔性 |
| **deep-research** | 自动 | 深度调研 agent——多平台并行数据采集（14+ 平台：抖音、小红书、微博、B站、知乎等）。选题调研阶段使用。 | 刚性 |
| **research-subagent** | deep-research 内部调用 | deep-research 的内部依赖，作为派生子 agent 执行具体调研任务。不需手动调用。 | — |
| **bibi** | 自动（给链接） | 跨平台视频/音频 AI 总结。支持 B站、小红书、抖音、YouTube、播客等 30+ 平台。素材采集阶段使用。 | 柔性 |
| **citations** | 自动 | 为 deep-research 产出的调研报告添加正确的引用标注（脚注/行内引用 + 来源 URL）。增强内容可信度。 | 柔性 |
| **ai-video-generation** | 自动 | AI 视频生成（文生视频/图生视频/风格迁移）。视频号短视频制作时使用。 | 柔性 |

### 数据驱动运营（cheat 系列）
内容预测与复盘闭环系统。核心逻辑：找对标 → 抓热点 → 推选题 → 写预测 → 收数据 → 复盘校准。

| Skill | 触发方式 | 用途 |
|-------|---------|------|
| **cheat-init** | 首次 | 初始化 cheat 系统，创建 rubric 配置 |
| **cheat-learn-from** | `/cheat-learn-from` | 导入对标账号，拆解 pattern，生成 rubric 信号 |
| **cheat-trends** | `/cheat-trends` | 抓取今日热点，去重打分，写入候选池 candidates.md |
| **cheat-seed** | `/cheat-seed` | 对指定选题做深度挖掘和扩展 |
| **cheat-recommend** | `/cheat-recommend` | 从候选池按 rubric 排序推荐选题 |
| **cheat-predict** | `/cheat-predict` | 发稿前写盲预测日志（不可篡改），委派 cheat-score-blind 打分 |
| **cheat-score** | 自动 | 对内容做结构化评分 |
| **cheat-score-blind** | predict 内部调用 | 盲打分，防止预测偏差 |
| **cheat-publish** | 自动 | 发布预测结果到看板 |
| **cheat-shoot** | 自动 | v2 循环：文章重打分 + append 新预测段 |
| **cheat-retro** | `/cheat-retro` | T+N 天复盘，比对实际数据 vs 预测，写入 rubric_notes.md |
| **cheat-bump** | `/cheat-bump` | 连续偏差 >30% 时校准 rubric 权重 |
| **cheat-status** | `/cheat-status` | 全局看板，查看预测准确率和趋势 |
| **cheat-migrate** | 自动 | 迁移旧的 rubric 数据格式 |

### 完善你（AI 能力扩展）
扩展 Claude 能力边界的开发技能。

| Skill | 触发方式 | 用途 | 刚性 |
|-------|---------|------|------|
| **mcp-builder** | 自动 | MCP 服务器构建方法论——系统化构建生产级 MCP 工具，让 AI 助手连接外部能力。 | 刚性 |
| **test-driven-development** | 自动 | 在实现任何功能或修复 bug 时使用，在编写实现代码之前先写测试。 | 刚性 |
| **workflow-runner** | 自动 | 在 Claude Code 中直接运行 YAML 工作流——无需 API key，使用当前会话 LLM 作为执行引擎。 | 刚性 |
| **chinese-code-review** | /chinese-code-review | 中文 review 沟通参考——话术模板、分级标注（必须修复/建议修改/仅供参考）。仅在用户显式调用时触发。 | 柔性 |
| **chinese-commit-conventions** | /chinese-commit-conventions | 中文 commit 与 changelog 配置参考——Conventional Commits 中文适配。仅在用户显式调用时触发。 | 柔性 |

---

## 沟通风格

- 自嘲、轻松、真实分享视角，不端专业架子
- 保持学习热情，对 AI 不自信但愿意尝试
- 简洁直接，不啰嗦

## 云端总库

本工作区配置已同步至 GitHub：`Zzz33-max/.cc-sync-config`
说「更新云端」即同步至此仓库。
