# Anchen AI4Math

探索 AI 辅助数学研究、算法分析与 Lean 形式化证明。

从计算实验和猜想到数学论证、机器检查与可复验的成果归档，保留每一步的证据和开放问题。

**[浏览研究总目录 →](https://github.com/Anchen-AI4Math/research-index)**

## 研究入口

| 项目 | 内容 |
| --- | --- |
| [3SUM](https://github.com/Anchen-AI4Math/3sum) | 算法指数研究与成果归档 · [1.960614 Lean 证书](https://github.com/Anchen-AI4Math/three-sum-1960614) · [DOI](https://doi.org/10.5281/zenodo.23408567) |
| [Average Sensitivity](https://github.com/Anchen-AI4Math/average-sensitivity-lean) | 多项式阈值函数平均敏感度与 Lean 证明 ; [1881/500: Lean Verified](https://github.com/bigospeedrun/verifier/issues/49#issuecomment-6364666620) · [DOI](https://doi.org/10.5281/zenodo.24596575) |
| [Prove2Me Workspace](https://github.com/Anchen-AI4Math/prove2me_workspace) | 多课题研究、共享 Lean/Mathlib 环境与状态文档 |
| [Sharp diagonal Hlawka](https://github.com/Anchen-AI4Math/hlawka-diagonal-certificates) | p ≥ 21 的计算机辅助证明预印本；[完整 Lean / 平台证明通过，零开放依赖](https://github.com/Anchen-AI4Math/hlawka-diagonal-certificates/blob/main/formalization/README.md)；[正式 mission / campaign 认证 21](https://prove2.me/missions/8e2bd9f5-57b1-4d55-aab4-a94532a6d6b8) · [DOI](https://doi.org/10.5281/zenodo.23444667) |
| [Angel–Devil](https://github.com/Anchen-AI4Math/angel-devil) | 标准 Devil 下的整数力量完整分类：1 阶必败、p≥2 必胜；[Lean 与平台验证完成，开放叶子 0](https://github.com/Anchen-AI4Math/angel-devil/blob/main/verification/classification-audit.md) · [统一 mission：分类 Proved，4/4 里程碑完成](https://prove2.me/missions/Angel-Devil%3A_Complete_Integer-Power_Classification) · [DOI](https://doi.org/10.5281/zenodo.24597331) |

## 社区贡献

在 Lean 社区的黎曼猜想形式化项目中，Anchen0823 简化了周期数列求和与约化基的 Gram–Schmidt 证明。[两份上游 PR 与构建记录](https://github.com/Anchen-AI4Math/research-index#lean-社区贡献)

Anchen0823 为 P vs NP 协作题库完成了循环支撑上的傅里叶抵消估计。Lean 证明已合并。[上游 PR #44335](https://github.com/open-goat/pequalnp-proofs/pull/44335) 另一个八顶点图的 15 门精确界也已合并。[上游 PR #47322](https://github.com/open-goat/pequalnp-proofs/pull/47322) 另已验证一个八顶点图的边检测即便允许一个 NOT 也无法减少门数。[上游 PR #48351](https://github.com/open-goat/pequalnp-proofs/pull/48351)

## 研究方向

- 数论与分析：无理性、特殊常数、素数与多项式。 [奇数素数和 campaign：19 已认证、证明通过](https://prove2.me/missions/276f36e4-c119-430a-8ba3-94ec566f6249)，目标 3 继续开放。
- 组合数学与概率：幻方、离散结构与概率模型。
- 算法与复杂度：3SUM、近似算法与平均敏感度。
- 安全与隐私：[网络巡检博弈与差分隐私下界的已完成形式化](https://github.com/Anchen-AI4Math/research-index#prove2me-公开贡献)。
- 形式化数学：Lean、Mathlib、证明依赖与可复现验证。

各课题的进展和验证范围以对应仓库中的证据为准。实验观察、数学论证、形式化验证与论文发表分别记录。

由 [Anchen0823](https://github.com/Anchen0823) 维护。

## 预印本与计算证书

| 项目 | 结果与边界 | 复现与引用 |
| --- | --- | --- |
| 覆盖时间比较 | 加权无自环版本的最优常数介于 3/2 和 2；Lean 验证的是 3/2 下界构造。 | [Zenodo v2](https://doi.org/10.5281/zenodo.24681976) |
| 加权子序列普适指数 | 游程编码下的精确删除优化算法，预印本。 | [Zenodo](https://doi.org/10.5281/zenodo.24629319) |
| van der Waerden 下界 | 显式二染色与 Lean 证书给出 W(3,33) > 1088；不是精确值。 | [源码](https://github.com/Anchen0823/vdw-3-33-1088-lean) · [DOI](https://doi.org/10.5281/zenodo.24967144) |
| ζ(9) 研究笔记 | 局部构造、计算与开放问题；未证明 ζ(9) 无理。 | [源码](https://github.com/Anchen-AI4Math/zeta9-research-notes) · [DOI](https://doi.org/10.5281/zenodo.22951155) |

## 研究工具与学习

- [MathForge](https://github.com/Anchen0823/MathForge)：记录数学尝试、Lean 验证与依赖。
- [Lean Odyssey](https://github.com/Anchen0823/lean-odyssey)：用 Lean 4 练习本科数学证明的交互式课程。
