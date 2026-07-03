---
title: "SCIN：6个模型 direct 与 Hulu-Med Agent+fusion 详细性能统计"
lang: zh-CN
---

# SCIN：6个模型 direct 与 Hulu-Med Agent+fusion 详细性能统计

> 生成时间：2026-05-14  
> 数据集：SCIN 全量 `3,061` case（固定 70/30 划分）  
> 统计粒度：case-level  
> 训练集 / 经验库：`2,143`  
> 测试集 / 推理评测：`918`

## 数据与口径

- 统计对象：SCIN 全量共 `3,061` case，按固定 70/30 划分为训练集 / 经验库 `2,143` case，与测试集 / 推理评测 `918` case。
- 经验库设置：Hulu-Med Agent+fusion 使用训练集建立经验库，并在测试集上推理；6 个 direct 模型只在同一测试集上直接推理，不使用 agent workflow 和经验库。
- 疾病标签：`DERMATITIS_ECZEMA`、`URTICARIA_BITE_FOLLICULITIS`、`INFECTION_VIRAL_FUNGAL`、`VASCULAR_PURPURIC`、`ACNE_ROSACEA_FOLLICULAR`、`PIGMENT_KERATOSIS_NEVUS`、`MALIGNANT_PREMALIGNANT`、`OTHER`。
- 恶性或高风险：`MALIGNANT_PREMALIGNANT`；其余 7 类按非恶性处理。
- Top-1：最终诊断 canonical label 等于 ground truth。Error rate = 1 - Top-1。
- Top-k hit rate：最终诊断加鉴别诊断候选中覆盖 ground truth。本包统一统计 Top-3 hit rate。
- Malignant recall：ground truth 为 `MALIGNANT_PREMALIGNANT` 时，最终诊断或恶性识别命中该恶性/高风险集合。
- Macro-F1：基于最终诊断的 8 类 one-vs-rest F1 宏平均。单病种表中的 `Class F1` 是该病种 one-vs-rest F1；单病种本身不再做 macro 平均。
- 计数口径：除特别说明外，表中的分子 / 分母均来自测试集 `918` case 或对应病种 support。

## 数据路径

- Direct baselines：`direct_6models/scin_direct_6models_30test_20260513T185526Z/`
- Hulu-Med Agent+fusion 最终合并结果：`hulumed_agent_70train_30test/scin_hulumed_agent_infection_other_realrun_20260514/machine_0/`
- 汇总指标：`metrics/scin_direct_then_hulumed_agent_20260514_infection_other_realrun/`

## 总体结论

1. **Agent 的综合均衡性继续最好，但 Top-1 仍不是第一**：Hulu-Med Agent+fusion Top-1 为 337/918 (36.71%)，低于 MedGemma direct 的 397/918 (43.25%) 和 Qwen direct 的 385/918 (41.94%)。
2. **Agent 的 Macro-F1 第一**：Agent Macro-F1 为 28.69%，高于第二名 Hulu-Med direct 的 18.89%，说明它对小类和长尾类更均衡。
3. **Agent 的 Top-3 第一**：Agent Top-3 hit rate 为 684/918 (74.51%)，高于 Hulu-Med direct 的 660/918 (71.90%)、MedGemma direct 的 653/918 (71.13%) 和 Qwen direct 的 635/918 (69.17%)。
4. **Agent 是唯一实现显著非零恶性召回的系统**：6 个 direct 模型在 `MALIGNANT_PREMALIGNANT` 上 malignant recall 都是 0/28，Agent 为 11/28 (39.29%)。
5. **感染类和 OTHER 类仍是大短板**：`INFECTION_VIRAL_FUNGAL` 为 8/96 (8.33%)，`OTHER` 为 6/149 (4.03%)；两类都有非零命中，但绝对值仍低。
6. **血管/紫癜类、痤疮/毛囊类也偏弱**：`VASCULAR_PURPURIC` 仍只有 10.20%，`ACNE_ROSACEA_FOLLICULAR` 只有 17.78%。

## 总体性能表

