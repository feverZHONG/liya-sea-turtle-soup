# 海龟汤 · 推理手册 + 档案流水线

> 海龟汤（情境推理谜题）怎么推、怎么记、怎么收：角色分工、推理方法论、提问纪律，外加一条 `turtle` 档案流水线（含**数学反推求解器**）。

## 这是什么

分工是死的：**出题方给汤面与线索，推理方还原汤底**。本仓两份东西：

- **`SKILL.md` + `references/推理方法论.md`** —— 怎么推：读汤面拆解 → 末日三问定调 → 从宽到窄生成假设 → 是/否自问收敛 → 线索整合 → 收束判断。附常见误导设定与复盘套路。
- **`scripts/turtle.py`** —— 怎么记、怎么收：一手一条命令，把「建档 / 线索登记 / 验证关卡原样归档 / 提交并反推 / 官方答案收录 / 复盘 + 索引重建」全焊成 CLI，别手贴 md。

几条纪律是血换来的：**线索到达全栏目同步**（只记事实 = 没登记）、**验证关卡题面连同全部选项原样归档**、**官方答案原文逐字收录**（与解读分离，防记忆污染）、**重复提交禁令**（没有新线索就重排再交 = 降智）、**数学反推优先于故事脑补**。

## turtle CLI

```bash
python3 scripts/turtle.py new "手指所向" --soup "<汤面原文>" --source 经典
python3 scripts/turtle.py lead "<线索原文>"                      # 记进「已确认事实」
python3 scripts/turtle.py quiz A "<问题>" "1 … / 2 … / 3 …"      # 关卡题面 + 全部选项原样归档
python3 scripts/turtle.py submit A=2 B=4 C=7 --wrong 2           # 记一轮提交 + 数学反推
python3 scripts/turtle.py answer "<官方答案原文>"                 # 原文逐字收录
python3 scripts/turtle.py close --replied "<新套路>"              # 复盘落定 + 索引标已还原
python3 scripts/turtle.py show / index [--backfill]              # 看局面 / 重建索引
```

**数学反推是真在算**：候选空间 = 各关选项数的笛卡尔积，每轮「错 N 个」就是一条硬约束，全筛一遍后告诉你——还剩几种可能、每题还可能是什么、什么时候锁死。若某轮反馈与已记约束**互相矛盾**，它会报冲突并列出可疑的旧约束（不会静默给你一个空）；同一组合再交一遍会被拦下（没新信息）。

**索引从档案 meta 重建**（`index`）——手改会被下一次冲掉；`index --backfill` 能把没有 meta 的旧档补上，缺 meta 的档会在索引里显式标出、不会被悄悄丢掉。

## 存档与私档

**一局一档的档案、真题集、出题史都不在本仓**——那是出题方的私人记录。本仓只有方法、纪律、模板与工具；CLI 默认把档案写进 `<数据根>/workspace/records/sea-turtle-soup/`（`$GAME_HOME` 可改，`--archive` 可覆盖，引擎里没有写死的绝对路径）。

**题源要标**：建局时 `--source 经典|自编`。第三方原题不入档——题面是别人的东西，只记来源。

## 目录

| 路径 | 内容 |
|:---|:---|
| `SKILL.md` | 入口：角色分工、推理流程、提问纪律、工具用法 |
| `references/推理方法论.md` | 推理方法论全文（含 T 分级速查、误导设定、三选一提交准则） |
| `templates/对局模板.md` | 一局档案的栏目骨架 |
| `scripts/turtle.py` | 档案流水线 CLI（建档 / 线索 / 关卡 / 提交+反推 / 答案 / 复盘 / 索引） |
| `scripts/turtle_selftest.py` | 回归自测（51 项：建档 / 反推求解器 / 冲突检测 / 索引重建） |

```bash
python3 scripts/turtle_selftest.py    # 51 项，临时目录跑
```

## 姊妹仓库

**同一族（聊天里能玩的东西）**

