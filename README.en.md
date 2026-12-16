# Stewart C. Myers: Pecking-Order Theory of Capital Structure, Debt Overhang, and Real Options

- Date: 2026-12-16 08:07 (Asia/Shanghai)
- Field: Economics (corporate finance; capital structure, asymmetric information, real options)
- Status: Open - formal statement, NOT proved
- License: Apache-2.0

This repository is a research archive of a Nobel-track candidate topic for the current year. It is not a prediction of the award and not original research. See the Honesty Boundary section at the end.

## 1. Research Background

A central question in corporate finance is how a firm chooses among retained internal funds, debt, convertible securities, and equity to maximize firm value. The Modigliani-Miller (MM) theorem shows that, under frictionless conditions, capital structure is irrelevant to firm value; in reality, taxes, distress costs, asymmetric information, and agency conflicts make the financing choice matter for investment and valuation.

Stewart Clay Myers (born 1 August 1940, United States) is one of the founders of this field. He earned an A.B. with highest honors from Williams College in 1962, an MBA from Stanford in 1964, and a Ph.D. in economics from Stanford in 1967 (doctoral advisor Alexander A. Robichek). He has taught at the MIT Sloan School of Management since 1966, served as the Robert C. Merton (1970) Professor of Financial Economics from 2006 to 2015, and is now Professor Emeritus. He was President of the American Finance Association (AFA) in 1983, a Research Associate of the NBER, and a founder and principal of the advisory firm The Brattle Group. His textbook Principles of Corporate Finance (McGraw-Hill, 13th edition, with Richard Brealey and Franklin Allen) is known as the bible of financial management. Myers was named a Clarivate Citation Laureate in economics in 2017; he has not received the Nobel Memorial Prize in Economic Sciences to date.

## 2. Verified Milestone Contributions

1. Debt overhang and the distinction between growth options (1977). In Determinants of Corporate Borrowing (Journal of Financial Economics, 1977, 5(2):147-175), Myers divided corporate assets into assets in place and growth options and formulated the debt overhang problem: when a firm already has risky debt, part of the incremental value of new investment is captured by existing creditors, lowering the equity holders' net present value and potentially discouraging positive-NPV projects. This work became a cornerstone of the static tradeoff theory.
2. Introduction of the real options concept (1977). The same paper first applied the logic of financial option pricing to real corporate investment decisions; Myers later coined the term real option. In Finance Theory and Financial Strategy (Sloan Management Review, 1984), he explained that conventional discounted cash flow (DCF) capital budgeting cannot capture managerial flexibility as new information arrives, and that waiting, expansion, abandonment, and switching should be valued as options.
3. Pecking-order theory (1984). With Nicholas Majluf, in Corporate Financing and Investment Decisions when Firms have Information that Investors do not have (Journal of Financial Economics, 1984, 13(2):187-221), Myers used managerial private information and adverse selection to show that equity issuance reads to investors as a sign of overvaluation, so firms prefer internal retained earnings first, then safe debt, then risky debt and hybrids, and equity last: the pecking order theory.
4. The Capital Structure Puzzle (1984). In his AFA presidential address The Capital Structure Puzzle (Journal of Finance, 1984, 39(3):575-592; NBER Working Paper 1393), Myers systematically contrasted the static tradeoff and pecking-order theories, arguing that the debt ratio reflects cumulative external financing needs rather than a fixed optimal target.
5. Adjusted present value (APV). Myers proposed APV, which separates the operating value of a project from financing side effects such as tax shields and subsidies, as a mainstream capital-budgeting framework alongside DCF.

## 3. Open Proposition (NOT proved)

The Topic.lean file places only a placeholder proposition candidateStatement : Prop := True, marked open with sorry. Directions amenable to formalization include deriving, under asymmetric information and a given signal structure, the equilibrium pecking order of financing choices, the underinvestment condition caused by debt overhang, and the incremental value of a real option relative to static NPV. These remain strictly unfinished modeling and proof work and are not compiled in the cloud.

## 4. Expected Contribution

- Provide a traceable, literature-linked archive entry for the two mainstream capital-structure theories (static tradeoff vs pecking order) and real-options valuation, suitable for later formalization.
- Help interpret observed financing behavior: why mature profitable firms prefer internal funds, why equity issues tend to carry a negative stock-price reaction, and why high-growth firms keep low leverage.
- Offer a conceptual basis for capital budgeting, staged project investment, and valuation of patents and mineral rights.

## 5. Limitations and Risks

- The pecking-order and static tradeoff theories each have empirical support, and later cross-sectional and international studies have refined their boundaries; neither alone fully explains capital structure.
- Likely to be considered is only a topic-selection judgment based on public high-citation standing and influence. Myers has not received the Nobel Memorial Prize in Economic Sciences; nominations are confidential, and no publicly verifiable formal nomination exists.
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed, and sorry does not mean a completed proof.

## 6. Key References

- Myers, S. C. (1984). The Capital Structure Puzzle. Journal of Finance 39(3):575-592. NBER Working Paper 1393: https://www.nber.org/papers/w1393
- Myers, S. C. and Majluf, N. S. (1984). Corporate Financing and Investment Decisions when Firms have Information that Investors do not have. Journal of Financial Economics 13(2):187-221. NBER w1396: https://www.nber.org/system/files/working_papers/w1396/w1396.pdf
- Myers, S. C. (1977). Determinants of Corporate Borrowing. Journal of Financial Economics 5(2):147-175 (debt overhang, growth options, origin of the real-options concept).
- MIT Sloan faculty directory (emeritus, AFA president 1983, Brattle Group founder, APV and real options): https://mitsloan.mit.edu/faculty/directory/stewart-myers ; CV: https://mitsloan.mit.edu/sites/default/files/faculty-cv/2020/11/16/cv-document-10358.pdf
- American Finance Association Past Presidents (Myers, 1983 entry): https://afajof.org/past-presidents/
- Clarivate Citation Laureates roster (highly cited scholars, economics): https://clarivate.com/citation-laureates/
- Nobel Memorial Prize in Economic Sciences laureates list (checked: not awarded): https://www.nobelprize.org/prizes/economic-sciences/all/

## 7. Repository Structure

```
doubao-nobel-myers-pecking-order-real-options-skill/
├── README.md          # Chinese abstract (this alignment source)
├── README.en.md       # English abstract, section-by-section aligned with Chinese
├── Topic.lean         # Lean 4 open-proposition placeholder scaffold (sorry, not proved)
├── lakefile.toml      # Lean build config; lean_lib named NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual)
```

## 8. License

This repository is released under Apache-2.0 for research and formalization practice only; it is not investment advice.

## 9. Honesty Boundary

Likely to be considered is a topic-selection judgment based on public research prominence, citation influence, and professional standing. It is NOT a prediction of the award and does NOT represent original research; the archive organizes others' published work. The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed, and sorry does not mean a completed proof.