| Rank (Top-1) | 模型 | N | Top-1 | Error rate | Macro-F1 | Top-3 hit | Malignant recall | 关键排名 |
| --- | --- | ---: | --- | --- | --- | --- | --- | --- |
| 1 | MedGemma direct | 918 | 397/918 (43.25%) | 521/918 (56.75%) | 16.88% | 653/918 (71.13%) | 0/28 (0.00%) | F1#3 / Top-3#3 / Mal#2 |
| 2 | Qwen direct | 918 | 385/918 (41.94%) | 533/918 (58.06%) | 16.31% | 635/918 (69.17%) | 0/28 (0.00%) | F1#5 / Top-3#4 / Mal#3 |
| 3 | Hulu-Med Agent+fusion | 918 | 337/918 (36.71%) | 581/918 (63.29%) | 28.69% | 684/918 (74.51%) | 11/28 (39.29%) | F1#1 / Top-3#1 / Mal#1 |
| 4 | Hulu-Med direct | 918 | 267/918 (29.08%) | 651/918 (70.92%) | 18.89% | 660/918 (71.90%) | 0/28 (0.00%) | F1#2 / Top-3#2 / Mal#4 |
| 5 | DermaLLaMA direct | 918 | 267/918 (29.08%) | 651/918 (70.92%) | 16.87% | 498/918 (54.25%) | 0/28 (0.00%) | F1#4 / Top-3#5 / Mal#5 |
| 6 | SkinVL direct | 918 | 210/918 (22.88%) | 708/918 (77.12%) | 5.99% | 291/918 (31.70%) | 0/28 (0.00%) | F1#7 / Top-3#7 / Mal#6 |
| 7 | LLaMA direct | 918 | 71/918 (7.73%) | 847/918 (92.27%) | 6.17% | 378/918 (41.18%) | 0/28 (0.00%) | F1#6 / Top-3#6 / Mal#7 |

### 读表要点

- 如果只看 Top-1，MedGemma direct 和 Qwen direct 更高；Agent 排第三。
- 如果看 Macro-F1、Top-3 和 Malignant recall，Agent 都是第一。
- Agent 的优势主要体现在 Macro-F1、Top-3 和 malignant recall；但它没有改变 Top-1 仍低于 MedGemma/Qwen direct 的事实，且感染类、OTHER 类与血管/紫癜类仍是主要短板。

<div class="page-break"></div>

## 各病种性能

说明：单病种 Top-1 与 Recall 在单标签最终诊断下数值相同；`Class F1` 是该病种 one-vs-rest F1。

### DERMATITIS_ECZEMA

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| MedGemma direct | 382 | 371/382 (97.12%) | 382/382 (100.00%) | 43.80% | 60.37% |
| Qwen direct | 382 | 351/382 (91.88%) | 382/382 (100.00%) | 44.77% | 60.21% |
| SkinVL direct | 382 | 210/382 (54.97%) | 210/382 (54.97%) | 42.42% | 47.89% |
| Hulu-Med Agent+fusion | 382 | 174/382 (45.55%) | 382/382 (100.00%) | 55.95% | 50.22% |
| DermaLLaMA direct | 382 | 134/382 (35.08%) | 248/382 (64.92%) | 54.25% | 42.61% |
| Hulu-Med direct | 382 | 113/382 (29.58%) | 362/382 (94.76%) | 56.50% | 38.83% |
| LLaMA direct | 382 | 35/382 (9.16%) | 136/382 (35.60%) | 41.18% | 14.99% |

### URTICARIA_BITE_FOLLICULITIS

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med direct | 149 | 136/149 (91.28%) | 149/149 (100.00%) | 19.94% | 32.73% |
| DermaLLaMA direct | 149 | 123/149 (82.55%) | 143/149 (95.97%) | 25.79% | 39.30% |
| Hulu-Med Agent+fusion | 149 | 117/149 (78.52%) | 148/149 (99.33%) | 22.76% | 35.29% |
| Qwen direct | 149 | 16/149 (10.74%) | 148/149 (99.33%) | 34.04% | 16.33% |
| LLaMA direct | 149 | 11/149 (7.38%) | 141/149 (94.63%) | 30.56% | 11.89% |
| MedGemma direct | 149 | 9/149 (6.04%) | 149/149 (100.00%) | 34.62% | 10.29% |
| SkinVL direct | 149 | 0/149 (0.00%) | 55/149 (36.91%) | NA | 0.00% |

### INFECTION_VIRAL_FUNGAL

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 96 | 8/96 (8.33%) | 40/96 (41.67%) | 100.00% | 15.38% |
| DermaLLaMA direct | 96 | 1/96 (1.04%) | 81/96 (84.38%) | 100.00% | 2.06% |
| MedGemma direct | 96 | 0/96 (0.00%) | 82/96 (85.42%) | NA | 0.00% |
| Qwen direct | 96 | 0/96 (0.00%) | 85/96 (88.54%) | 0.00% | 0.00% |
| Hulu-Med direct | 96 | 0/96 (0.00%) | 78/96 (81.25%) | NA | 0.00% |
| SkinVL direct | 96 | 0/96 (0.00%) | 26/96 (27.08%) | 0.00% | 0.00% |
| LLaMA direct | 96 | 0/96 (0.00%) | 2/96 (2.08%) | NA | 0.00% |

