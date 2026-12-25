---
name: spatio-temporal-analysis
description: 当用户提到“时空分析”“深度研究”“研究一下这个产品/公司/技术”“调研一下”“竞品分析”“帮我摸清楚”“帮我搞懂”“帮我做个 deep research”，或丢来一个产品、公司、概念、技术、人物名称要求系统性研究其来龙去脉与竞争位置时使用；产出含时间维度叙事、空间维度对比、争议校验与时空融合洞察的 Markdown/HTML 研究报告与项目目录。不要用于简单名词解释（只问“XX 是什么”且无研究意图）、代码调试与工程排错、数据分析报表、公众号写作、学术文献综述与论文代写、纯标题摘要生成
version: 1.1.0
---

# spatio-temporal-analysis

## 是什么

本技能把产品、公司、概念、技术或人物作为研究对象，沿时间与空间两个主维度完成系统性研究，并用争议维度校验反方证据，最终交付排版报告。方法论源自数字生命卡兹克提出的时空分析法，融合历时—共时分析、纵向—横截面研究设计与案例研究法

| 要素 | 说明 |
| --- | --- |
| 输入 | 研究对象名称与类型（产品/公司/概念/技术/人物）；可选研究动机与特别关注点 |
| 输出 | 默认生成在 Agent 当前工作目录下的 `[topic]-[YYYYMMDD-HHmmss]/` 项目目录：`meta.json`、`sources/` 采集稿（temporal/spatial/debate）、`drafts/` 分章草稿与采集复盘、`output/report.md` 与 `output/report.html`；HTML 内容优先、轻样式，适配深色模式与 A4 打印 |
| 角色 | 用户提出对象与关注点并验收；Agent 负责采集、分析、写作、生成与质检 |
| 调用方式 | 模型按 description 自动触发；运行时支持时，用户也可显式输入 `/spatio-temporal-analysis` 调用；保留 description 用于技能发现 |
| 工具/资源 | `scripts/project_manager.py` 建项目/刷新状态/列出/清理；`scripts/generate_html.py` Markdown→HTML；`scripts/check_report.py` 分章字数、报告结构、采集稿字段与套话机检；`references/schema.json` 采集与对比结构；`references/采集提示词.md` 三类采集子 Agent 的简报模板与串行回退；`references/写作指南.md` 文风、篇幅、结构与类型适配；`references/质检清单.md` 人工质检项 |
| 状态 | pending → collecting → writing → completed |

**连接关系**：对象确认 → 项目初始化（pending）→ 三维采集（collecting；无子 Agent 时串行）→ 充分性自检与补搜 → 分章草稿（writing）→ 合并生成 → 机检与人检 → 交付（completed）；`meta.json` 记录状态，`drafts/` 承载分章草稿与采集复盘，脚本承担目录管理、格式转换与机械校验，参考资料只在对应步骤读取

## 为什么

帮用户与团队在立项、选型、投资、合作或内容创作前，看清一个对象的来龙去脉与竞争位置

- **场景**：当需要判断一个产品/公司/概念/技术/人物“值不值得跟、为什么是它、接下来会怎样”时，包括竞品分析、技术选型和尽职调查
- **问题**：单次搜索或百科式概述只有结论没有过程；信息不辨一手二手，关键判断无法追溯；每次研究的目录、结构和交付格式各不相同，字数与章节要求靠肉眼核对
- **价值**：深度（历史与竞争双维）、可追溯（信息来源与机检）、一致（固定目录、流程与质检）

## 怎么做

先填“是什么、为什么”，再定“约束、规则”，然后按 P→D→C→A 推进（约束与规则见文末）

### 流程

**P 计划**

整体终态条件：`output/report.md` 与 `output/report.html` 存在且非空，`meta.json` 的 `status=completed`；`python "<技能目录>/scripts/check_report.py" "<项目目录>"` 退出码 0 且输出 `错误: 0`；`references/质检清单.md` 人工项逐条核对并在交付说明写明结果或不适用原因；交付说明包含报告路径、结构、校验结果与剩余风险

