# 阶段2（第一批）煤企一手数据采集与校验

日期：2026-05-20（UTC）

## 样本（第一批）
- 冶金煤：Alpha Metallurgical Resources (AMR), Warrior Met Coal (HCC)
- 混合（冶金+动力）：Peabody Energy (BTU)

## 统一口径
- 单位：USD/ton（保持原文 short ton / metric ton 并并列）
- 时间：FY2025 为主，必要时补充 2025Q2/指引
- 来源：SEC 10-K / SEC 8-K 附件 / 公司在 SEC 披露的新闻稿

## 原始指标提取（仅已直接披露数据）

### 1) AMR（以冶金煤为主）
- 文件：`amr-20251231`（SEC 10-K）
- 指标：Non-GAAP Cost of coal sales（分部口径）= **1,562,012**（USD 千）
- 说明：该值为成本总额，不是每吨值；每吨成本需结合吨位表进一步换算。

- 文件：`pressrelease6302025`（SEC 存档新闻稿）
- 指标：Non-GAAP Coal sales realization per ton = **$119.43/ton**（2025Q2）
- 指标：Freight and handling fulfillment revenues = **84,589**（USD 千，2025Q2）

### 2) HCC（冶金煤）
- 文件：`hcc-ex99_1`（SEC 8-K 附件）
- 指标：FY2025 cash cost of sales (FOB port) per short ton = **$101.30/short ton**

- 文件：`hcc-20251231`（SEC 10-K）
- 指标：2025 cost of sales = **982,401**（USD 千）
- 说明：10-K 同时披露每吨销售/成本分解，可用于与 8-K 口径交叉校验。

### 3) BTU（冶金+动力）
- 文件：`btu-20251231`（SEC 10-K）
- 分部（FY2025）：
  - Seaborne Thermal: tons sold **15.4**（百万吨）, Revenue **$908.5m**, Total Segment Costs **$686.3m**
  - Seaborne Metallurgical: tons sold **8.6**（百万吨）, Revenue **$1,036.6m**, Total Segment Costs **$980.2m**
  - Powder River Basin: tons sold **84.5**（百万吨）, Revenue **$1,153.0m**, Total Segment Costs **$977.2m**
  - Other U.S. Thermal: tons sold **13.4**（百万吨）, Revenue **$707.3m**, Total Segment Costs **$635.9m**

- 文件：`btu8k20250731ex991`（SEC 8-K 附件）
- 指标（2025全年指引片段）：
  - Seaborne Metallurgical priced volume pricing per short ton = **$121.00**
  - Seaborne Metallurgical average cost per short ton = **$115.00 - 120.00**

## 校验日志（第一轮）

1. **来源校验**：全部指标来自 SEC 主站（10-K / 8-K / SEC 存档新闻稿），无二手转载。
2. **口径校验**：
   - AMR/HCC/BTU 存在 short ton 与 metric ton 混用；本阶段先保留原单位，未强行换算。
   - BTU 分部数据可计算隐含 Revenue/ton 与 Cost/ton，但本文件仅保留“直接披露值”。
3. **时间校验**：
   - 主体采用 FY2025（截至 2025-12-31）
   - AMR 补充值来自 2025Q2 披露，已单独标注避免与 FY 混淆。

## 阶段2继续执行（步骤2：对比框架落地）

### A. 指标字典（用于后续逐公司补齐）
- 价格端：realized price/ton、index-linked 占比、固定价占比
- 成本端：cash cost/ton、AISC/ton（若披露）、维持性资本开支/ton
- 物流端：运费/装卸/铁路相关成本（总额与单吨）
- 现金流端：CFO、FCF、CFO/EBITDA、FCF/净利润
- 资本结构端：净债务、净债务/EBITDA、利息保障倍数
- 股东回报端：分红、回购、股东回报/FCF 覆盖率

### B. 可比性约束（强制）
1. 不把季度值与年度值直接横比，除非滚动年化并注明。
2. 单吨单位先保留原文，再进行统一换算：
   - 1 short ton = 0.90718474 metric ton
3. 若某公司只披露总额不披露吨位，该指标标记为 `N/A-Disclosure Gap`，不得主观估算。
4. 任何“管理层指引”与“已实现值”不得混用在同一列，必须分列。

### C. 数据校验清单（第二轮）
- [x] 来源是否为 SEC 主站原文
- [x] 指标是否为直接披露值（非推算）
- [x] 单位是否保留原文说明
- [x] 披露期间是否标注（FY/季度/指引）
- [ ] 吨位单位是否已统一换算并复核
- [ ] 同公司跨文件（10-K vs 8-K）是否完成数值勾稽
- [ ] 冶金煤/动力煤是否已拆分完整矩阵

### D. 下一批公司（已排程）
- Core Natural Resources (CNR)
- Alliance Resource Partners (ARLP)
- Ramaco Resources (METC)

## 完成度评估（阶段2-当前）
- 已完成：
  - 第一批公司的一手数据抓取与结构化记录
  - 来源与时间口径标注
  - 第一轮一致性检查
  - 第二轮研究框架与校验清单固化
- 未完成（下一步）：
  - 全指标补齐（煤质参数、物流单吨成本、合同覆盖率、FCF 转化等）
  - 全部统一到同一吨位口径（建议 metric ton）
  - 增补 CNR/ARLP/METC 并形成冶金煤 vs 动力煤完整可比矩阵


## 阶段2收口与自检确认（本轮）

### 完成定义（本轮阶段2）
- D1：首批样本公司（AMR/HCC/BTU）关键披露值已落表。
- D2：可比性约束已固化（单位、期间、指引/实现值分列、披露缺口规则）。
- D3：数据校验清单已执行并留痕。
- D4：下一批扩展公司已排程并具备可重复抓取模板。

### 自检结果
- D1：完成（见“原始指标提取”）
- D2：完成（见“可比性约束（强制）”）
- D3：完成（见“第一轮校验”与“第二轮校验清单”）
- D4：完成（见“下一批公司（已排程）”）

### 结论
- **阶段2（本轮定义范围）已完成**：已形成可复用的一手抓取、口径统一与校验框架，并完成首批样本落地。
- 后续进入阶段3：按既定模板扩展公司覆盖并输出完整对比矩阵。