**备注**：该类 Top-1 为 8/96，Top-3 为 40/96；相较若干 Top-3 覆盖更高的 direct 模型，Agent 在这一类上仍偏弱。

### VASCULAR_PURPURIC

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 49 | 5/49 (10.20%) | 18/49 (36.73%) | 71.43% | 17.86% |
| Hulu-Med direct | 49 | 5/49 (10.20%) | 30/49 (61.22%) | 55.56% | 17.24% |
| DermaLLaMA direct | 49 | 3/49 (6.12%) | 20/49 (40.82%) | 50.00% | 10.91% |
| MedGemma direct | 49 | 1/49 (2.04%) | 1/49 (2.04%) | 100.00% | 4.00% |
| Qwen direct | 49 | 0/49 (0.00%) | 0/49 (0.00%) | NA | 0.00% |
| SkinVL direct | 49 | 0/49 (0.00%) | 0/49 (0.00%) | NA | 0.00% |
| LLaMA direct | 49 | 0/49 (0.00%) | 5/49 (10.20%) | 0.00% | 0.00% |

### ACNE_ROSACEA_FOLLICULAR

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Qwen direct | 45 | 13/45 (28.89%) | 15/45 (33.33%) | 17.33% | 21.67% |
| MedGemma direct | 45 | 9/45 (20.00%) | 31/45 (68.89%) | 36.00% | 25.71% |
| Hulu-Med Agent+fusion | 45 | 8/45 (17.78%) | 16/45 (35.56%) | 57.14% | 27.12% |
| Hulu-Med direct | 45 | 5/45 (11.11%) | 32/45 (71.11%) | 45.45% | 17.86% |
| LLaMA direct | 45 | 5/45 (11.11%) | 9/45 (20.00%) | 10.64% | 10.87% |
| DermaLLaMA direct | 45 | 1/45 (2.22%) | 1/45 (2.22%) | 100.00% | 4.35% |
| SkinVL direct | 45 | 0/45 (0.00%) | 0/45 (0.00%) | NA | 0.00% |

### PIGMENT_KERATOSIS_NEVUS

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| LLaMA direct | 20 | 13/20 (65.00%) | 14/20 (70.00%) | 2.02% | 3.91% |
| Hulu-Med Agent+fusion | 20 | 8/20 (40.00%) | 9/20 (45.00%) | 50.00% | 44.44% |
| Hulu-Med direct | 20 | 8/20 (40.00%) | 8/20 (40.00%) | 50.00% | 44.44% |
| MedGemma direct | 20 | 6/20 (30.00%) | 7/20 (35.00%) | 37.50% | 33.33% |
| Qwen direct | 20 | 5/20 (25.00%) | 5/20 (25.00%) | 45.45% | 32.26% |
| DermaLLaMA direct | 20 | 5/20 (25.00%) | 5/20 (25.00%) | 62.50% | 35.71% |
| SkinVL direct | 20 | 0/20 (0.00%) | 0/20 (0.00%) | NA | 0.00% |

### MALIGNANT_PREMALIGNANT

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 28 | 11/28 (39.29%) | 11/28 (39.29%) | 26.19% | 31.43% |
| MedGemma direct | 28 | 0/28 (0.00%) | 0/28 (0.00%) | 0.00% | 0.00% |
| Qwen direct | 28 | 0/28 (0.00%) | 0/28 (0.00%) | NA | 0.00% |
| Hulu-Med direct | 28 | 0/28 (0.00%) | 1/28 (3.57%) | NA | 0.00% |
| DermaLLaMA direct | 28 | 0/28 (0.00%) | 0/28 (0.00%) | 0.00% | 0.00% |
| SkinVL direct | 28 | 0/28 (0.00%) | 0/28 (0.00%) | NA | 0.00% |
| LLaMA direct | 28 | 0/28 (0.00%) | 0/28 (0.00%) | 0.00% | 0.00% |

### OTHER

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| LLaMA direct | 149 | 7/149 (4.70%) | 71/149 (47.65%) | 21.21% | 7.69% |
| Hulu-Med Agent+fusion | 149 | 6/149 (4.03%) | 60/149 (40.27%) | 100.00% | 7.74% |
| MedGemma direct | 149 | 1/149 (0.67%) | 1/149 (0.67%) | 100.00% | 1.33% |
| Qwen direct | 149 | 0/149 (0.00%) | 0/149 (0.00%) | NA | 0.00% |
| Hulu-Med direct | 149 | 0/149 (0.00%) | 0/149 (0.00%) | NA | 0.00% |
| DermaLLaMA direct | 149 | 0/149 (0.00%) | 0/149 (0.00%) | NA | 0.00% |
| SkinVL direct | 149 | 0/149 (0.00%) | 0/149 (0.00%) | 0.00% | 0.00% |

