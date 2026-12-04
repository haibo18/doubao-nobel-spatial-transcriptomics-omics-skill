# 空间转录组学与空间组学：保留组织坐标的原位基因表达图谱

- 日期：2026-12-04 18:09（Asia/Shanghai）
- 学科：生理学或医学
- 状态：Open — formal statement, NOT proved

## 研究背景

空间转录组学（spatial transcriptomics）与更广义的空间组学（spatial omics），是在组织切片或完整组织的原位条件下测量基因表达（以及蛋白质、表观修饰、代谢物等），并为每条分子记录其空间坐标与细胞邻接关系的一类技术。与需要先把组织解离成单细胞再测序的流程不同，空间方法不破坏切片的解剖结构，因此能够回答“哪一类细胞、位于组织的哪个位置、与哪些细胞相邻”这类问题。

该领域目前大体包含两条并行技术路线：

1. 阵列捕获路线：在带有位置条形码（positional barcode）的寡核苷酸阵列玻片上放置组织切片，原位捕获并逆转录 mRNA，测序后按条形码还原每条转录本在切片上的位置。里程碑工作为 Ståhl、Salmén、Vickovic 等，通讯作者 Joakim Lundeberg（瑞典 KTH 皇家理工学院）与 Jonas Frisén（卡罗林斯卡研究所），2016 年发表于《Science》（Science 353, 78–82, 2016, DOI 10.1126/science.aaf2403）。相关工作集中在瑞典 SciLifeLab，参与机构包括 KTH、卡罗林斯卡研究所等。Patrik L. Ståhl（KTH/SciLifeLab）也是该原始论文的第一作者。
2. 原位成像与原位测序路线：通过组合标记、连续多轮杂交与成像，或原位测序，在固定细胞或组织中直接读出大量 RNA 物种及其位置。代表方法 MERFISH（multiplexed error-robust FISH）由 Chen、Boettiger、Moffitt、Wang 与 Xiaowei Zhuang（庄小威，哈佛大学/HHMI）发展，2015 年发表于《Science》（Science 348, 6233, aaa6090, DOI 10.1126/science.aaa6090），用纠错编码在单分子分辨下同时测量上千种 RNA。原位测序方向另有 Mats Nilsson（斯德哥尔摩大学生物化学教授）等团队的工作。

在既有认可方面，《Nature Methods》将“空间分辨转录组学（spatially resolved transcriptomics）”列为 2020 年度方法；阵列捕获技术由 KTH 衍生的公司推进，2019 年被 10x Genomics 收购，产品为 Visium 平台；2026 年 Joakim Lundeberg 因发展空间转录组学获瑞典皇家工程科学院（IVA）金质奖章。公开资料中，本课题未检索到该方向获拉斯克奖、科学突破奖或科睿唯安引文桂冠奖的记录，故不在此列写。

典型应用包括：肿瘤微环境与肿瘤内部异质性的空间解析、发育过程中的组织与细胞图谱构建、神经组织与神经退行性疾病研究、药物研发中的组织响应评估，以及面向临床病理的分子分型探索。

需要说明：本课题与本仓库已收录的“单细胞 RNA 测序（scRNA-seq）”相邻但不同——scRNA-seq 解离后通常丢失原位位置，而空间转录组学保留组织坐标与邻接关系；两者常互为补充。本课题亦不重复已获奖工作，例如 2023 年生理学或医学奖的 mRNA 疫苗技术、2018 年的免疫检查点疗法、2026 年的光遗传学。

## 待解命题

核心开放问题：能否在给定组织类型、切片厚度、探针/捕获方案与测序深度的条件下，稳定地从空间表达矩阵中估计细胞类型组成、空间邻接与区域边界，并将分子信号与形态学结构（组织学图像、解剖标注）可靠对齐？

仓库中的形式化表述仅为占位（见 Topic.lean 中的 candidateStatement）：对给定组织切片与实验条件，建立空间表达信号、细胞类型与外部形态结构之间的对应关系。本仓库不提供可证明的生物学结论或数学定理。

## 预期贡献

- 基础研究：在组织原位解析细胞类型的分布、细胞间空间邻接与区域功能划分，为发育、神经科学与肿瘤生物学提供分子空间图谱。
- 转化与临床：辅助肿瘤微环境分析、病理分子分型与治疗响应评估，服务药物研发与临床研究。
- 方法与工艺：典型流程包含组织切片制备、固定与透化、原位捕获或原位成像、文库构建、测序/成像，以及结合组织学图像的空间数据配准、去卷积与可视化分析。

## 局限与风险

- 阵列捕获方法的空间分辨率受点阵间距与细胞大小限制，单个点阵可能混合多种细胞，需要去卷积；原位成像方法在通量、视野大小与组织穿透深度之间存在权衡。
- 检测灵敏度、RNA 降解、固定与透化条件、探针设计与测序/成像噪声都会影响结果；不同平台与流程之间的可比性仍需方法学验证。
- 现有结论多针对特定组织与疾病模型，成熟的通用预测模型尚未建立；本仓库不把任何结果表述为已被证明的结论。

## 关键资料 References

- Ståhl PL, Salmén F, Vickovic S, et al. (通讯 Lundeberg J, Frisén J). Visualization and analysis of gene expression in tissue sections by spatial transcriptomics. Science 353, 78–82 (2016). https://www.science.org/doi/10.1126/science.aaf2403
- Spatial Research (SciLifeLab): The Spatial Transcriptomics / Visium technology and institutional background. https://www.spatialresearch.org/who-we-are/
- Nordic Life Science: IVA Gold Medal recognizes spatial transcriptomics pioneer Joakim Lundeberg (2026). https://nordiclifescience.org/iva-gold-medal-recognizes-spatial-transcriptomics-pioneer/
- Nature Methods: Spatial transcriptomics (2016 research highlight). https://www.nature.com/articles/nmeth.3985
- Chen KH, Boettiger AN, Moffitt JR, Wang S, Zhuang X. Spatially resolved, highly multiplexed RNA profiling in single cells (MERFISH). Science 348, 6233, aaa6090 (2015). https://science.sciencemag.org/content/sci/348/6233/aaa6090.full.pdf
- Harvard Biophysics: Xiaowei Zhuang lab, single-cell transcriptome and genome imaging. https://biophysics.fas.harvard.edu/people/xiaowei-zhuang-phd
- HHMI: New Method Allows Precise Measurement of Transcriptome in Single Cells (MERFISH). https://www.hhmi.org/news/new-method-allows-precise-measurement-transcriptome-single-cells
- Stockholm University: Mats Nilsson, in situ sequencing and targeted spatial omics. https://www.su.se/english/profiles/m/matsn

## 仓库结构

- `README.md`：中文摘要（本文件）
- `README.en.md`：英文摘要，与中文文件逐条对齐
- `Topic.lean`：Lean 4 开放命题 stub（`sorry`，证明未完成）
- `lakefile.toml`：Lake 工程配置，库名 `NobelDaily`
- `lean-toolchain`：固定工具链 `leanprover/lean4:v4.37.0-rc1`
- `.gitignore`：忽略构建产物与清单文件
- `CHANGELOG.md`：版本变更记录（中英双语）

## 诚实边界

- “有望获奖”是基于公开研究热度、影响力与既有奖项的选题判断，不构成对诺贝尔奖结果的预测，也不代表原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 表示开放目标，不代表已完成证明。
- 本仓库不存储任何凭证、令牌或密码，此类信息也不写入文件或提交信息。

## 许可

Apache-2.0。文献版权归原作者与来源机构所有。
