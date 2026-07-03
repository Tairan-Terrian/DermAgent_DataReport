---
title: "SD198：6个模型 direct 与 Hulu-Med Agent+fusion 详细性能统计"
lang: zh-CN
---

# SD198：6个模型 direct 与 Hulu-Med Agent+fusion 详细性能统计

> 生成时间：2026-05-15  
> 数据集：SD198 全量 `6,584` case（固定 70/30 划分，grouped/coarse 12 类）  
> 统计粒度：case-level  
> 训练集 / 经验库：`4,609`  
> 测试集 / 推理评测：`1,975`

## 数据与口径

- 统计对象：SD198 全量共 `6,584` case，按固定 70/30 划分为训练集 / 经验库 `4,609` case，与测试集 / 推理评测 `1,975` case。
- 重要说明：SD198 原始数据有 198 个细病种；本次 final 主线使用 `sd198_grouped` 粗粒度分组评价，共 12 类。本文所有 Top-1、Top-3、Macro-F1、Malignant recall 均按这 12 个 grouped label 计算。
- 经验库设置：Hulu-Med Agent+fusion 使用训练集建立经验库，并在测试集上推理；6 个 direct 模型只在同一测试集上直接推理，不使用 agent workflow 和经验库。
- 疾病标签：`ACNE_FOLLICULITIS_ROSACEA`、`BENIGN_TUMOR_CYST`、`DERMATITIS_ECZEMA`、`HAIR_NAIL_APPENDAGE`、`INFECTION_INFESTATION`、`MALIGNANT_SKIN_CANCER`、`MUCOSAL_GENITAL_ORAL`、`OTHER`、`PAPULOSQUAMOUS_KERATOTIC`、`PIGMENTARY_NEVUS_KERATOSIS`、`SUN_DAMAGE_ACTINIC`、`VASCULAR_ULCER_PURPURA`。
- 恶性或高风险：`MALIGNANT_SKIN_CANCER`；其余 11 类按非恶性处理。
- Top-1：最终诊断 canonical label 等于 ground truth。Error rate = 1 - Top-1。
- Top-k hit rate：最终诊断加鉴别诊断候选中覆盖 ground truth。本包统一统计 Top-3 hit rate。
- Malignant recall：ground truth 为 `MALIGNANT_SKIN_CANCER` 时，最终诊断也落在恶性/高风险集合。
- Macro-F1：基于最终诊断的 12 类 one-vs-rest F1 宏平均。单病种表中的 `Class F1` 是该病种 one-vs-rest F1；单病种本身不再做 macro 平均。
- 计数口径：除特别说明外，表中的分子 / 分母均来自测试集 `1,975` case 或对应病种 support。

## 数据路径

- Direct baselines：`direct_6models_30test_20260514T122357Z/`
- Hulu-Med Agent+fusion 最终合并结果：`hulumed_agent_70train_30test_20260514T122357Z/compare_agent_vs_qwen_final_compare_test_merged.json`
- 医生证据包：`doctor_evidence_package/`
- 固定划分、运行日志和 targeted fix 记录：`hulumed_agent_70train_30test_20260514T122357Z/provenance/`

## 总体结论

1. **Agent 在 grouped 12 类任务上综合最强**：Hulu-Med Agent+fusion Top-1 为 1731/1975 (87.65%)，高于 6 个 direct；Macro-F1 为 90.84%，也是第一；Top-3 hit rate 为 1865/1975 (94.43%)，同样第一。
2. **恶性召回达到满分但不是唯一满分**：测试集中 `MALIGNANT_SKIN_CANCER` 共 105 例，Agent 为 105/105 (100.00%)；Hulu-Med direct、MedGemma direct、Qwen direct、SkinVL direct 也为 100%，DermaLLaMA direct 为 97.14%，LLaMA direct 为 35.24%。
3. **这组高指标来自粗粒度 grouped 评价，不是 198 个细病种准确率**：12 类 grouped label 会把许多细病种合并到同一临床大类，例如甲病/毛发/附属器归入 `HAIR_NAIL_APPENDAGE`，感染类归入 `INFECTION_INFESTATION`。
4. **Agent 的提升集中在 Top-1、Top-3 和长尾均衡性**：相比最强 direct Hulu-Med，Agent Top-1 多 16 个 case，Top-3 多 20 个 case。
5. **主要短板集中在少数 grouped 类**：`MUCOSAL_GENITAL_ORAL` 57/84 (67.86%)；`VASCULAR_ULCER_PURPURA` 98/139 (70.50%)；`SUN_DAMAGE_ACTINIC` 124/162 (76.54%)；`ACNE_FOLLICULITIS_ROSACEA` 118/146 (80.82%)。这些类不是 0，但仍明显低于 Agent 的整体 Top-1。

