# 阶段3执行日志：样本扩展与可比矩阵构建

日期：2026-05-20（UTC）

## 目标
在阶段2方法框架已固化的前提下，进入阶段3执行：
1. 扩展样本（CNR / ARLP / METC）
2. 逐项补齐指标
3. 完成单位统一与矩阵化对比

## 阶段3输入（承接阶段2）
- 口径与校验规则沿用 `stage2_coal_research_phase2_step1.md`：
  - 不混用季度与年度
  - 指引与已实现值分列
  - 披露缺口标注 `N/A-Disclosure Gap`
  - 单位统一目标：USD/metric ton（保留原始单位）

## 新增公司：SEC一手来源索引（已建立）

### 1) Core Natural Resources (CNR)
- SEC 公司检索入口（后续用于10-K/10-Q/8-K抓取）
- 状态：已建索引，待逐指标提取

### 2) Alliance Resource Partners (ARLP)
- SEC 公司检索入口（后续用于10-K/10-Q/8-K抓取）
- 状态：已建索引，待逐指标提取

### 3) Ramaco Resources (METC)
- SEC 公司检索入口（后续用于10-K/10-Q/8-K抓取）
- 状态：已建索引，待逐指标提取

## 阶段3主表模板（执行版）

> 说明：仅填写“直接披露值”；推导值单独列示并标注公式。

| 公司 | 煤种分类 | 期间 | 原始吨位单位 | 实现价(原始) | 实现价(USD/metric ton) | 现金成本(原始) | 现金成本(USD/metric ton) | 运费/物流 | 指数关联 | 合同覆盖率 | CFO | FCF | 股东回报(分红+回购) | 校验状态 |
|---|---|---|---|---:|---:|---:|---:|---|---|---:|---:|---:|---:|---|
| CNR | 待分类 | FY2025 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | 待提取 |
| ARLP | 动力煤（预分类） | FY2025 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | 待提取 |
| METC | 冶金煤（预分类） | FY2025 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | 待提取 |

## 本轮已执行项
- [x] 阶段3执行文件创建
- [x] 扩展样本纳入（CNR/ARLP/METC）
- [x] 执行版可比矩阵模板创建
- [x] 与阶段2口径衔接说明

## 本轮未完成项（下一步立即执行）
- [ ] 为 CNR/ARLP/METC 填入 FY2025 直接披露值（10-K优先）
- [ ] 完成 short ton -> metric ton 统一换算并复核
- [ ] 完成公司内跨文件勾稽（10-K vs 8-K）
- [ ] 输出“冶金煤 vs 动力煤”完整比较表