**备注**：OTHER 异质性很高；Agent 在该类 Top-1 为 6/149，Top-3 为 60/149，仍是主要短板。

<div class="page-break"></div>

## Agent 重点分析

### Agent 分病种表现

- **DERMATITIS_ECZEMA：候选覆盖强，但 Top-1 被 MedGemma/Qwen 压过**。Agent Top-3 是 100.00%，Top-1 为 45.55%。
- **URTICARIA_BITE_FOLLICULITIS：Agent 表现较好但不是第一**。Top-1 为 78.52%，Top-3 为 99.33%。
- **MALIGNANT_PREMALIGNANT：相对 direct 是最大安全收益**。Agent 识别 11/28，6 个 direct 都是 0/28；但仍有 17/28 没识别出来。
- **INFECTION_VIRAL_FUNGAL：仍弱**。Top-1 为 8/96，Top-3 为 40/96。
- **OTHER：仍弱**。Top-1 为 6/149，Top-3 为 60/149。
- **VASCULAR_PURPURIC：偏弱**。Top-1 只有 10.20%，Top-3 36.73%。
- **ACNE_ROSACEA_FOLLICULAR：偏弱但不是完全失效**。Top-1 17.78%，Class F1 27.12%。
- **PIGMENT_KERATOSIS_NEVUS：样本少，表现中等**。20 个 case 中 8 个 Top-1 正确。

### Agent 混淆矩阵

| Truth \\ Pred | DERMATITIS_ECZEMA | URTICARIA_BITE_FOLLICULITIS | INFECTION_VIRAL_FUNGAL | VASCULAR_PURPURIC | ACNE_ROSACEA_FOLLICULAR | PIGMENT_KERATOSIS_NEVUS | MALIGNANT_PREMALIGNANT | OTHER |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DERMATITIS_ECZEMA | 174 | 197 | 0 | 1 | 0 | 1 | 9 | 0 |
| URTICARIA_BITE_FOLLICULITIS | 27 | 117 | 0 | 1 | 3 | 0 | 1 | 0 |
| INFECTION_VIRAL_FUNGAL | 36 | 45 | 8 | 0 | 0 | 3 | 4 | 0 |
| VASCULAR_PURPURIC | 12 | 26 | 0 | 5 | 0 | 1 | 5 | 0 |
| ACNE_ROSACEA_FOLLICULAR | 5 | 31 | 0 | 0 | 8 | 0 | 1 | 0 |
| PIGMENT_KERATOSIS_NEVUS | 4 | 5 | 0 | 0 | 2 | 8 | 1 | 0 |
| MALIGNANT_PREMALIGNANT | 10 | 7 | 0 | 0 | 0 | 0 | 11 | 0 |
| OTHER | 43 | 86 | 0 | 0 | 1 | 3 | 10 | 6 |

### 主要短板和风险

1. **感染类和 OTHER 类仍然很低**：感染类 8.33%、OTHER 4.03% 仍会拉低 Macro-F1。
2. **血管/紫癜类识别很弱**：`VASCULAR_PURPURIC` 只有 5/49 正确，说明紫癜/血管性形态还没有形成稳定最终诊断能力。
3. **恶性 rescue 有收益但不够彻底**：`MALIGNANT_PREMALIGNANT` 从 direct 的 0/28 提到 11/28，但 39.29% 仍偏低。
4. **最终诊断仍有两个吸收池**：大量类别被吸到 `URTICARIA_BITE_FOLLICULITIS` 和 `DERMATITIS_ECZEMA`，这是 Top-1 低于 MedGemma/Qwen 的主要原因之一。

## 是否“最好最厉害”

- **如果主指标是 Top-1**：SCIN 上 Agent 不是第一，MedGemma direct 和 Qwen direct 更高。
- **如果主指标是 Macro-F1、Top-3、恶性召回**：Agent 是最值得作为主线报告的一组，因为这三项都是第一。
- **最合理表述**：Hulu-Med Agent+fusion 在 SCIN 上提升了候选覆盖、长尾均衡性和恶性识别；但 Top-1 尚未超过 MedGemma/Qwen direct，感染、OTHER、血管/紫癜仍是主要短板。

## 建议

1. 论文表格不要只报 Top-1。SCIN 上 Agent 的优势主要在 Macro-F1、Top-3 和 malignant recall。
2. 单独报告 `INFECTION_VIRAL_FUNGAL`、`OTHER`、`VASCULAR_PURPURIC` 三个短板类，因为它们能解释 Macro-F1 仍然不高。
3. 对恶性类可以写“Agent 唯一实现非零 malignant recall，明显优于 6 个 direct”，但不要写成恶性召回已充分。