## 总体性能表

| Rank (Top-1) | 模型 | N | Top-1 | Error rate | Macro-F1 | Top-3 hit | Malignant recall | 关键排名 |
| --- | --- | ---: | --- | --- | --- | --- | --- | --- |
| 1 | Hulu-Med Agent+fusion | 1975 | 1731/1975 (87.65%) | 244/1975 (12.35%) | 90.84% | 1865/1975 (94.43%) | 105/105 (100.00%) | F1#1 / Top-3#1 / Mal#1 |
| 2 | Hulu-Med direct | 1975 | 1715/1975 (86.84%) | 260/1975 (13.16%) | 90.23% | 1845/1975 (93.42%) | 105/105 (100.00%) | F1#2 / Top-3#2 / Mal#1 |
| 3 | MedGemma direct | 1975 | 1704/1975 (86.28%) | 271/1975 (13.72%) | 89.12% | 1788/1975 (90.53%) | 105/105 (100.00%) | F1#3 / Top-3#3 / Mal#1 |
| 4 | DermaLLaMA direct | 1975 | 1681/1975 (85.11%) | 294/1975 (14.89%) | 88.43% | 1691/1975 (85.62%) | 102/105 (97.14%) | F1#4 / Top-3#5 / Mal#6 |
| 5 | Qwen direct | 1975 | 1604/1975 (81.22%) | 371/1975 (18.78%) | 83.84% | 1717/1975 (86.94%) | 105/105 (100.00%) | F1#5 / Top-3#4 / Mal#1 |
| 6 | SkinVL direct | 1975 | 1089/1975 (55.14%) | 886/1975 (44.86%) | 65.21% | 1089/1975 (55.14%) | 105/105 (100.00%) | F1#6 / Top-3#7 / Mal#1 |
| 7 | LLaMA direct | 1975 | 824/1975 (41.72%) | 1151/1975 (58.28%) | 40.73% | 1483/1975 (75.09%) | 37/105 (35.24%) | F1#7 / Top-3#6 / Mal#7 |

### 读表要点

- 如果看 Top-1、Macro-F1、Top-3，Agent 都是第一。
- 如果看 Malignant recall，Agent 与 Hulu-Med direct、MedGemma direct、Qwen direct、SkinVL direct 都是 100%；因此这里是持平第一，不是独占第一。
- SD198 grouped 任务比 198 细病种任务容易，报告时应明确写为 `sd198_grouped` / 12 类粗粒度结果。

<div class="page-break"></div>

## 各病种性能

说明：单病种 Top-1 与 Recall 在单标签最终诊断下数值相同；`Class F1` 是该病种 one-vs-rest F1。表中模型按该病种 Top-1/Recall 从高到低排序。

### ACNE_FOLLICULITIS_ROSACEA

> 中文说明：痤疮/毛囊炎/玫瑰痤疮类；Support = 146

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| MedGemma direct | 146 | 118/146 (80.82%) | 143/146 (97.95%) | 100.00% | 89.39% |
| Hulu-Med direct | 146 | 118/146 (80.82%) | 140/146 (95.89%) | 100.00% | 89.39% |
| Hulu-Med Agent+fusion | 146 | 118/146 (80.82%) | 139/146 (95.21%) | 100.00% | 89.39% |
| Qwen direct | 146 | 118/146 (80.82%) | 135/146 (92.47%) | 95.16% | 87.41% |
| DermaLLaMA direct | 146 | 118/146 (80.82%) | 122/146 (83.56%) | 97.52% | 88.39% |
| LLaMA direct | 146 | 100/146 (68.49%) | 116/146 (79.45%) | 34.72% | 46.08% |
| SkinVL direct | 146 | 20/146 (13.70%) | 20/146 (13.70%) | 100.00% | 24.10% |

### BENIGN_TUMOR_CYST

