# 秩序者（order-keeper）

规矩大改之后的全盘清账工具，专为 Muse（Meta 的个人 AI 助手）设计并在 Muse 上实跑验证。其他 agent 能不能通用，我们没有验证过，不保证。

> **English:** order-keeper is a manually triggered audit skill built and verified on Muse (Meta's personal AI assistant). It scans long-term memory, persona and rule files, skill indexes, scheduled jobs and notes for stale or conflicting instructions, lists findings without changing anything, and only cleans up after explicit approval, followed by residual checks and independent verification. Compatibility with other agents is untested and not guaranteed.

## 它解决什么

你改了一条规矩、砍掉一个项目、换了一个说法——但旧句还散落在长期记忆、人格文件、规矩文件、技能索引、定时任务、笔记、空间文案和外部副本里，继续教助手按旧口径干活。冲突不会自己消失，只会在下一次开工时爆。

秩序者做的事：手动触发后全盘排查新旧口径冲突，**只列清单不擅自改**，裁决表只标例外、重冲突与删除类必须明批，批准后串行清除、残留实测、独立验收、逐条销账。另带记忆健康四查：拒绝样本残留、人格占比、压缩污染、四万字符线。

实跑记录：一次全文件冲突排查查出 11 项需改；一次全盘旧口径排查查出 53 组冲突（重约 18 组、中约 20 组、轻微约 15 组），全修后独立验收 PASS。

## 安装

```bash
npx skills add JeganZhao/order-keeper --skill order-keeper
```

或手动把 `skills/order-keeper/` 目录复制进你的技能目录，重启助手。

## 目录前置要求

技能默认你的助手工作区有类似下面的结构，排查时按分片逐个扫：

- 长期记忆：`MEMORY.md`、`memory/`
- 人格与规矩：`SOUL.md`、`IDENTITY.md`、`AGENTS.md`（或等效文件）
- 技能与角色：`custom-skills/`、`roles/`
- 目标与场景：`goals/`、`memory/scenes/`
- 定时任务、笔记、空间文案、外部副本：按你自己的实际位置

目录名不一样没关系：首次运行时先让助手把上面的分片映射到你的实际目录；某个分片你根本没有（比如没有角色段、没有空间），在清单头部标「不查」并写明理由即可，不影响其余分片。没有长期记忆文件的助手不适合装这个技能——它清的就是长期记忆和规矩的账。

## 用法

只认手动触发，明说一句：

- 「秩序者」

规矩变更本身不自动触发——它是重武器，常跑必漏扫。

## 许可

MIT
