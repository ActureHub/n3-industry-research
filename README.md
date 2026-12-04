# N3 行业研究框架

给出一个行业名称、一段项目简介或一份商业计划书（BP），让支持 Skill 的 Agent 生成中文行业研究提纲或完整报告。报告覆盖行业、市场、产业链、竞争、资本市场和综合研判六个主题。

## 产出示例

[阅读完整报告：中国 K12 教培行业研究报告](examples/k12-industry-research.md)（资料截止日为 2026 年 11 月 25 日）

这份报告研究中国大陆小学至普通高中阶段的校外培训，同时考察智能学习硬件和校内课后服务。可以从两个问题看这套框架如何用于具体行业：

- **市场规模为什么相差这么大？** 第 2.2 节并列多家机构的估算，标出各自是否计入高中学科培训、素质教育和校内课后服务。
- **哪些变化会影响未来需求？** 第 6.2 节围绕高中培训政策、普高扩招和 AI 学习服务列出三种情景，写明各自的触发条件，并标注概率为主观判断。

## 在 WorkBuddy 中使用

[打开 N3 行业研究框架的 WorkBuddy 分享页](https://www.workbuddy.cn/share/asset?extra_from=&resource_type=link&shareCode=cs2612040kmppkwNpBCTRapkLzo0wl&share_way=link&sig=zkAkLOjjNYRQpeS6)

[<img src="assets/workbuddy-skill-card.png" width="320" alt="用微信扫描小程序码，查看 WorkBuddy 行业尽调报告技能">](https://www.workbuddy.cn/share/asset?extra_from=&resource_type=link&shareCode=cs2612040kmppkwNpBCTRapkLzo0wl&share_way=link&sig=zkAkLOjjNYRQpeS6)

使用这个 Skill 时，可以直接提供行业名称，也可以附上项目简介或 BP，再说明需要研究提纲还是完整报告。

## 在其他支持 Skill 的 Agent 中使用

克隆仓库，将包含 [SKILL.md](SKILL.md) 和 [报告模板](templates/report.md) 的整个目录放入 Agent 的 skills 目录，按平台方式加载。完整报告所需的资料读取和公开搜索能力由运行平台提供。

## 调用示例

**生成研究提纲**

> 使用 n3-industry-research，以中国工业机器人减速器为研究范围，列出六章目录和每章最需要回答的问题。

**生成完整报告**

> 使用 n3-industry-research，研究截至 2025 年底中国工业机器人减速器市场。写一份 Markdown 报告，在市场规模和增速旁标明年份、统计口径和来源。不同来源的估算有差异时，请解释差异。

完整报告默认使用 Markdown。六章的子节可按行业调整，模板中的占位提示会在生成时替换。