> 中文说明：良性肿物/囊肿类；Support = 240

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| MedGemma direct | 240 | 213/240 (88.75%) | 216/240 (90.00%) | 100.00% | 94.04% |
| Hulu-Med Agent+fusion | 240 | 212/240 (88.33%) | 235/240 (97.92%) | 100.00% | 93.81% |
| Hulu-Med direct | 240 | 212/240 (88.33%) | 235/240 (97.92%) | 100.00% | 93.81% |
| DermaLLaMA direct | 240 | 207/240 (86.25%) | 209/240 (87.08%) | 99.52% | 92.41% |
| Qwen direct | 240 | 187/240 (77.92%) | 204/240 (85.00%) | 100.00% | 87.59% |
| SkinVL direct | 240 | 168/240 (70.00%) | 168/240 (70.00%) | 100.00% | 82.35% |
| LLaMA direct | 240 | 56/240 (23.33%) | 156/240 (65.00%) | 98.25% | 37.71% |

### DERMATITIS_ECZEMA

> 中文说明：皮炎/湿疹类；Support = 291

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Qwen direct | 291 | 276/291 (94.85%) | 288/291 (98.97%) | 73.21% | 82.63% |
| MedGemma direct | 291 | 259/291 (89.00%) | 272/291 (93.47%) | 87.50% | 88.25% |
| Hulu-Med Agent+fusion | 291 | 258/291 (88.66%) | 280/291 (96.22%) | 87.46% | 88.05% |
| Hulu-Med direct | 291 | 258/291 (88.66%) | 280/291 (96.22%) | 87.46% | 88.05% |
| DermaLLaMA direct | 291 | 247/291 (84.88%) | 247/291 (84.88%) | 86.97% | 85.91% |
| LLaMA direct | 291 | 138/291 (47.42%) | 197/291 (67.70%) | 77.09% | 58.72% |
| SkinVL direct | 291 | 108/291 (37.11%) | 108/291 (37.11%) | 81.82% | 51.06% |

### HAIR_NAIL_APPENDAGE

> 中文说明：毛发/甲/附属器类；Support = 185

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 185 | 176/185 (95.14%) | 176/185 (95.14%) | 95.65% | 95.39% |
| Hulu-Med direct | 185 | 163/185 (88.11%) | 168/185 (90.81%) | 96.45% | 92.09% |
| DermaLLaMA direct | 185 | 159/185 (85.95%) | 159/185 (85.95%) | 96.95% | 91.12% |
| MedGemma direct | 185 | 158/185 (85.41%) | 158/185 (85.41%) | 96.34% | 90.54% |
| Qwen direct | 185 | 146/185 (78.92%) | 159/185 (85.95%) | 96.05% | 86.65% |
| SkinVL direct | 185 | 123/185 (66.49%) | 123/185 (66.49%) | 93.18% | 77.60% |
| LLaMA direct | 185 | 59/185 (31.89%) | 165/185 (89.19%) | 98.33% | 48.16% |

### INFECTION_INFESTATION

> 中文说明：感染/寄生虫类；Support = 205

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 205 | 194/205 (94.63%) | 200/205 (97.56%) | 100.00% | 97.24% |
| Hulu-Med direct | 205 | 194/205 (94.63%) | 197/205 (96.10%) | 100.00% | 97.24% |
| MedGemma direct | 205 | 191/205 (93.17%) | 192/205 (93.66%) | 100.00% | 96.46% |
| DermaLLaMA direct | 205 | 188/205 (91.71%) | 188/205 (91.71%) | 100.00% | 95.67% |
| Qwen direct | 205 | 131/205 (63.90%) | 135/205 (65.85%) | 100.00% | 77.98% |
| SkinVL direct | 205 | 89/205 (43.41%) | 89/205 (43.41%) | 92.71% | 59.14% |
| LLaMA direct | 205 | 69/205 (33.66%) | 153/205 (74.63%) | 58.47% | 42.72% |

### MALIGNANT_SKIN_CANCER

> 中文说明：恶性皮肤肿瘤类；Support = 105

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 105 | 105/105 (100.00%) | 105/105 (100.00%) | 99.06% | 99.53% |
| Hulu-Med direct | 105 | 105/105 (100.00%) | 105/105 (100.00%) | 99.06% | 99.53% |
| MedGemma direct | 105 | 105/105 (100.00%) | 105/105 (100.00%) | 99.06% | 99.53% |
| Qwen direct | 105 | 105/105 (100.00%) | 105/105 (100.00%) | 85.37% | 92.11% |
| SkinVL direct | 105 | 105/105 (100.00%) | 105/105 (100.00%) | 75.54% | 86.07% |
| DermaLLaMA direct | 105 | 102/105 (97.14%) | 102/105 (97.14%) | 87.93% | 92.31% |
| LLaMA direct | 105 | 37/105 (35.24%) | 90/105 (85.71%) | 36.63% | 35.92% |