| 关键任务 | 依赖 | 前馈（Guides） | 行动（Action） | 验收条件（Sensors） | 转向条件（Steering） |
| --- | --- | --- | --- | --- | --- |
| 1. 明确对象与初始化（自由度：中） | 无 | 方向：确认对象、类型、研究动机与关注点并建立项目目录；输入：用户请求、`scripts/project_manager.py`；边界：信息足够时不追问，不在技能目录内建项目 | 在 Agent 当前工作目录用绝对路径执行 `python "<技能目录>/scripts/project_manager.py" init "<对象>"`（用户显式指定目录时追加 `--workspace "<目录>"`），记录输出的项目绝对路径 | `meta.json` 存在且 `status=pending`、`topic` 与确认的对象名一致；`sources/`、`drafts/`、`output/` 三个目录都存在；项目目录的父目录等于 Agent 当前工作目录、用户显式传入的 `--workspace` 或 `SPATIO_RESEARCH_DIR` | 通过→2；对象无法确认或目录创建失败→R3 修正参数后重验；仍无法确定→R2 异常终止 |
| 2. 三维采集（自由度：中） | 1 | 方向：采集时间、空间、争议三维原始材料并写入 `sources/`；输入：`references/schema.json`、`references/采集提示词.md`；边界：文件头字段真实，子 Agent 只回传路径与一句说明 | 执行 `python "<技能目录>/scripts/project_manager.py" refresh "<项目目录>" --status collecting`；按 `references/采集提示词.md` 模板派 3 个子 Agent 并行采集；不支持子 Agent 时按同一模板串行写 `sources/temporal.md`、`sources/spatial.md`、`sources/debate.md` | 三个文件都存在；每个文件前 30 行含 `dimension`、`collected_at`、`sources_count` 字段且值有效（dimension 与文件名一致、日期为 YYYY-MM-DD、sources_count 为整数）；temporal 含起源、关键节点时间线（≥5 条）、阶段划分、路径依赖；spatial 含研究对象画像、竞品列表、维度对比矩阵、竞争格局判断；temporal 与 spatial 各含 ≥5 条不同 URL，debate 有实质争议时含 ≥2 条不同 URL，无争议时正文写「暂缺」并说明检索范围；`meta.json` 的 `status=collecting` | 通过→3；文件缺失或文件头字段无效→R3 修正 prompt 或补采后重验；子 Agent 连续 3 轮不达→R4 串行补采；仍缺→R6 升级 |
| 3. 采集充分性自检与补搜（自由度：中） | 2 | 方向：检查时间线连续性、竞品覆盖与来源可靠性，缺口定向补搜；输入：三份采集稿；边界：补搜仍不足时如实记录缺口 | 把三项结论写入 `drafts/collection-review.md`，三个 H2 固定为「时间线连续性」「竞品覆盖」「来源可靠性」；执行 `python "<技能目录>/scripts/project_manager.py" refresh "<项目目录>"` | `drafts/collection-review.md` 存在且含上述三个 H2，每个 H2 下写明结论与依据或补搜动作；`meta.json` 的 `sources` 三个条目均为 `exists=true` 且 `lines>0`，`sources_count` 与文件头一致；`status=collecting` | 通过→4；缺口未补→R3 定向补搜后重验；采集 3 轮仍不足→R6 升级并说明缺口 |
| 4. 时间维度写作（自由度：中） | 3 | 方向：按叙事故事体写起源、演进、决策逻辑与阶段划分；输入：`sources/temporal.md`、`references/写作指南.md`；边界：不可验证处标注「暂缺」 | 执行 `python "<技能目录>/scripts/project_manager.py" refresh "<项目目录>" --status writing`；读写作指南的风格、类型适配与篇幅区间；写 `drafts/temporal.md` | `meta.json` 的 `status=writing`；`drafts/temporal.md` 存在；执行 `python "<技能目录>/scripts/check_report.py" "<项目目录>/drafts/temporal.md"` 退出码 0 且输出 `错误: 0`；字数落在 6000-15000 字；关键节点 ≥5 个，每个节点写清“发生了什么 + 为什么这么选” | 通过→5；机检 ERROR 或篇幅、节点数不达→R3 修正草稿后重跑；连续 3 轮不达→R6 升级 |
| 5. 空间维度写作（自由度：中） | 3 | 方向：先判定场景 A/B/C，再写核心差异、用户口碑、生态位与趋势；输入：`sources/spatial.md`、`references/写作指南.md`；边界：用户口碑须引用真实用户声音，不只官方宣传 | 按写作指南判定场景并在 `drafts/spatial.md` 开头写明场景与依据，再写正文 | `drafts/spatial.md` 存在且开头含场景判定（A/B/C）与依据；执行 `python "<技能目录>/scripts/check_report.py" "<项目目录>/drafts/spatial.md"` 退出码 0 且输出 `错误: 0`；竞品 3 个以上时深入对比 3-5 个；每个深入对比的竞品至少引用 1 条带 URL 的用户评价 | 通过→6；场景判定缺失或机检 ERROR→R3 修正草稿后重验；竞品证据不足→R3 补采后重验 |
| 6. 时空融合（自由度：中） | 4、5 | 方向：在 `drafts/fusion.md` 回答写作指南的五个问题，产出新判断；输入：`drafts/temporal.md`、`drafts/spatial.md`、`sources/debate.md`、`references/写作指南.md`；边界：风险判断或未来剧本至少回应 1 条争议维度证据，无实质争议写明检索范围 | 按五个问题逐条作答，每个问题用独立 H2/H3，标题对应问题 | `drafts/fusion.md` 存在；执行 `python "<技能目录>/scripts/check_report.py" "<项目目录>/drafts/fusion.md"` 退出码 0 且输出 `错误: 0`；五个问题各占独立 H2/H3 且正文非空；涉及风险或未来剧本处引用 ≥1 条 `sources/debate.md` 证据，或写明无实质争议及检索范围 | 通过→7；五问缺答或争议未回应→R3 补写后重验；证据仍缺→R3 标注「暂缺」并说明检索范围后重验 |
| 7. 合并生成报告（自由度：中） | 6 | 方向：按写作指南固定结构合并草稿为 `output/report.md` 并生成 HTML；输入：三份草稿、`references/写作指南.md`；边界：删除草稿自带 H1，只保留一个报告 H1，报告只允许六个 H2 | 按写作指南结构合并三份草稿为 `output/report.md` 并补写「信息来源」「方法论」；执行 `python "<技能目录>/scripts/generate_html.py" "<项目目录>/output/report.md" "<项目目录>/output/report.html" --title "<对象>"`；HTML 生成成功后执行 `python "<技能目录>/scripts/project_manager.py" refresh "<项目目录>" --status completed` | `report.md` 有一个 H1 和恰好六个 H2，顺序为「一句话定义」「时间维度」「空间维度」「时空融合」「信息来源」「方法论」；一句话定义 ≤300 字；HTML 命令退出码 0 且文件非空；`meta.json` 中 `status=completed`，`markdown`/`html` 标志为 true | 通过→8；H2 结构、字数或标志位不符→R3 修正合并后重跑；HTML 失败→R3 修正后重跑 |
| 8. 机器质检（自由度：低） | 7 | 方向：用 `scripts/check_report.py` 对项目目录做交付前机检；输入：项目目录；边界：ERROR 未清零不得交付，WARN 逐条判断并写明不适用原因 | 执行 `python "<技能目录>/scripts/check_report.py" "<项目目录>"`；按输出修正 ERROR 后重跑；逐条判断 WARN 并在交付中写明不适用原因 | 命令退出码 0；输出 `错误: 0`；每条 WARN 已修正或写明不适用原因 | 通过→9；ERROR→R3 修正报告后重跑；连续 3 轮不通过→R6 升级 |
| 9. 人工质检与交付（自由度：中） | 8 | 方向：逐条核对 `references/质检清单.md` 的人工项并向用户交付；输入：`output/report.md`、`output/report.html`、`references/质检清单.md`；边界：剩余风险如实写明 | 逐条核对人工项；向用户报告文件位置、结构、校验结果与剩余风险 | 人工项逐条核对并写明结果或不适用原因（写入交付说明）；交付说明包含报告路径、结构、校验结果与剩余风险；无未标注来源的关键事实；争议维度已用于融合判断或说明无实质争议 | 通过→R1 正常终止；人工项未过→R3 修正后重验；出现范围外需求→R2 异常终止并确认 |

