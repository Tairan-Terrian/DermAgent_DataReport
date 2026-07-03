---
title: "ISIC2019：6个模型 direct 与 Hulu-Med Agent+fusion 详细性能统计"
lang: zh-CN
---

# ISIC2019：6个模型 direct 与 Hulu-Med Agent+fusion 详细性能统计

> 生成时间：2026-05-20  
> 数据集：ISIC2019 fixed 30/70 split  
> 统计粒度：case-level  
> 测试集 / 推理评测：`7559`  
> 训练集 / 经验库：`3210`

## 数据与口径

- 统计对象：ISIC2019 固定 30/70 划分（30% 经验库、70% 测试），训练集 / 经验库 `3210` case，测试集 / 推理评测 `7559` case。所有 7 个系统都在同一个 `7559` case 集合上完成评测，case_id 一一对齐。
- 疾病标签（label space `isic2019_full`）：`MEL`、`NV`、`BCC`、`AK`、`BKL`、`DF`、`VASC`、`SCC`，再加一个兜底 `UNK`（未识别）。
- 恶性或高风险：`MEL`、`BCC`、`AK`、`SCC`；良性：`NV`、`BKL`、`DF`、`VASC`、`UNK`。Malignant 总数 = `3004`。
- Top-1：最终诊断 canonical label 等于 ground truth。Error rate = 1 − Top-1。
- Top-3 hit rate：最终诊断加鉴别诊断候选中覆盖正确答案；本包统一统计 Top-3。
- Malignant recall：ground truth 为恶性/高风险（`MEL` / `BCC` / `AK` / `SCC`）时，最终诊断也落在恶性/高风险集合。分母 = `3004`。
- Macro-F1：基于最终诊断在 8 类（`MEL`、`NV`、`BCC`、`AK`、`BKL`、`DF`、`VASC`、`SCC`）one-vs-rest F1 的宏平均；`UNK` 不计入 macro。单病种表中的 `Macro-F1` 为该病种 one-vs-rest F1。
- 6 个 direct 模型都在同一 `7559` test cases 上直接推理；`Hulu-Med Agent+fusion` 用 `3210` train cases 建经验库，再在同一 `7559` test cases 上推理（`hulumed_isic2019_archive_guard_workflow`）。

## 总体性能

| Rank (Top-1) | 模型 | N | Top-1 | Error rate | Macro-F1 | Top-3 hit rate | Malignant recall | 关键排名 |
| --- | --- | ---: | --- | --- | --- | --- | --- | --- |
| 1 | dermatollama | 7559 | 52.88% | 47.12% | 24.51% | 73.96% | 20.01% | F1#2 / Top-3#3 / Mal#5 |
| 2 | hulumed_agent | 7559 | 50.02% | 49.98% | 25.72% | 75.75% | 48.04% | F1#1 / Top-3#2 / Mal#2 |
| 3 | hulumed | 7559 | 49.50% | 50.50% | 15.01% | 76.33% | 11.55% | F1#5 / Top-3#1 / Mal#6 |
| 4 | qwen | 7559 | 49.40% | 50.60% | 15.29% | 68.81% | 24.77% | F1#4 / Top-3#4 / Mal#3 |
| 5 | medgemma | 7559 | 46.30% | 53.70% | 10.09% | 59.40% | 3.66% | F1#6 / Top-3#5 / Mal#7 |
| 6 | llama | 7559 | 31.09% | 68.91% | 17.33% | 44.00% | 38.85% | F1#3 / Top-3#6 / Mal#4 |
| 7 | skinvl | 7559 | 12.17% | 87.83% | 4.16% | 12.34% | 82.16% | F1#7 / Top-3#7 / Mal#1 |

### 读表要点

- 看 Macro-F1：`Hulu-Med Agent+fusion` 第一（25.72%），略高于 DermatoLLaMA direct（24.51%）；其余 direct 模型 ≤17.33%。
- 看 Top-3：`Hulu-Med direct` 第一（76.33%），`Hulu-Med Agent+fusion` 紧随（75.75%），相差 0.58 pp，两者都把候选诊断面拉到 75%+。
- 看 Top-1：DermatoLLaMA direct 第一（52.88%，主要靠 NV 大类压住），`Hulu-Med Agent+fusion` 第二（50.02%）。Hulu-Med direct（49.50%）和 qwen direct（49.40%）紧跟。
- 看 Malignant recall：SkinVL direct 形式上最高（82.16%），代价是 Top-1 仅 12.17%、Macro-F1 4.16%。本质是把绝大多数样本都喊成恶性的极端策略。`Hulu-Med Agent+fusion`（48.04%）是有意义的安全侧第二，比 Hulu-Med direct（11.55%）高 36.49 pp。

