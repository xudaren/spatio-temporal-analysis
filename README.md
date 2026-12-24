# spatio-temporal-analysis

时空分析法技能：给定一个产品、公司、概念、技术或人物，沿时间维度、空间维度与时空融合三个方向完成系统性研究，产出 Markdown 报告与可打印的 HTML 版本。

## 适用

- 用户要求“时空分析”“深度研究”“竞品分析”“调研一下”“帮我摸清楚”等
- 需要在立项、选型、投资、合作或内容创作前判断一个对象的来龙去脉与竞争位置

不适用于简单名词解释、代码调试、数据分析报表、公众号写作、学术文献综述与论文代写。

## 目录

- `SKILL.md`：技能定义、九个关键任务的 P→D→C→A 流程、约束与规则
- `references/schema.json`：时间、空间、争议三个维度的采集与对比结构
- `references/采集提示词.md`：三类采集子 Agent 的简报模板与串行回退
- `references/写作指南.md`：文风、篇幅、场景判定、报告结构与合并规则
- `references/质检清单.md`：机器检查与人工质检项
- `scripts/project_manager.py`：创建/刷新/列出/清理研究项目
- `scripts/generate_html.py`：Markdown → HTML
- `scripts/check_report.py`：草稿、报告与项目目录机检

## 环境

Python 3.7+，仅使用标准库。脚本需用绝对路径调用，项目默认建在 Agent 当前工作目录下。