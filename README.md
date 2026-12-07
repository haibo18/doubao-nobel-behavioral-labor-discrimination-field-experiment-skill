# 行为劳动经济学与劳动市场歧视实地实验（Bertrand–Mullainathan 简历审计）

- 日期 / date: 2026-12-07 23:09 (Asia/Shanghai)
- 学科 / field: Economics（经济学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

劳动市场歧视的实证识别长期受观测数据限制：现实中不同群体的简历质量、经验、求职渠道与网络存在系统差异，难以把录用或回调差距干净地归因于雇主偏见。实地审计实验（audit / correspondence study）通过向真实招聘广告投递内容同质、仅随机改变群体线索的虚构简历，在受控条件下估计因果性的差别对待。

里程碑研究为 Marianne Bertrand 与 Sendhil Mullainathan 的简历审计实验：向波士顿与芝加哥报纸上的招聘广告投递虚构简历，随机分配听起来偏向白人或偏向非裔美国人的姓名；共回应 1300 余则销售、行政支持、文员与客服类招聘广告，投递近 5000 份简历。结果显示：白人姓名简历获得的面试回调率高约 50%（约投递 10 份得 1 个回调，非裔姓名约投递 15 份得 1 个回调）；高资质简历对白人姓名带来约 30% 的回调提升，对非裔姓名的提升幅度小得多；该差距在职业、行业与雇主规模之间分布一致，也未发现雇主主要依据姓名推断社会阶层的证据。

在理论脉络上，该方向把行为经济学关于心理偏差、注意力与文化规范的洞见引入劳动与组织决策，与公司治理、薪酬、贫困与带宽等议题相连。2025 年 Clarivate 引文桂冠（经济学）授予 Bertrand 与 Mullainathan，授奖语为“关于种族歧视、公司治理以及其他由心理学与文化决定的劳动经济学方面的联合研究”。两人尚未获得诺贝尔经济学奖；2026 年经济奖已授予 Robert E. Hall 与 Michael Woodford（宏观稳定化的微观基础），2025 年授予 Joel Mokyr、Philippe Aghion 与 Peter Howitt（创新与经济增长）。

## 待解命题

核心开放问题：在随机分配群体线索、并控制简历质量的条件下，如何识别并分解招聘中的差别对待？差距在多大程度上来自雇主的偏好型歧视（taste-based discrimination），在多大程度上来自统计型歧视（statistical discrimination），又在多大程度上由注意力、刻板印象等行为机制驱动？

形式化层面，可把候选命题表述为：在随机化名字线索、简历质量可观测且两组求职者在其他维度上同质的设计中，回调概率对群体线索的条件平均处理效应可被一致估计，并可进一步分解为偏好通道、统计推断通道与行为偏差通道。本仓库的 Lean 4 文件仅给出开放命题占位（stub），尚未给出上述识别与分解的形式化证明。

## 预期贡献

- 方法层面：为招聘审计、算法招聘偏见评估与反歧视执法提供可复制的实验设计与因果识别框架。
- 政策层面：区分差别对待的来源，有助于设计针对性的招聘披露、匿名投递、简历审核与平等机会政策。
- 理论层面：把心理与文化因素纳入劳动市场模型，解释为什么在法律禁止歧视之后，回调与晋升差距仍可能持续存在。

## 局限与风险

- 实验结局指标是面试回调，不等于最终录用率或工资差距；在存在搜寻摩擦时，回调差距未必等比例转化为录用或收入差距。
- 姓名只是种族的间接线索，部分雇主可能未注意姓名或未识别其种族含义；结果不代表平均意义上所有非裔求职者的处境。
- 报纸招聘广告只是求职渠道之一，社会网络内招聘等渠道不在实验覆盖范围内。
- 观测到的回调差距难以在该设计内干净分解为偏好型歧视、统计型歧视与行为偏差；不同国家、群体与岗位的外推需要重新验证。
- 行为经济学（2002 年 Kahneman/Smith、2017 年 Thaler）与劳动经济学（2021 年 Card/Angrist/Imbens）已有诺贝尔获奖谱系，本课题属于其实证识别与歧视分支，不应与已获奖工作混同。

## 关键资料 References

- Bertrand, M., & Mullainathan, S. (2004). “Are Emily and Greg More Employable Than Lakisha and Jamal? A Field Experiment on Labor Market Discrimination.” American Economic Review 94(4): 991–1013. DOI: 10.1257/0002828042002561. https://www.aeaweb.org/articles?id=10.1257/0002828042002561
- NBER Working Paper 9873 (July 2003). https://www.nber.org/papers/w9873
- Clarivate, Citation Laureates 2025（Economics: David Autor / Lawrence F. Katz；Marianne Bertrand / Sendhil Mullainathan；Nicholas Bloom）. https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
- Chicago Booth, Marianne Bertrand faculty profile. https://www.chicagobooth.edu/faculty/directory/b/marianne-bertrand
- Sendhil Mullainathan 个人主页（MIT 经济系与 EECS 双聘，Peter de Florez Professor）. https://sendhil.org/
- MacArthur Foundation, Sendhil Mullainathan, Class of 2002 Fellow. https://www.macfound.org/fellows/class-of-2002/sendhil-mullainathan
- MIT News, “The sweet taste of a new idea”（2025-05-19）. https://news.mit.edu/2025/sweet-taste-new-idea-sendhil-mullainathan-0519

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：与中文章节逐条对齐的英文摘要。
- Topic.lean：Lean 4 开放命题占位（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，lean_lib 名为 NobelDaily。
- lean-toolchain：工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略构建产物与清单文件。
- CHANGELOG.md：版本变更记录（中英双语）。

## 诚实边界

- “有望获奖”是基于公开研究热度、学术影响力与既有里程碑成果的选题判断，不构成对任何年份、任何奖项的获奖预测，也不代表本仓库拥有原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 是开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、令牌或密码。

## 许可 License

本课题仓库以 Apache-2.0 许可证发布；引用其中整理的事实与文献时，应以原始论文与机构来源为准。