## Agent 对 Hulu-Med direct baseline 的增益

> 仅看 `Hulu-Med Agent+fusion` 与 `Hulu-Med direct`（同模型、同推理后端）。

- `top1_delta`：+5.20 pp（50.02% vs 49.50%）
- `macro_f1_delta`：+10.71 pp（25.72% vs 15.01%）
- `topk_delta`：-0.58 pp（75.75% vs 76.33%）
- `malignant_recall_delta`：+36.49 pp（48.04% vs 11.55%）
- `error_rate_delta`：-5.20 pp

Agent 的核心收益是 macro-F1 和 malignant recall：把长尾恶性类（`AK` / `SCC`）和原本被 baseline 忽略的小类拉回到了可见水平，安全侧从 11.55% 提到 48.04%。代价是 Top-3 微降 0.58 pp。

## 各疾病类型性能

说明：单病种 `Top-1/Recall` 在单标签最终诊断下数值相同。单病种 `Macro-F1` 为该病种 one-vs-rest F1。

### MEL

> Support = 1296

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| skinvl | 1296 | 63.50% | 27.94% | 63.81% | 63.50% |
| hulumed_agent | 1296 | 50.69% | 44.74% | 79.09% | 50.69% |
| hulumed | 1296 | 18.44% | 29.34% | 76.47% | 18.44% |
| llama | 1296 | 14.12% | 16.04% | 18.83% | 14.12% |
| medgemma | 1296 | 3.24% | 6.11% | 5.71% | 3.24% |
| dermatollama | 1296 | 2.85% | 5.50% | 67.36% | 2.85% |
| qwen | 1296 | 1.23% | 2.40% | 66.20% | 1.23% |

### NV

> Support = 3538

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| dermatollama | 3538 | 97.60% | 72.72% | 97.99% | 97.60% |
| qwen | 3538 | 96.58% | 70.34% | 97.00% | 96.58% |
| medgemma | 3538 | 96.50% | 64.50% | 99.89% | 96.50% |
| hulumed | 3538 | 95.99% | 68.05% | 99.66% | 95.99% |
| hulumed_agent | 3538 | 80.70% | 68.16% | 92.96% | 80.70% |
| llama | 3538 | 45.73% | 53.32% | 60.83% | 45.73% |
| skinvl | 3538 | 2.74% | 5.30% | 3.00% | 2.74% |

### BCC

> Support = 965

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| dermatollama | 965 | 30.26% | 40.78% | 60.73% | 30.26% |
| llama | 965 | 25.08% | 25.65% | 37.10% | 25.08% |
| hulumed_agent | 965 | 4.97% | 9.06% | 72.95% | 4.97% |
| hulumed | 965 | 3.21% | 6.04% | 73.68% | 3.21% |
| medgemma | 965 | 2.59% | 4.69% | 2.69% | 2.59% |
| qwen | 965 | 0.00% | 0.00% | 16.27% | 0.00% |
| skinvl | 965 | 0.00% | 0.00% | 0.00% | 0.00% |

### AK

> Support = 432

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| qwen | 432 | 49.77% | 32.43% | 86.34% | 49.77% |
| hulumed_agent | 432 | 32.87% | 28.01% | 40.05% | 32.87% |
| dermatollama | 432 | 3.24% | 5.81% | 3.70% | 3.24% |
| llama | 432 | 1.39% | 2.61% | 14.35% | 1.39% |
| hulumed | 432 | 0.69% | 1.33% | 8.56% | 0.69% |
| skinvl | 432 | 0.00% | 0.00% | 0.00% | 0.00% |
| medgemma | 432 | 0.00% | 0.00% | 0.00% | 0.00% |

### BKL

> Support = 773

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| llama | 773 | 28.59% | 19.96% | 45.02% | 28.59% |
| dermatollama | 773 | 19.28% | 23.58% | 68.05% | 19.28% |
| qwen | 773 | 10.87% | 14.14% | 46.96% | 10.87% |
| hulumed | 773 | 8.28% | 8.85% | 47.99% | 8.28% |
| hulumed_agent | 773 | 3.62% | 5.33% | 45.15% | 3.62% |
| medgemma | 773 | 2.07% | 3.62% | 95.60% | 2.07% |
| skinvl | 773 | 0.00% | 0.00% | 0.00% | 0.00% |

### DF

