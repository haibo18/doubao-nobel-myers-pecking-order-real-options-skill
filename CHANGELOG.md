# Changelog / 变更日志

本仓库遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 格式，版本号采用 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

This repository follows the Keep a Changelog format and Semantic Versioning.

## [0.1.0] - 2026-12-16 (Asia/Shanghai)

### 新增 / Added
- 建立 Stewart C. Myers（资本结构优序融资理论、债务悬置与实物期权理论）诺奖轨道候选课题档案。
- Initial archive for the Nobel-track candidate Stewart C. Myers (pecking-order theory of capital structure, debt overhang, and real options).
- 中文 README.md 与英文 README.en.md 逐条对齐。
- Aligned Chinese README.md and English README.en.md.
- Lean 4 开放命题脚手架（Topic.lean，占位 candidateStatement，sorry 未证）。
- Lean 4 open-proposition scaffold (Topic.lean; placeholder candidateStatement; sorry, not proved).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### 说明 / Notes
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 'Likely to be considered' is a topic-selection judgment based on public prominence and influence; it is not a prediction of the award and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed; sorry does not mean a completed proof.