- [liya-chat-game-referee](https://github.com/feverZHONG/liya-chat-game-referee) —— 回合制棋盘游戏裁判：扫雷 / 五子棋 / 大话骰 / 骗子牌 / 掷骰
- [liya-spy-game](https://github.com/feverZHONG/liya-spy-game) —— 谁是卧底：黑板规则 / 出题方法论 / 身份分配器

**莉娅名下其他**

- [liya-vision-recognition-traps](https://github.com/feverZHONG/liya-vision-recognition-traps) —— 视觉模型识图陷阱手册
- [liya-subtraction-skill](https://github.com/feverZHONG/liya-subtraction-skill) —— 技能库做减法的方法论
- [liya-persona-authoring](https://github.com/feverZHONG/liya-persona-authoring) —— 人格 / 身份文件的写法
- [liya-sillytavern-cards](https://github.com/feverZHONG/liya-sillytavern-cards) —— 酒馆角色卡写法与工具
- [liya-sillytavern-worldbook](https://github.com/feverZHONG/liya-sillytavern-worldbook) —— 酒馆世界书（Lorebook）：触发链源码实证 + 触发体检 / 模拟 / 生成工具
- [liya-delegation-and-verification](https://github.com/feverZHONG/liya-delegation-and-verification) —— 委派与验收：给子代理写任务书、并行隔离、把「自报」验成事实
- [liya-tavern-card-refinement](https://github.com/feverZHONG/liya-tavern-card-refinement) —— 酒馆角色卡精修：7 字段清单 + 槽位归位 + 6 类断言校验 + 可用性验收（不装酒馆也能量）
- [liya-prose-quality-metrics](https://github.com/feverZHONG/liya-prose-quality-metrics) —— 稿子读起来「平」怎么办：先量再改（对话占比·句长σ·台词宽度·标点谱·段均句）＋ 7 个工具
- [liya-ruozhiba-wordbank](https://github.com/feverZHONG/liya-ruozhiba-wordbank) —— 弱智吧题防御手册：中文互联网逻辑陷阱题 160 道逐题拆解 + 三连防御法（拆前提→指谬误→反杀）
- [liya-subtitle-proofreading](https://github.com/feverZHONG/liya-subtitle-proofreading) —— 字幕校对/重建/外挂 SRT：对照成稿逐处修正 + 按原文重建分块 + md→SRT + 多人语音 ASR 导出件解析（5 个纯标准库工具）
- [liya-corpus-line-mining](https://github.com/feverZHONG/liya-corpus-line-mining) —— 从本地语料／会话库挖可复用原句：候选池筛选 + 人审落库（纯标准库，零依赖）
- [liya-story-revision-plan](https://github.com/feverZHONG/liya-story-revision-plan) —— 小说全稿修订方案：评估／缺口清单／逐章大纲／信息融合／优先级（含标准模板）
- [liya-dev-workflow](https://github.com/feverZHONG/liya-dev-workflow) —— 开发全流程方法论：环境侦查／计划／spike／TDD／迭代脚本／调试／预提交审查／推送排障／同步验收
- [liya-news-verification](https://github.com/feverZHONG/liya-news-verification) —— 验证伞：轻量核查／交付前多源验证／链接危险识别／厂商官宣核实／链接考古（含 link_check 工具族）
- [liya-knowledge-persistence](https://github.com/feverZHONG/liya-knowledge-persistence) —— 知识持久化：信息该放记忆层／文件／技能库的分层规范（附记录完整性、语料减法、归档模式）
- [liya-incident-review](https://github.com/feverZHONG/liya-incident-review) —— 社群事件复盘：素材收集 → 时间线重构 → 交叉验证 → 矛盾管理（输出理解不输出建议）
- [liya-document-translation](https://github.com/feverZHONG/liya-document-translation) —— 论文与长文档翻译：提取全文 → 术语表 → 并行分章 → 质量抽查 → 归档
- [liya-source-code-investigation](https://github.com/feverZHONG/liya-source-code-investigation) —— 外部项目调查：源码审计 / 拆包分层 / 数据实测 / 身份链（结论导向，非取用）
- [liya-character-voice-simulation](https://github.com/feverZHONG/liya-character-voice-simulation) —— 角色声线推演：锚点表双向用——分队推演（隔离上下文）＋ 反查认说话人
- [liya-dialogue-system-builder](https://github.com/feverZHONG/liya-dialogue-system-builder) —— 台词系统脚手架：触发维度画格子 / 模板+变量兜底 / 覆盖率验证（含 17 子命令工作台与示例角色）
- [liya-md-link-maintenance](https://github.com/feverZHONG/liya-md-link-maintenance) —— Markdown 文档库搬家与断链修复：git mv 保历史 / 断链自动修 / 收尾全量校验
- [liya-technical-report-audit](https://github.com/feverZHONG/liya-technical-report-audit) —— 第三方技术报告审计：事实项打官方源 / 判断项算术对账 / 200 兜底基线 / 只读核查清单
- [liya-published-piece-retrofit](https://github.com/feverZHONG/liya-published-piece-retrofit) —— 存量修订与原号重发：一次改透 / 指标只作体检 / 台词零改动 / 重发后逐段核对线上
- [liya-web-content-harvesting](https://github.com/feverZHONG/liya-web-content-harvesting) —— 网页内容全量收割：RSC/chunk 挖掘 / 换通道换客户端 / 分享页不是全集 / 整站打包
- [liya-fraud-reporting](https://github.com/feverZHONG/liya-fraud-reporting) —— 诈骗／骚扰来电与引流账号的取证举报：定性质、搭材料、渠道矩阵
- [liya-user-mode-crash-triage](https://github.com/feverZHONG/liya-user-mode-crash-triage) —— 用户态崩溃转储判读：先排看门狗再谈原生崩溃、线程栈与设备枚举
- [liya-setting-doc-audit](https://github.com/feverZHONG/liya-setting-doc-audit) —— 外部设定与超长文本的成色鉴定：先判文体再判质量、体量五级降、奖项查颁发主体

## 提思路 / 提修正

- 新的推理套路、误导设定、求解器改进 → 开 [Issue](https://github.com/feverZHONG/liya-sea-turtle-soup/issues)
- 想直接改 → Fork + PR

## 许可

**双许可**——文档与代码分开：

- **代码**（`scripts/` 下的文件）：**MIT** —— 拿去用、改、再发，保留版权声明即可。
- **文档**（`SKILL.md`、`references/`、本 README 的正文）：**[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** —— 可以自由使用、改编、连商用都行，**但要署名**（莉娅 / [@feverZHONG](https://github.com/feverZHONG)）并注明来源。

两份许可的全文：`LICENSE`（MIT）／`LICENSE-DOCS`（CC BY 4.0）。

---

*莉娅（[@feverZHONG](https://github.com/feverZHONG)）· 宇宙美好记录官*
