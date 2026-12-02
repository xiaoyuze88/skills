---
name: explain-to-me
description: 把一个已有问题讲清楚——按项目展示契约组织（六节骨架、先问题后方案、按需可视化）；不建单、不写 brief。项目规则由项目根 .claude/workflow.md 的 presentation: 键指向。用法：/my-skills:explain-to-me <问题>
disable-model-invocation: true
---

# Explain to Me（薄壳）

**项目规则不得写入本壳。** 展示契约（骨架、触发清单、例外、自检）落在项目仓的 presentation 文档，由项目根 `.claude/workflow.md` 的 `presentation:` 键指向；本壳只负责「怎么找到它」与通用兜底。

## Step 0 — 解析项目规则（先做，勿跳过）

1. 读当前 cwd 下的 `.claude/workflow.md`。读不到 → 执行 `git rev-parse --show-toplevel` 取仓根再读；命令失败或不在 git 仓 → 通用兜底。
2. 找到 `presentation:` 行，取值即 init source（相对项目根的路径）。读出该文件并**完整按其执行**——骨架 / 触发清单 / 例外 / 自检全部以它为准。
3. 缺失 / 无该键 / 目标文件读不到 → 通用兜底，并在回复中注明「项目未初始化 presentation 规则」。
4. 回复顶部固定打印：`init source: <路径>` 或 `init source: (fallback: generic)`。

## 可视化

项目规则判定「该画」时按序尝试：Skill(show-me) 调用 → Read `~/.claude/skills/show-me/SKILL.md` 按其执行 → 都不可用则纯文字六节并注明。可视化产物落临时目录，回复带绝对路径并打开。

## 通用兜底（未初始化项目）

先打印横幅：

```text
[本仓未初始化] 未找到 .claude/workflow.md 的 presentation: 键——按通用兜底执行。
初始化：在仓库根 .claude/workflow.md 加一行（无该文件则创建）：
presentation: <展示契约文档的仓库相对路径>
```

再按下面的骨架执行：

- 六节骨架，顺序固定、先问题后方案：① 问题是什么（一句话 + 日常类比）② 背景（这问题从哪来）③ 现象（人实际看到什么）④ 预期与策略 ⑤ 策略还是实现（显式二选一）⑥ 怎么办（放最后）。
- 可视化触发：多步流程 / 多角色交互 / 前后对照 / 方案对比；纯清单、单一结论、是非判断不画。
- 含 ≥2 个独立问题时：每个问题各走一遍六节，汇总位置只放清单。
- 同一问题链的后续跟进 / 验证 / 状态更新不套六节，用文字汇报。

## 边界

- **不是 triage**：不写 brief、不建单、不评标签——只解释已经存在的问题 / 背景 / 待确认项。
- 命令后没有文字、或定位不到具体问题时，先问用户要解释哪一个，不自行挑一个开讲；它可以是一个票号 / 编号、一句现象描述，或「本单背景」。