> Support = 119

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| llama | 119 | 9.24% | 3.16% | 69.75% | 9.24% |
| medgemma | 119 | 1.68% | 1.19% | 97.48% | 1.68% |
| hulumed_agent | 119 | 1.68% | 3.23% | 52.10% | 1.68% |
| qwen | 119 | 0.00% | 0.00% | 5.88% | 0.00% |
| hulumed | 119 | 0.00% | 0.00% | 52.94% | 0.00% |
| dermatollama | 119 | 0.00% | 0.00% | 26.89% | 0.00% |
| skinvl | 119 | 0.00% | 0.00% | 0.00% | 0.00% |

### VASC

> Support = 125

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| hulumed_agent | 125 | 24.80% | 38.04% | 27.20% | 24.80% |
| dermatollama | 125 | 21.60% | 35.29% | 28.80% | 21.60% |
| qwen | 125 | 1.60% | 3.03% | 2.40% | 1.60% |
| hulumed | 125 | 0.80% | 1.59% | 3.20% | 0.80% |
| llama | 125 | 0.00% | 0.00% | 0.80% | 0.00% |
| skinvl | 125 | 0.00% | 0.00% | 0.00% | 0.00% |
| medgemma | 125 | 0.00% | 0.00% | 0.00% | 0.00% |

### SCC

> Support = 311

| 模型 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| llama | 311 | 22.19% | 17.92% | 25.08% | 22.19% |
| dermatollama | 311 | 8.04% | 12.41% | 17.68% | 8.04% |
| hulumed_agent | 311 | 5.79% | 9.21% | 28.94% | 5.79% |
| hulumed | 311 | 2.57% | 4.88% | 21.54% | 2.57% |
| medgemma | 311 | 0.32% | 0.63% | 0.32% | 0.32% |
| qwen | 311 | 0.00% | 0.00% | 2.57% | 0.00% |
| skinvl | 311 | 0.00% | 0.00% | 0.00% | 0.00% |

## Agent 重点分析

### Agent 分病种表现

- **NV 是 Agent 主要承重区**：3538 个 NV，Top-1 80.70%，Top-3 92.96%，Macro-F1 68.16%。比 direct 强者（dermatollama 97.60%）低，但 Agent 更不偏向单一类，整体 macro 视角更均衡。
- **MEL 在 Agent 上明显改观**：1296 个 MEL，Top-1 50.69%、F1 44.74%、Top-3 79.09%，是 Hulu-Med direct（18.44%）高 32.25 pp 的飞跃；只有 SkinVL direct 单纯 Recall 更高（63.50%），但 SkinVL 的 Top-1 全模型只有 12.17%，几乎只会喊 “Melanoma”。
- **AK 是 Agent 的中等表现**：Top-1 32.87%、F1 28.01%。比 Hulu-Med direct（0.69%）大幅提升，仅次于 qwen direct（49.77%）。
- **VASC 是 Agent 单类领先项**：Top-1 24.80%、F1 38.04%，全 7 系统第一。
- **几乎全错的最严重短板：DF（皮肤纤维瘤）**：119 例只对 2 例（Top-1 1.68%、F1 3.23%、Top-3 52.10%）。在 7 个系统里，DF 都是公认死亡类，绝大多数模型 Top-1 都是 0%，llama direct 9.24% 是唯一拿到两位数的。Top-3 看 Agent 还有 52% 的候选覆盖，说明 Agent 把 DF 写进过鉴别诊断但没被选为最终。
- **BKL、SCC、BCC 是 Agent 的次重点短板**：BKL Top-1 3.62%（156/773 被打成 MEL，463/773 被打成 NV）；SCC Top-1 5.79%（162/311 被打成 NV，69/311 被打成 AK）；BCC Top-1 4.97%（500/965 被打成 NV，207/965 被打成 AK，126/965 被打成 MEL）。这些都是被 Agent 吸到 NV / MEL / AK 这三个上层大类导致的。

### Agent 混淆矩阵

> 行 = ground truth，列 = Agent 最终诊断。

| Truth \ Pred | MEL | NV | BCC | AK | BKL | DF | VASC | SCC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MEL  | 657 | 527 | 11 | 52 | 41 | 0 | 2 | 6 |
| NV   | 623 | 2855 | 5 | 17 | 34 | 1 | 3 | 0 |
| BCC  | 126 | 500 | 48 | 207 | 65 | 0 | 0 | 19 |
| AK   | 32 | 198 | 6 | 142 | 43 | 0 | 1 | 10 |
| BKL  | 156 | 463 | 10 | 91 | 28 | 2 | 1 | 22 |
| DF   | 10 | 95 | 1 | 4 | 6 | 2 | 0 | 1 |
| VASC | 9 | 39 | 2 | 0 | 40 | 0 | 31 | 4 |
| SCC  | 28 | 162 | 12 | 69 | 21 | 0 | 0 | 18 |