**D 执行**

按依赖顺序推进关键任务：依赖满足后执行行动，每个关键任务内部走内层操控循环

**C 检查**

对照整体终态条件做整体验收，并核对约束与规则（触碰约束→R2；违反规则→R3 或 R6），记录事前判断与实际结果的偏差（哪里符合、哪里不符、为什么）

**A 改进**

整体通过则交付并总结，偏差与总结回灌修订参考资料、脚本或流程规则时须人工核实，不能静默修改；未通过按全局转向条件路由

全局转向条件（表内转向条件留空时沿用）：

- R1 正常终止：九个关键任务全部完成且整体终态条件验收通过时，交付报告路径、结构、校验结果与剩余风险并结束
- R2 异常终止：出现范围外需求或关键输入（研究对象、联网检索能力）缺失且无法获得，或触碰约束时，停止并列出待确认问题
- R3 修正（内层）：验收条件不满足且问题明确，或违反规则但可最小修正时，最小修正后重验该关键任务
- R4 重试（内层）：子 Agent、脚本或检索方法有明确缺陷且有新假设时，换法重试（如并行改串行、更换检索源），不得原样重复
- R5 重新规划（回外层 P）：关键任务、依赖、整体终态条件或边界有缺陷或需变更时，回到 P 修正关键任务表与整体终态条件后重新推进
- R6 升级（跳出双层循环）：同一关键任务同一验收项连续 3 轮不通过（含 `check_report.py` 连续 3 轮未通过、同一维度子 Agent 3 轮不达、采集 3 轮仍不足），或违反规则且无法自行修正时，停止并报告阻塞原因、已尝试方案与需人工决策