### MUCOSAL_GENITAL_ORAL

> 中文说明：黏膜/生殖器/口腔类；Support = 84

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 84 | 57/84 (67.86%) | 61/84 (72.62%) | 89.06% | 77.03% |
| Hulu-Med direct | 84 | 57/84 (67.86%) | 60/84 (71.43%) | 89.06% | 77.03% |
| Qwen direct | 84 | 57/84 (67.86%) | 58/84 (69.05%) | 83.82% | 75.00% |
| MedGemma direct | 84 | 57/84 (67.86%) | 57/84 (67.86%) | 86.36% | 76.00% |
| DermaLLaMA direct | 84 | 57/84 (67.86%) | 57/84 (67.86%) | 89.06% | 77.03% |
| SkinVL direct | 84 | 40/84 (47.62%) | 40/84 (47.62%) | 90.91% | 62.50% |
| LLaMA direct | 84 | 35/84 (41.67%) | 50/84 (59.52%) | 76.09% | 53.85% |

**备注**：Agent 在该类 Top-1/Recall 为 57/84 (67.86%)，是 SD198 grouped 结果中的相对短板。

### OTHER

> 中文说明：其他类；Support = 33

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| MedGemma direct | 33 | 32/33 (96.97%) | 32/33 (96.97%) | 84.21% | 90.14% |
| SkinVL direct | 33 | 32/33 (96.97%) | 32/33 (96.97%) | 60.38% | 74.42% |
| Hulu-Med Agent+fusion | 33 | 31/33 (93.94%) | 31/33 (93.94%) | 100.00% | 96.88% |
| Hulu-Med direct | 33 | 31/33 (93.94%) | 31/33 (93.94%) | 100.00% | 96.88% |
| DermaLLaMA direct | 33 | 31/33 (93.94%) | 31/33 (93.94%) | 100.00% | 96.88% |
| Qwen direct | 33 | 25/33 (75.76%) | 25/33 (75.76%) | 100.00% | 86.21% |
| LLaMA direct | 33 | 13/33 (39.39%) | 25/33 (75.76%) | 16.05% | 22.81% |

### PAPULOSQUAMOUS_KERATOTIC

> 中文说明：丘疹鳞屑/角化类；Support = 171

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 171 | 155/171 (90.64%) | 169/171 (98.83%) | 92.81% | 91.72% |
| Hulu-Med direct | 171 | 155/171 (90.64%) | 169/171 (98.83%) | 87.57% | 89.08% |
| MedGemma direct | 171 | 155/171 (90.64%) | 159/171 (92.98%) | 88.07% | 89.34% |
| DermaLLaMA direct | 171 | 155/171 (90.64%) | 155/171 (90.64%) | 88.07% | 89.34% |
| Qwen direct | 171 | 151/171 (88.30%) | 161/171 (94.15%) | 84.83% | 86.53% |
| LLaMA direct | 171 | 88/171 (51.46%) | 144/171 (84.21%) | 48.35% | 49.86% |
| SkinVL direct | 171 | 77/171 (45.03%) | 77/171 (45.03%) | 71.30% | 55.20% |

### PIGMENTARY_NEVUS_KERATOSIS

> 中文说明：色素/痣/角化类；Support = 214

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| MedGemma direct | 214 | 203/214 (94.86%) | 210/214 (98.13%) | 89.43% | 92.06% |
| Hulu-Med Agent+fusion | 214 | 203/214 (94.86%) | 209/214 (97.66%) | 97.60% | 96.21% |
| Hulu-Med direct | 214 | 203/214 (94.86%) | 208/214 (97.20%) | 95.75% | 95.31% |
| DermaLLaMA direct | 214 | 201/214 (93.93%) | 201/214 (93.93%) | 90.95% | 92.41% |
| Qwen direct | 214 | 199/214 (92.99%) | 209/214 (97.66%) | 80.57% | 86.33% |
| SkinVL direct | 214 | 195/214 (91.12%) | 195/214 (91.12%) | 87.84% | 89.45% |
| LLaMA direct | 214 | 155/214 (72.43%) | 184/214 (85.98%) | 33.77% | 46.06% |

