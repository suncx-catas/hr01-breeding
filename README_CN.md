[English](README.md) | 中文

# 椰子育种中经验评价指标简化的“正向–反向”多组学验证框架

**单位：** 中国热带农业科学院椰子研究所（CRI-CATAS），海南文昌  
**目标期刊：** *Horticulture Research*  
**版本：** HR-01 V11（2026-06-18）

> ⚠️ **坐标待核实——ABC1K7 位点：** 本文引用的 Chr5 约 20 Mb 坐标正在核实中，不应作为定论引用。Chr5 约 44.4 Mb 处有一候选位点（COCNU_11G011440）正在核查，尚未得出结论。

## 核心亮点

- **“正向–反向”分析框架**：面向多年生木本园艺作物，提出用现代多组学数据回顾性检验历史经验育种指标简化是否具备生物学依据的系统范式。
- **评价指标精简 86%**：海南椰子育种计划有记录跨度为 2003–2026 年（2003 年定向引种、2017 年品种登记、2023–2026 年分子解码；此前"42 年"表述已更正），将种质评价指标由 36 项（耗时约 36 个月）精简至 5 项核心因子（单果重、果柄–柱头距、可溶性固形物 TSS、脂肪含量、固酸比），育成并登记国家植物新品种 **文椰 5 号**（`CNA20181058.5`）与 **文椰 6 号**（`CNA20181059.4`）。
- **分子水平收敛于 *ABC1K7* 位点**：群体基因组将全基因组最强选择清除信号（π 比值 = 28.7）定位于第 5 染色体 *ABC1K7*，其 Y→F 错义突变将肉眼可选的红棕色果皮性状与甜水代谢重编程直接关联。
- **CT 表型与代谢组双重验证**：授粉后 2 个月 W5 的氨基酸投入为 CK 的 35 倍，驱动固态胚乳细胞化提前 2 个月（4 个月 vs. 6 个月）。

## 摘要

甜水椰子（*Cocos nucifera* L.，TSS ≥ 6 Brix°）在鲜食饮品市场附加值高，但传统种质评价需测定 36 项指标、耗时约 36 个月，严重制约育种效率。本研究回顾 2003–2026 年有记录的海南椰子育种实践，构建了**正向–反向分析框架**：*正向路径*复盘了通过两阶段统计降维将 36 项指标精简为 5 项核心因子（效率提升 86%），并选育出文椰 5 号与文椰 6 号（TSS 7.5–8.2 Brix°、单株年产 120–350 果）的育种历程；*反向路径*整合代谢组、CT 表型组、转录组与 135 个重测序个体（W5 45、W6 19、CK 71；与 135 份种质表型面板为两套样本）的群体基因组数据检验其分子基础。结果表明，核心指标 TSS 并非单纯反映含糖量，而是发育加速的综合代理指标；全基因组最强选择清除（π 比值 = 28.7）收敛于 Chr5 的 *ABC1K7* Y→F 错义突变，证实精简后的 5 指标体系精准捕获了单个主效多效性位点的表型足迹。

## 仓库目录

| 路径 | 说明 |
|:-----|:-----|
| `HR-01_v11.md` | 论文完整手稿（HR-01 V11） |
| `figures/Fig1.{pdf,png}` | Figure 1：正向–反向分析框架 |
| `figures/HR_Fig1_framework.{pdf,png}` | 正向–反向框架高清示意图 |
| `figures/Fig2.tiff` | Figure 2：主成分分析与 36 → 5 指标精简 |
| `figures/Fig3.{pdf,png}` | Figure 3：多组学向 *ABC1K7* 位点的收敛验证 |
| `figures/HR_Fig3_ABC1K7_convergence.{pdf,png}` | *ABC1K7* 收敛细节图 |

## 相关研究仓库（中国热科院椰子研究所研究平台）

- [`pbj-abc1k7`](https://github.com/suncx-catas/pbj-abc1k7) — *ABC1K7* 调控椰子驯化防御释放与碳重分配的多组学证据
- [`icp-24snp`](https://github.com/suncx-catas/icp-24snp) — 椰子品种工业原料鉴定的 24-SNP 芯片面板
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — 椰子液/固胚乳多组织发育代谢图谱
- [`jxb-endo-dev`](https://github.com/suncx-catas/jxb-endo-dev) — 椰子胚乳液态向固态发育转变的多组学解析
- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — 椰子胚乳驯化中的转录精简与转录后解偶联
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — 椰子初生加厚分生组织跨物种功能对齐框架

## 数据获取

本仓库仅含手稿与图文件；源数据与分析脚本不在本仓库内，尚待存入（2026-12-13 核查：palm.suncx.top 可达，但目前仅托管 THESEUS 工具与 17 物种 PPR 全谱，未托管本研究的源数据与分析脚本；相关材料入仓后将更新此声明）。MetaboLights 尚无登录号（pending）。2026-12-13 经提交者 NCBI Submission Portal 账号核实：BioProject PRJNA1477953（"Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication"）为作者上传的 RNA-seq 数据——27 个样本（W5/W6/CK × TP1/TP2/TP3 × 3 个生物学重复；NovaSeq 6000 双端 150 bp，约 6 Gb/样本；BioSample SAMN60825199–SAMN60825225；SRA run SRR39650742–SRR39650768）——目前处于 embargo 状态（to be released），计划 2027-12-31 公开释放；在此之前公开检索不到属正常。此前将此登录号描述为“genomic data”有误；其为胚乳 RNA-seq 数据。

## 许可协议

MIT License