### 约束

边界与硬约束：边界是哪些代价不能用来换取结果，硬约束是无条件执行的整体限制（如法律法规、时间、空间、信息、能量等）

- 边界：只做研究对象的研究与报告，不执行研究对象之外的业务任务；不做代码调试、数据分析报表、公众号写作、标题摘要或学术论文代写
- 边界：不依赖技能目录之外的脚本、模板或参考文件；联网只使用运行时内置的检索工具
- 边界：不在技能目录内创建研究项目；不覆盖既有项目目录；清理只允许删除 `pending` 或 `collecting` 状态的项目，且必须显式传 `--execute`
- 硬约束（真实性）：不编造事实、数据、引文和来源；搜不到的信息必须标注「暂缺」；不得以转载或聚合内容作为关键事实的唯一来源
- 硬约束（安全）：不写入密钥、Token 或真实个人信息；人物类对象只采集公开信息
- 硬约束（技术）：脚本只使用 Python 标准库，不引入第三方依赖
- 硬约束（交付）：不得在 `check_report.py` 仍有 ERROR 时交付；不得跳过未通过的验收步骤

### 规则

- 项目位置：仅当用户显式给出目录时才传 `--workspace`；未传时使用当前工作目录或 `SPATIO_RESEARCH_DIR`；目录名由 `project_manager.py` 生成
- 脚本调用：一律用 `python "<技能目录>/scripts/project_manager.py"` 这类绝对路径方式，不切换到技能目录执行
- 采集子 Agent 的 prompt 使用 `references/采集提示词.md` 模板；只描述目标（“获取/调研/了解”）而不写手段（“搜索/爬取”）；必须写明项目绝对路径、输出文件与文件头字段；子 Agent 只回传文件路径与一句完成说明，不回传长文
- 来源优先级：官方博客、Release Notes、公告 > 权威媒体原创报道 > 转载与聚合；概念/技术类对象涉及论文时，必须查询 arXiv API `https://export.arxiv.org/api/query`
- 写作风格、类型适配、场景判定、争议使用与报告结构按 `references/写作指南.md` 执行；禁用“首先/其次/最后”“综上所述”“值得注意的是”等套话，`check_report.py` 会机检提示
- 关键事实在报告「信息来源」章节标注 URL 与访问时间，访问时间统一用 `YYYY-MM-DD`；推测内容明确标注为推测
- 全文用中文；代码、URL、命令保持原文
- HTML 排版由 `scripts/generate_html.py` 统一负责，保持内容优先、轻样式，不额外注入装饰性内联样式
- 报告章节结构按 `references/写作指南.md`，不增加指南六章之外的 H2，各章 H2 标题含指南规定关键词，确保 `check_report.py` 能定位并统计字数
