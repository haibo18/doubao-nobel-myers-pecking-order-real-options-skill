# Stewart C. Myers：资本结构优序融资理论、债务悬置与实物期权理论

- **日期 / Date**：2026-12-16 08:07（Asia/Shanghai）
- **学科 / Field**：经济学（公司金融；资本结构、信息不对称、实物期权）
- **状态 / Status**：Open — formal statement, NOT proved
- **许可 / License**：Apache-2.0

> 本仓库是「本年度有望获得诺贝尔奖」候选课题的调研档案，不是获奖预测，也不是原创科研成果。详见文末「诚实边界」。

## 一、研究背景

现代公司金融的核心问题之一是：一家公司如何在内部留存、债务、可转换证券与股权之间选择融资方式，以使企业价值最大化？Modigliani–Miller（MM）定理在无摩擦条件下证明资本结构与企业价值无关，但现实中存在税收、破产成本、信息不对称与代理冲突，融资方式因而影响投资与估值。

**Stewart Clay Myers**（1940-08-01 生，美国）是这一领域的奠基人之一。他 1962 年获 Williams College 文学学士（最高荣誉），1964 年获 Stanford MBA，1967 年获 Stanford 经济学博士（导师 Alexander A. Robichek），自 1966 年起执教于 MIT Sloan 管理学院，2006–2015 年任 Robert C. Merton (1970) 金融经济学讲席教授，2015 年起为荣休教授；1983 年任美国金融学会（American Finance Association, AFA）主席，是 NBER 研究助理与金融咨询公司 The Brattle Group 的创始人之一。他与 Richard Brealey、Franklin Allen 合著的教材《Principles of Corporate Finance》（McGraw-Hill，第 13 版）被称为财务管理领域的「圣经」。Myers 于 2017 年入选 Clarivate 引文桂冠（Citation Laureates）经济学方向，是高被引学者，迄今未获诺贝尔经济学奖。

## 二、里程碑贡献（已核实）

1. **债务悬置与成长机会的区分（1977）**：Myers 在《Determinants of Corporate Borrowing》（Journal of Financial Economics, 1977, 5(2):147–175）中把公司资产分为「在位资产（assets in place）」与「成长机会（growth options）」，提出**债务悬置（debt overhang）**问题——当企业已有风险债务时，新投资带来的部分增量价值会被现有债权人获取，股权投资者的净现值被压低，从而可能放弃正净现值项目。这一工作成为静态权衡理论（static tradeoff theory）的基石之一。
2. **实物期权概念的提出（1977）**：同一篇论文首次把金融期权定价的逻辑引入企业真实投资决策，Myers 后来 coined「real option（实物期权）」一词；1984 年《Finance Theory and Financial Strategy》（Sloan Management Review）进一步说明传统折现现金流（DCF）资本预算无法刻画管理者在新信息到来时的灵活应对，需要把等待、扩展、放弃、转换等管理灵活性当作期权估值。
3. **优序融资理论（1984）**：Myers 与 Nicholas Majluf 在《Corporate Financing and Investment Decisions when Firms have Information that Investors do not have》（Journal of Financial Economics, 1984, 13(2):187–221）中，以管理者私有信息与逆向选择为基础证明：发行股权在投资者看来是企业被高估的信号，因而企业偏好内部留存，其次是安全债务，再次是风险债务与混合证券，最后才是股权——这就是**优序融资理论（pecking order theory）**。
4. **《资本结构之谜》（1984）**：Myers 在 AFA 主席演讲《The Capital Structure Puzzle》（Journal of Finance, 1984, 39(3):575–592；NBER Working Paper 1393）中系统对比静态权衡理论与优序融资理论，指出企业债务比率反映的是累计外部融资需求，而非某一最优固定目标比率。
5. **调整现值法（APV）**：Myers 提出的 adjusted present value 把项目经营价值与融资副效应（税盾、补贴等）分开估值，成为 DCF 之外的另一套主流资本预算框架。

## 三、待解命题（开放，NOT proved）

本仓库的 `Topic.lean` 仅放置占位命题 `candidateStatement : Prop := True`，并以 `sorry` 标记为开放目标。可被形式化刻画的方向包括：在信息不对称与给定信号结构下，推导企业融资选择的均衡排序、债务悬置导致的投资不足条件，以及实物期权价值相对于静态 NPV 的增量；但这些均属待完成的严格建模与证明，云端不做编译验证。

## 四、预期贡献

- 为公司金融两个主流资本结构理论（静态权衡 vs 优序融资）与实物期权估值提供一个可追溯文献、可供后续形式化的档案入口。
- 帮助理解现实融资行为：为何成熟盈利企业偏好内部资金、股权发行常伴随负向股价反应、高成长企业维持低杠杆。
- 为企业资本预算、项目分阶段投资、专利与矿产权估值等应用场景提供概念基础。

## 五、局限与风险

- 优序融资理论与静态权衡理论在实证中各有解释力，后续文献（如 Choe、Masulis、Nanda 及大量跨国截面研究）对其边界有修正；单一理论不能完整解释资本结构。
- 「有望获诺奖」仅为基于公开高被引与行业影响力的选题判断；Myers 本人迄今未获诺贝尔经济学奖，提名过程保密，不存在公开可核实的正式提名记录。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 六、关键资料 References

- Myers, S. C. (1984). *The Capital Structure Puzzle*. Journal of Finance 39(3):575–592. NBER Working Paper 1393: https://www.nber.org/papers/w1393
- Myers, S. C. & Majluf, N. S. (1984). *Corporate Financing and Investment Decisions when Firms have Information that Investors do not have*. Journal of Financial Economics 13(2):187–221. NBER w1396: https://www.nber.org/system/files/working_papers/w1396/w1396.pdf
- Myers, S. C. (1977). *Determinants of Corporate Borrowing*. Journal of Financial Economics 5(2):147–175（债务悬置、成长机会与实物期权概念出处）。
- MIT Sloan 教授档案与简历（荣休、AFA 主席 1983、Brattle Group 创始人、APV 与实物期权）：https://mitsloan.mit.edu/faculty/directory/stewart-myers ；CV：https://mitsloan.mit.edu/sites/default/files/faculty-cv/2020/11/16/cv-document-10358.pdf
- American Finance Association Past Presidents（Myers 1983 主席条目）：https://afajof.org/past-presidents/
- Clarivate Citation Laureates 名录（2017 经济学方向高被引学者）：https://clarivate.com/citation-laureates/
- 诺贝尔经济学奖得主名录（核对尚未获奖）：https://www.nobelprize.org/prizes/economic-sciences/all/

## 七、仓库结构

```
doubao-nobel-myers-pecking-order-real-options-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean         # Lean 4 开放命题占位脚手架（sorry，未证）
├── lakefile.toml      # Lean 工程配置，lean_lib 名为 NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md       # 0.1.0 初始条目（中英双语）
```

## 八、许可

本仓库以 **Apache-2.0** 许可发布，仅作调研与形式化练习用途，不构成投资建议。

## 九、诚实边界

「有望获奖」是基于公开研究热度、引文影响力与行业地位的选题判断，**不构成获奖预测，不代表原创科研成果**；本档案整理的是已公开发表的他人研究。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。