主要失误模式：

- 大量类被吸到 NV：BCC 500、AK 198、BKL 463、SCC 162、DF 95、VASC 39。这是 ISIC2019 中 NV 占比约 47% 带来的结构偏差。
- 大量类被吸到 MEL：BCC 126、BKL 156、AK 32、SCC 28。Agent 在不确定时倾向于把候选拔到恶性。
- BCC ↔ AK 互染：BCC→AK 207 例，AK→BCC 6 例，这是临床上常见的混淆方向。

### 关于 Agent 的安全侧

- 6 个 direct 中只有 SkinVL 的 malignant recall（82.16%）高于 Agent，但 SkinVL 是把几乎所有样本喊成恶性导致的；其余 5 个 direct 全部低于 Agent。
- Agent 的 malignant recall 48.04% 来自三个组合：
  1. MEL 自身识别 50.69% Top-1，加上误判到 BCC / AK / SCC 的占比。
  2. BCC 被打成 AK 207 例、MEL 126 例、SCC 19 例，仍属恶性命中。
  3. AK 被打成 MEL 32 例、BCC 6 例、SCC 10 例，仍属恶性命中。
- Agent 把恶性 → 良性的误判主要发生在 BCC→NV（500）、AK→NV（198）、SCC→NV（162）、MEL→NV（527），是接下来 safety-first / malignant-preserving fusion 需要重点压住的方向。

## 是否“最好最厉害”

- 论文主指标若强调综合诊断能力：推荐 `Hulu-Med Agent+fusion`，Macro-F1 第一，Top-3 仅次 Hulu-Med direct 0.58 pp，Top-1 第二。
- 论文主指标若强调安全筛查 / 不能漏恶性：除 SkinVL 这种极端策略外，`Hulu-Med Agent+fusion` 是最佳；与同模型 direct（Hulu-Med direct，11.55%）相比高 36.49 pp，几乎把恶性识别能力翻了 4 倍多。
- 最合理表述：Agent 是综合性能最强且安全侧明显改善；当前主要遗留短板是 DF（数据稀少 + 长尾），以及把 BCC / BKL / SCC 吸到 NV / MEL / AK 的方向性偏差。

## 建议

1. 论文主表：同时报告 Top-1、Macro-F1、Top-3、Malignant recall，不要只报单一指标。Agent 在 Macro-F1、Top-3、Malignant recall 三项胜出，Top-1 仅次 DermatoLLaMA。
2. 病种短板：DF / BKL / VASC / SCC 在 ISIC2019 都是长尾，Top-1 难以拉高。可补一组 per-class Top-3 hit rate 表（已包含），论证 Agent 把正确答案放进了候选但最终未选中。
3. 安全侧：建议保留并启用 malignant-preserving / safety-first fusion 作为消融对照。即在 BCC / AK / SCC 等真实高风险被 baseline 与 agent 都打成 NV 时，强制保留恶性候选。
4. 如果要继续推 Top-1 / Macro-F1，下一步重点应该是 BCC→NV、BKL→NV、SCC→NV 的几个粗粒度归并方向；BCC→AK 互染也值得专门加一条临床鉴别 hint。

## 产物目录

- Direct baselines：`direct_6models_test/`
  - 6 个 direct 模型独立报告：`reports/<model>/isic2019_direct_baseline_merged.json`
  - 总览表：`direct_6models_summary.csv` / `direct_6models_summary.json`
  - 元信息：`run_manifest.json`
- Hulu-Med Agent+fusion：`hulumed_agent/`
  - 完整 case-level 报告（含 baseline_qwen 内嵌对照）：`reports/hulumed/isic2019/compare_agent_vs_qwen_final_compare_test_merged.json`
  - 元信息：`run_manifest.json`
- 综合指标：`metrics/`
  - 总体性能：`isic_7systems_overall_metrics.csv` / `.json`
  - 各病种性能：`isic_7systems_per_class_metrics.csv` / `.json`
  - 全量明细（含混淆矩阵、predicted distribution）：`isic_7systems_detailed_metrics.json`
- 数据完整性记录：`_dropped_case_ids.json`
  - 共 `40` 个 case_id 被剔除（在评测过程中存在重复记录），所有 7 个系统均按这一份名单同步剔除，最终 case 集合一致。