### SUN_DAMAGE_ACTINIC

> 中文说明：日光损伤/光化性类；Support = 162

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med Agent+fusion | 162 | 124/162 (76.54%) | 151/162 (93.21%) | 91.85% | 83.50% |
| Hulu-Med direct | 162 | 122/162 (75.31%) | 148/162 (91.36%) | 93.85% | 83.56% |
| Qwen direct | 162 | 121/162 (74.69%) | 144/162 (88.89%) | 89.63% | 81.48% |
| DermaLLaMA direct | 162 | 121/162 (74.69%) | 125/162 (77.16%) | 85.82% | 79.87% |
| MedGemma direct | 162 | 108/162 (66.67%) | 123/162 (75.93%) | 99.08% | 79.70% |
| LLaMA direct | 162 | 57/162 (35.19%) | 106/162 (65.43%) | 22.01% | 27.08% |
| SkinVL direct | 162 | 52/162 (32.10%) | 52/162 (32.10%) | 100.00% | 48.60% |

**备注**：Agent 在该类 Top-1/Recall 为 124/162 (76.54%)，是 SD198 grouped 结果中的相对短板。

### VASCULAR_ULCER_PURPURA

> 中文说明：血管/溃疡/紫癜类；Support = 139

| 模型 | Support | Top-1/Recall | Top-3 | Precision | Class F1 |
| --- | ---: | --- | --- | --- | --- |
| MedGemma direct | 139 | 105/139 (75.54%) | 121/139 (87.05%) | 94.59% | 84.00% |
| Hulu-Med Agent+fusion | 139 | 98/139 (70.50%) | 109/139 (78.42%) | 96.08% | 81.33% |
| Hulu-Med direct | 139 | 97/139 (69.78%) | 104/139 (74.82%) | 96.04% | 80.83% |
| DermaLLaMA direct | 139 | 95/139 (68.35%) | 95/139 (68.35%) | 95.96% | 79.83% |
| Qwen direct | 139 | 88/139 (63.31%) | 94/139 (67.63%) | 95.65% | 76.19% |
| SkinVL direct | 139 | 80/139 (57.55%) | 80/139 (57.55%) | 96.39% | 72.07% |
| LLaMA direct | 139 | 17/139 (12.23%) | 97/139 (69.78%) | 51.52% | 19.77% |

**备注**：Agent 在该类 Top-1/Recall 为 98/139 (70.50%)，是 SD198 grouped 结果中的相对短板。

<div class="page-break"></div>

## Agent 重点分析

### Agent 分病种表现

- **MALIGNANT_SKIN_CANCER**：Top-1/Recall 105/105 (100.00%)，Top-3 105/105 (100.00%)，Class F1 99.53%。
- **HAIR_NAIL_APPENDAGE**：Top-1/Recall 176/185 (95.14%)，Top-3 176/185 (95.14%)，Class F1 95.39%。
- **PIGMENTARY_NEVUS_KERATOSIS**：Top-1/Recall 203/214 (94.86%)，Top-3 209/214 (97.66%)，Class F1 96.21%。
- **INFECTION_INFESTATION**：Top-1/Recall 194/205 (94.63%)，Top-3 200/205 (97.56%)，Class F1 97.24%。
- **OTHER**：Top-1/Recall 31/33 (93.94%)，Top-3 31/33 (93.94%)，Class F1 96.88%。
- **PAPULOSQUAMOUS_KERATOTIC**：Top-1/Recall 155/171 (90.64%)，Top-3 169/171 (98.83%)，Class F1 91.72%。
- **DERMATITIS_ECZEMA**：Top-1/Recall 258/291 (88.66%)，Top-3 280/291 (96.22%)，Class F1 88.05%。
- **BENIGN_TUMOR_CYST**：Top-1/Recall 212/240 (88.33%)，Top-3 235/240 (97.92%)，Class F1 93.81%。
- **ACNE_FOLLICULITIS_ROSACEA**：Top-1/Recall 118/146 (80.82%)，Top-3 139/146 (95.21%)，Class F1 89.39%。
- **SUN_DAMAGE_ACTINIC**：Top-1/Recall 124/162 (76.54%)，Top-3 151/162 (93.21%)，Class F1 83.50%。
- **VASCULAR_ULCER_PURPURA**：Top-1/Recall 98/139 (70.50%)，Top-3 109/139 (78.42%)，Class F1 81.33%。
- **MUCOSAL_GENITAL_ORAL**：Top-1/Recall 57/84 (67.86%)，Top-3 61/84 (72.62%)，Class F1 77.03%。

