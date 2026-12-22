# PCB 07 · SOUL-EEG

## Human vs. Knit  ·  人工与 Knit 布局对比

**正面少了 35 个，翻到背面就清楚了**  
A 是 Knit，B 是人工。50 对入选输入中有 49 对距离增加。主控相关的 20 对合计缩短了约 13%。

**35 placements moved to the back. What happened to the inputs?**  
A is Knit, B is the engineer. 49 of 50 input gaps increased. The 20 controller pairs were about 13% shorter in total.

[**Download interactive comparison · 下载离线对照页**](https://github.com/knitpcb/pcb-case-07/raw/refs/heads/main/layout-comparison.html)　|　[**Pad pairs · 逐对数据**](./pairs.csv)　|　[**Groups · 分组结果**](./groups.csv)

Open the downloaded HTML locally. It includes both sides, matched 3D illustrations and all 124 eligible pairs. Click a row to locate both pads.  
下载 HTML 后本地打开。点击数据行，可同步查看两版的焊盘位置。模型按工程坐标重建，器件外形为示意。

| SOUL EEG | Engineer 人工 | Knit |
|---|---:|---:|
| Top / back · 正面 / 背面位号 | 183 / 0 | 148 / 35 |
| Closer pairs · 较近的对数 | 80 | 44 |
| Selected gaps · 直线距离合计 | 1,332.27 mm | 1,537.76 mm |
| Placement time · 布局用时 | Unrecorded 未记录 | 173.7 s |

- **Scope** — 183 designators, 19 fixed. The fixed set comes from the supplied run configuration. One proposal, seed 1, effort 0.8. The kit provides an original Altium project and a proposed placement, without a second routed PcbDoc.
- **Measure** — 124 of 141 named nets with exactly two pads on two different components. Both components must be on top in both layouts. Rotate the pad offsets around each component origin and translate to the new position. Add the direct XY distances between pad centers. Change relative to manual is **+15.42%**. This does not measure copper length or electrical quality.
- **范围**　共 183 个位号，固定 19 个。固定件沿用该案例的输入配置。 单次运行，种子 1，effort 0.8。原板有 AD 工程，Knit 侧提供候选位置数据。没有第二份已布线的 PcbDoc，也没有人工实测用时。
- **复算**　141 条有名网络各连接两个不同器件上的两个焊盘。只保留两版均在顶面的 124 对。以封装原点为基准，按转角和位移还原焊盘中心，逐对量取平面直线距离后求和。Knit 相对人工变化 **+15.42%**。不据此推断实际走线长度或电气性能。

<details>
<summary>Recalculate from the same AD kit · 用同一份工程包复算</summary>

Download [compare_layout.py](./compare_layout.py) and the original ZIP below into the same directory. Python 3.9+ with the standard library is sufficient.  
将脚本和下方原始 ZIP 放在同一目录运行。在 recalculated 文件夹可查看各网的两端坐标、分组、换面位号及排除项。

~~~sh
python compare_layout.py
~~~

In pairs.csv, h and k denote original and proposed XY coordinates in millimeters. Delta is Knit minus manual. Positive values indicate longer gaps. The supplementary all-net-spans.csv instead adds X and Y spans of component origins on each named, multi-component net.  
pairs.csv 中 h 与 k 对应两版的焊盘坐标，单位为毫米。差值等于 Knit 减人工。另附的 all-net-spans.csv 统计全部跨器件有名网络的器件原点横纵跨度之和，独立于片中指标。

</details>

## Original engineering kit · 原始参考工程

[**Download the engineering kit · 下载参考工程**](https://github.com/knitpcb/pcb-case-07/raw/refs/heads/main/PCB-07-SOUL-EEG-AD.zip)

Original Altium project and a placement proposal. Extract the ZIP and open **compare.html** locally. Select a designator, switch sides or click a measurement row. No network connection is required.

完整解压后，打开 **compare.html**，可离线检索位号、切换板面、点选测量数据。用 Altium Designer 打开项目时请保留目录结构。

## Two resistors stayed on top. Which inputs split?  
**16 颗电阻留下两颗，哪两路分了面？**

Of the 16 input resistors, 14 moved to the back. The ones that remained on top, **R2 and R9**, are on different channels and opposite input legs.

| Channel | Positive leg | Negative leg | Top resistor |
|---|---|---|---|
| 1 | R1 · C1 · U3.16 | R2 · C2 · U3.15 | R2 |
| 5 | R9 · C9 · U3.8 | R10 · C10 · U3.7 | R9 |

1. Highlight `IN1P_1` and `IN1N_1` in the original PCB. The two resistors are 4.99 kΩ and the capacitors are 4.7 nF.
2. Filter the proposal by side. Channel 1’s R-to-C footprint origins started 2.794 mm apart on each leg. Projected separations are now 7.110 and 12.907 mm. The latter crosses sides. Board thickness is excluded.
3. Look up channel 5. Compare vias, copper paths and reference continuity after routing. Placement data do not establish noise, signal quality or clinical suitability.

16 颗输入电阻中，14 颗去了底面，留在顶面的 **R2 和 R9** 分属第一路负端和第五路正端。

1. 在原板分别高亮 `IN1P_1` 和 `IN1N_1`。查 R1、R2 的 4.99 kΩ 和 C1、C2 的 4.7 nF。
2. 按面筛选候选位置。第一路两支的电阻到电容原点距离，原来都是 2.794 mm，候选布局里分别为 7.110 和 12.907 mm。后者跨面，平面投影不含板厚。
3. 自己核对第五路，再在布线后比较实际走线、过孔和参考平面的连续性。仅凭位置无法判断噪声或信号质量。本包只供 PCB 布局教学。

[ADS1299 pin definitions](https://www.ti.com/lit/ds/symlink/ads1299.pdf)

## Contents · 文件说明

- `01-altium/` contains the original PrjPcb, PcbDoc and supplied schematics.
- `02-placement/` contains the recorded candidate positions, layout preview and check report. The run used cluster placement, seed 1 and effort 0.8. Only placement was exported. There is **no routed candidate PcbDoc**. No missing parts or violations in the provided report is a placement result only.
- `audit/` contains original and candidate coordinates, source references, fixed parts, original pads and the calculations. Distances use one coordinate system at a time. Side codes are T for top and B for bottom.

`01-altium` 为原始 AD 工程。`02-placement` 提供本次候选布局的坐标、预览和核查报告，种子为 1，effort 为 0.8。流程没有输出候选 PcbDoc。报告中的零违规、零漏放仅限该次布局检查。`audit` 含两份位置表、源位号、固定件、原板焊盘和复算结果。

The crosswalk maps the position label U2 to the source label U2-3.3.

位置表中的 U2 对应源位号 U2-3.3。

## Verify · 复核

Run `python verify.py` with Python 3.8+ next to the downloaded ZIP and its SHA256SUMS.txt, or run the copy inside the extracted kit. No additional packages are required. It checks file hashes, project document references and the supplied data exports. The viewer plots footprint origins from above. It omits tracks, pads and component bodies.

用 Python 3.8 以上版本运行 `python verify.py`，即可校验文件摘要、项目文档引用和导出表计算。对照页始终以顶面俯视显示原点。焊盘、实体、布线、装配和设计规则请在工程里另行复核。

Source materials retain their original notices and terms. Machine-local paths and unavailable project links have been cleaned where applicable. External libraries, templates and output jobs may be absent. Review a working copy before making changes or manufacturing.

原始资料保留原有权利声明和使用条款。公开副本整理了本机路径和无效工程引用，可能不含外部库、模板或输出任务。请在副本上操作，投产前由工程师复核。

[Knit](https://knitpcb.com)