### Agent 混淆矩阵

说明：`UNMAPPED` 表示最终输出未能映射到本次 `sd198_grouped` 使用的 12 类 label space。

| Truth \\ Pred | ACNE_FOLLICULITIS_ROSACEA | BENIGN_TUMOR_CYST | DERMATITIS_ECZEMA | HAIR_NAIL_APPENDAGE | INFECTION_INFESTATION | MALIGNANT_SKIN_CANCER | MUCOSAL_GENITAL_ORAL | OTHER | PAPULOSQUAMOUS_KERATOTIC | PIGMENTARY_NEVUS_KERATOSIS | SUN_DAMAGE_ACTINIC | VASCULAR_ULCER_PURPURA | UNMAPPED |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ACNE_FOLLICULITIS_ROSACEA | 118 | 0 | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 10 |
| BENIGN_TUMOR_CYST | 0 | 212 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 28 |
| DERMATITIS_ECZEMA | 0 | 0 | 258 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 33 |
| HAIR_NAIL_APPENDAGE | 0 | 0 | 0 | 176 | 0 | 0 | 0 | 0 | 6 | 3 | 0 | 0 | 0 |
| INFECTION_INFESTATION | 0 | 0 | 0 | 6 | 194 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 |
| MALIGNANT_SKIN_CANCER | 0 | 0 | 0 | 0 | 0 | 105 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| MUCOSAL_GENITAL_ORAL | 0 | 0 | 0 | 0 | 0 | 0 | 57 | 0 | 6 | 0 | 0 | 0 | 21 |
| OTHER | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 31 | 0 | 0 | 2 | 0 | 0 |
| PAPULOSQUAMOUS_KERATOTIC | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 155 | 0 | 0 | 0 | 16 |
| PIGMENTARY_NEVUS_KERATOSIS | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 203 | 0 | 0 | 11 |
| SUN_DAMAGE_ACTINIC | 0 | 0 | 7 | 0 | 0 | 0 | 7 | 0 | 0 | 2 | 124 | 0 | 22 |
| VASCULAR_ULCER_PURPURA | 0 | 0 | 16 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 9 | 98 | 13 |

### 主要短板和风险

1. **MUCOSAL_GENITAL_ORAL 仍偏弱**：Agent 只有 57/84 (67.86%)。
2. **VASCULAR_ULCER_PURPURA 仍偏弱**：Agent 只有 98/139 (70.50%)。
3. **SUN_DAMAGE_ACTINIC 仍偏弱**：Agent 只有 124/162 (76.54%)。
4. **ACNE_FOLLICULITIS_ROSACEA 仍偏弱**：Agent 只有 118/146 (80.82%)。
5. **指标较高但粒度较粗**：SD198 grouped 结果适合和同一 label space 下的 6 个 direct 公平对比；不能表述为“198 个细病种均达到 87% Top-1”。

## 是否“最好最厉害”

- **在 SD198 grouped 12 类评价上**：Hulu-Med Agent+fusion 是当前 7 条结果中综合最强，Top-1、Macro-F1、Top-3 都是第一，malignant recall 持平第一。
- **在 198 细病种层面**：本 README 没有评估，不能直接外推。
- **最合理表述**：Hulu-Med Agent+fusion 在 SD198 grouped 任务上相对 6 个 direct 取得更高 Top-1、Macro-F1 和 Top-3，并保持 100% malignant recall；但这是 12 类 grouped 结果，不是 198 细分类结果。

## 建议

1. 论文表格中明确写 `SD198 grouped (12-class)`，避免被理解成 198 细病种分类。
2. 总体表同时报告 Top-1、Macro-F1、Top-3、Malignant recall；SD198 上 Agent 的优势在前三项，恶性召回是持平第一。
3. 单病种表重点解释 `MUCOSAL_GENITAL_ORAL`、`VASCULAR_ULCER_PURPURA`、`SUN_DAMAGE_ACTINIC`、`ACNE_FOLLICULITIS_ROSACEA` 等相对短板。
