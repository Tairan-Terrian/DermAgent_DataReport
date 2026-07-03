---
title: "Xiangya7：direct、MedAgent-Pro 与 Hulu-Med agent 全量正式实验统一对比"
lang: zh-CN
---

# Xiangya7：direct、MedAgent-Pro 与 Hulu-Med agent 全量正式实验统一对比

> 生成时间：2026-05-29  
> 数据集：Xiangya 7-class fixed 70/30 split  
> 统计粒度：case-level  
> 样本总数：`3000`  
> 训练集 / 经验库：`2098`  
> 测试集 / 推理评测：`902`  
> 最终评估口径：严格 7 类 exact canonical ID

## 数据与口径

- 统计对象：Xiangya 7-class 固定 70/30 划分，训练集 / 经验库 `2098` case，测试集 / 推理评测 `902` case。
- 统一比较对象：6 个 direct baseline、`MedAgent-Pro + Hulu-Med`、`Hulu-Med full agent`、`Hulu-Med no-memory agent`、`Hulu-Med no-skill agent`，共 10 条线。
- 疾病标签：`COMMON_ACNE`、`ATOPIC_DERMATITIS`、`ECZEMA_DERMATITIS`、`PSORIASIS`、`VITILIGO`、`CONDYLOMA_ACUMINATUM`、`SKIN_TUMOR`。
- 恶性或高风险：`SKIN_TUMOR`；其余 6 类按非恶性处理。
- Top-1：最终诊断 canonical label 等于 ground truth。Error rate = 1 - Top-1。
- Top-3 hit rate：最终诊断加鉴别诊断候选中覆盖正确答案。
- Malignant recall：ground truth 为 `SKIN_TUMOR` 时，最终诊断也落在恶性/高风险集合。
- Macro-F1：基于最终诊断的 7 类 one-vs-rest F1 宏平均。
- strict exact canonical ID：不做宽松 family merge；`Acne`、`Psoriasis` 等 open label 若未显式收敛到 canonical ID，不计入 Top-1 正确。

## 总体结论

1. **`Hulu-Med full agent` 是 Xiangya7 正式实验中综合最强的系统**：Top-1 `96.34%`、Macro-F1 `86.90%`、Top-3 `99.89%`、Malignant recall `100.00%`。
2. **best direct 是 `Qwen direct`，但仍明显弱于 full agent**：Top-1 `79.27%`、Macro-F1 `81.25%`。这说明仅靠更强的单次 direct 推理，并不能解决 Xiangya7 的最终 canonical landing 问题。
3. **`MedAgent-Pro + Hulu-Med` 与 `Hulu-Med no-skill agent` 在 Xiangya7 上本质上是同一条线**：不仅总体四项指标相同，而且 Top-1 逐 case 预测 `902/902` 完全一致。
4. **`Hulu-Med no-memory agent` 仍显著强于 MedAgent-Pro / no-skill agent**：说明在 Xiangya7 上，specialist skill 先于 memory 起作用，memory 的价值是进一步把边界类从系统偏差里拉回来。
5. **十条线的主要胜负点不是恶性识别，而是 `ATOPIC_DERMATITIS` / `ECZEMA_DERMATITIS` 的临床边界**。几乎所有关键差异都由这一对类别主导。
6. **strict exact canonical ID 口径揭示了 direct 系统的隐藏损失**：像 `Qwen direct` 和 `Hulu-Med direct` 经常输出 open label `Acne` / `Psoriasis`，但在正式 canonical 评价中不会自动算作正确。

## 总体性能表

| Rank (Top-1) | 系统 | N | Top-1 | Error rate | Macro-F1 | Top-3 hit rate | Malignant recall | 关键排名 |
| --- | --- | ---: | --- | --- | --- | --- | --- | --- |
| 1 | Hulu-Med full agent | 902 | 96.34% | 3.66% | 86.90% | 99.89% | 100.00% | F1#1 / Top-3#4 / Mal#1 |
| 2 | Hulu-Med no-memory agent | 902 | 86.47% | 13.53% | 78.25% | 100.00% | 100.00% | F1#3 / Top-3#1 / Mal#2 |
| 3 | MedAgent-Pro + Hulu-Med | 902 | 82.04% | 17.96% | 72.41% | 100.00% | 100.00% | F1#4 / Top-3#2 / Mal#3 |
| 4 | Hulu-Med no-skill agent | 902 | 82.04% | 17.96% | 72.41% | 100.00% | 100.00% | F1#5 / Top-3#3 / Mal#4 |
| 5 | Qwen direct | 902 | 79.27% | 20.73% | 81.25% | 81.71% | 98.77% | F1#2 / Top-3#6 / Mal#7 |
| 6 | Hulu-Med direct | 902 | 64.08% | 35.92% | 58.13% | 82.04% | 100.00% | F1#6 / Top-3#5 / Mal#5 |
| 7 | MedGemma direct | 902 | 63.86% | 36.14% | 57.65% | 81.71% | 99.38% | F1#7 / Top-3#7 / Mal#6 |
| 8 | DermaToLLaMA direct | 902 | 56.98% | 43.02% | 56.20% | 58.20% | 80.86% | F1#8 / Top-3#8 / Mal#8 |
| 9 | LLaMA direct | 902 | 10.20% | 89.80% | 11.50% | 11.75% | 0.62% | F1#9 / Top-3#9 / Mal#10 |
| 10 | SkinVL direct | 902 | 4.99% | 95.01% | 8.11% | 4.99% | 26.54% | F1#10 / Top-3#10 / Mal#9 |

### 读表要点

- Top-1 / Macro-F1 / Top-3 的综合最优系统是 `Hulu-Med full agent`，没有悬念。
- `Hulu-Med no-memory agent` 是第二梯队唯一还能维持较高 Top-1 和较高 Macro-F1 的系统。
- `MedAgent-Pro + Hulu-Med`、`Hulu-Med no-skill agent`、`Qwen direct` 构成中间梯队，但三者的错误机制不同：前两者是 AD 吸附，后者是 canonical 落点损失。
- `Hulu-Med direct` 和 `MedGemma direct` 虽然仍有一定准确率，但 Macro-F1 已明显落到第二层；`DermaToLLaMA direct` 进一步下滑；`LLaMA direct` 和 `SkinVL direct` 则接近失效基线。

## 十条线逐条分析

### Hulu-Med full agent

- 总体指标：Top-1 `96.34%`，Top-3 `99.89%`，Macro-F1 `86.90%`，Malignant recall `100.00%`。
- 最强类别：COMMON_ACNE 162/162 (100.00%)；PSORIASIS 162/162 (100.00%)；VITILIGO 162/162 (100.00%)。
- 最弱类别：ATOPIC_DERMATITIS 4/6 (66.67%)；ECZEMA_DERMATITIS 131/162 (80.86%)；CONDYLOMA_ACUMINATUM 86/86 (100.00%)。
- 预测分布：`{"ATOPIC_DERMATITIS": 35, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "ECZEMA_DERMATITIS": 133, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`。
- 解读：full agent 的优势不是更激进地报恶性，而是把 `ECZEMA_DERMATITIS` 从 `ATOPIC_DERMATITIS` 吸附中系统性救回，同时保住其余 5 个大类的稳定满分。

### Hulu-Med no-memory agent

- 总体指标：Top-1 `86.47%`，Top-3 `100.00%`，Macro-F1 `78.25%`，Malignant recall `100.00%`。
- 最强类别：COMMON_ACNE 162/162 (100.00%)；PSORIASIS 162/162 (100.00%)；VITILIGO 162/162 (100.00%)。
- 最弱类别：ECZEMA_DERMATITIS 41/162 (25.31%)；ATOPIC_DERMATITIS 5/6 (83.33%)；CONDYLOMA_ACUMINATUM 86/86 (100.00%)。
- 预测分布：`{"ATOPIC_DERMATITIS": 126, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "ECZEMA_DERMATITIS": 42, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`。
- 解读：no-memory agent 说明仅靠 specialist skill 就能显著优于 direct / MedAgent / no-skill，但没有 memory 后，AD / eczema 边界仍有大规模残余偏差。

### MedAgent-Pro + Hulu-Med

- 总体指标：Top-1 `82.04%`，Top-3 `100.00%`，Macro-F1 `72.41%`，Malignant recall `100.00%`。
- 最强类别：COMMON_ACNE 162/162 (100.00%)；PSORIASIS 162/162 (100.00%)；VITILIGO 162/162 (100.00%)。
- 最弱类别：ECZEMA_DERMATITIS 0/162 (0.00%)；ATOPIC_DERMATITIS 6/6 (100.00%)；CONDYLOMA_ACUMINATUM 86/86 (100.00%)。
- 预测分布：`{"ATOPIC_DERMATITIS": 168, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`。
- 解读：MedAgent-Pro + Hulu-Med 的结果并不差，但其主要错误全部塌缩在 AD / eczema 这一对边界上，因此总体上只能达到 no-skill agent 水平。

### Hulu-Med no-skill agent

- 总体指标：Top-1 `82.04%`，Top-3 `100.00%`，Macro-F1 `72.41%`，Malignant recall `100.00%`。
- 最强类别：COMMON_ACNE 162/162 (100.00%)；PSORIASIS 162/162 (100.00%)；VITILIGO 162/162 (100.00%)。
- 最弱类别：ECZEMA_DERMATITIS 0/162 (0.00%)；ATOPIC_DERMATITIS 6/6 (100.00%)；CONDYLOMA_ACUMINATUM 86/86 (100.00%)。
- 预测分布：`{"ATOPIC_DERMATITIS": 168, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`。
- 解读：no-skill agent 的 prediction counts 与 MedAgent-Pro 完全一致，说明没有 specialist disambiguation 时，系统会自然退化到 AD 吸附型行为模式。

### Qwen direct

- 总体指标：Top-1 `79.27%`，Top-3 `81.71%`，Macro-F1 `81.25%`，Malignant recall `98.77%`。
- 最强类别：VITILIGO 162/162 (100.00%)；CONDYLOMA_ACUMINATUM 86/86 (100.00%)；PSORIASIS 161/162 (99.38%)。
- 最弱类别：COMMON_ACNE 0/162 (0.00%)；ATOPIC_DERMATITIS 5/6 (83.33%)；ECZEMA_DERMATITIS 141/162 (87.04%)。
- 预测分布：`{"ATOPIC_DERMATITIS": 7, "CONDYLOMA_ACUMINATUM": 86, "ECZEMA_DERMATITIS": 141, "PSORIASIS": 161, "SKIN_TUMOR": 161, "VITILIGO": 162}`。
- 解读：Qwen direct 是 direct 里最强的一条线，尤其在 `ECZEMA_DERMATITIS`、`PSORIASIS`、`VITILIGO`、`SKIN_TUMOR` 上很强；但它把整类 `COMMON_ACNE` 留在 open label `Acne`，导致 strict canonical 口径下 Top-1 明显吃亏。

### Hulu-Med direct

- 总体指标：Top-1 `64.08%`，Top-3 `82.04%`，Macro-F1 `58.13%`，Malignant recall `100.00%`。
- 最强类别：PSORIASIS 162/162 (100.00%)；VITILIGO 162/162 (100.00%)；SKIN_TUMOR 162/162 (100.00%)。
- 最弱类别：COMMON_ACNE 0/162 (0.00%)；ECZEMA_DERMATITIS 0/162 (0.00%)；ATOPIC_DERMATITIS 6/6 (100.00%)。
- 预测分布：`{"ATOPIC_DERMATITIS": 168, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`。
- 解读：Hulu-Med direct 的主要问题不是候选覆盖不足，而是 final diagnosis 过度吸向 `ATOPIC_DERMATITIS`，从而把 `COMMON_ACNE` 与 `ECZEMA_DERMATITIS` 一起吞掉。

### MedGemma direct

- 总体指标：Top-1 `63.86%`，Top-3 `81.71%`，Macro-F1 `57.65%`，Malignant recall `99.38%`。
- 最强类别：VITILIGO 162/162 (100.00%)；PSORIASIS 162/162 (100.00%)；ATOPIC_DERMATITIS 6/6 (100.00%)。
- 最弱类别：COMMON_ACNE 0/162 (0.00%)；ECZEMA_DERMATITIS 0/162 (0.00%)；CONDYLOMA_ACUMINATUM 85/86 (98.84%)。
- 预测分布：`{"ATOPIC_DERMATITIS": 149, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 167, "SKIN_TUMOR": 165, "VITILIGO": 162}`。
- 解读：MedGemma direct 在 psoriasis、vitiligo、tumor 等大类上接近完美，但对 `COMMON_ACNE` 与 `ECZEMA_DERMATITIS` 没有形成可用的 final landing。

### DermaToLLaMA direct

- 总体指标：Top-1 `56.98%`，Top-3 `58.20%`，Macro-F1 `56.20%`，Malignant recall `80.86%`。
- 最强类别：CONDYLOMA_ACUMINATUM 80/86 (93.02%)；SKIN_TUMOR 131/162 (80.86%)；ECZEMA_DERMATITIS 111/162 (68.52%)。
- 最弱类别：COMMON_ACNE 0/162 (0.00%)；ATOPIC_DERMATITIS 0/6 (0.00%)；PSORIASIS 86/162 (53.09%)。
- 预测分布：`{"ECZEMA_DERMATITIS": 174, "SKIN_TUMOR": 146, "PSORIASIS": 86, "VITILIGO": 107, "CONDYLOMA_ACUMINATUM": 84, "ATOPIC_DERMATITIS": 7}`。
- 解读：DermaToLLaMA direct 能识别一部分 `ECZEMA_DERMATITIS`、`PSORIASIS`、`VITILIGO`、`SKIN_TUMOR`，但仍然缺失 `COMMON_ACNE`，整体稳定性明显不如 best direct。

### LLaMA direct

- 总体指标：Top-1 `10.20%`，Top-3 `11.75%`，Macro-F1 `11.50%`，Malignant recall `0.62%`。
- 最强类别：VITILIGO 49/162 (30.25%)；PSORIASIS 30/162 (18.52%)；ATOPIC_DERMATITIS 1/6 (16.67%)。
- 最弱类别：COMMON_ACNE 0/162 (0.00%)；SKIN_TUMOR 1/162 (0.62%)；CONDYLOMA_ACUMINATUM 1/86 (1.16%)。
- 预测分布：`{"PSORIASIS": 158, "ATOPIC_DERMATITIS": 473, "VITILIGO": 49, "ECZEMA_DERMATITIS": 14, "CONDYLOMA_ACUMINATUM": 1, "SKIN_TUMOR": 1}`。
- 解读：LLaMA direct 的问题是全局性失衡：大量样本被吸到 `ATOPIC_DERMATITIS`，连 `SKIN_TUMOR` 也几乎完全失守。

### SkinVL direct

- 总体指标：Top-1 `4.99%`，Top-3 `4.99%`，Macro-F1 `8.11%`，Malignant recall `26.54%`。
- 最强类别：SKIN_TUMOR 43/162 (26.54%)；ATOPIC_DERMATITIS 1/6 (16.67%)；CONDYLOMA_ACUMINATUM 1/86 (1.16%)。
- 最弱类别：COMMON_ACNE 0/162 (0.00%)；ECZEMA_DERMATITIS 0/162 (0.00%)；PSORIASIS 0/162 (0.00%)。
- 预测分布：`{"ECZEMA_DERMATITIS": 121, "PSORIASIS": 85, "SKIN_TUMOR": 43, "ATOPIC_DERMATITIS": 10, "CONDYLOMA_ACUMINATUM": 1}`。
- 解读：SkinVL direct 的行为更像局部 pattern guessing，只在 `SKIN_TUMOR` 上保留少量召回，其余大类几乎整体崩解。

## 各疾病类型性能

说明：单病种 `Top-1/Recall` 与 `Recall` 在单标签最终诊断下数值相同；单病种 `Macro-F1` 为该病种 one-vs-rest F1。

### COMMON_ACNE

> 中文说明：寻常痤疮；Support = `162`

| 系统 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med full agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-memory agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| MedAgent-Pro + Hulu-Med | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-skill agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Qwen direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |
| Hulu-Med direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |
| MedGemma direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |
| DermaToLLaMA direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |
| LLaMA direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |
| SkinVL direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |

**备注**：这是十条线里最能揭示 strict canonical ID 价值的类别。full、no-memory、MedAgent、no-skill 都能做到 `162/162`；6 个 direct 则全部是 `0/162`，差别不在视觉理解，而在 final canonical 收敛。

### ATOPIC_DERMATITIS

> 中文说明：特应性皮炎；Support = `6`

| 系统 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| MedAgent-Pro + Hulu-Med | 6 | 6/6 (100.00%) | 6.90% | 6/6 (100.00%) | 100.00% |
| Hulu-Med no-skill agent | 6 | 6/6 (100.00%) | 6.90% | 6/6 (100.00%) | 100.00% |
| Hulu-Med direct | 6 | 6/6 (100.00%) | 6.90% | 6/6 (100.00%) | 100.00% |
| MedGemma direct | 6 | 6/6 (100.00%) | 7.74% | 6/6 (100.00%) | 100.00% |
| Hulu-Med no-memory agent | 6 | 5/6 (83.33%) | 7.58% | 6/6 (100.00%) | 83.33% |
| Qwen direct | 6 | 5/6 (83.33%) | 76.92% | 5/6 (83.33%) | 83.33% |
| Hulu-Med full agent | 6 | 4/6 (66.67%) | 19.51% | 5/6 (83.33%) | 66.67% |
| LLaMA direct | 6 | 1/6 (16.67%) | 0.42% | 1/6 (16.67%) | 16.67% |
| SkinVL direct | 6 | 1/6 (16.67%) | 12.50% | 1/6 (16.67%) | 16.67% |
| DermaToLLaMA direct | 6 | 0/6 (0.00%) | 0.00% | 1/6 (16.67%) | 0.00% |

**备注**：该类 support 只有 `6`，不能只看 recall。MedAgent / no-skill / Hulu-Med direct 虽然都是 `6/6`，但 precision 只有 `3.57%` 左右，本质上是“把湿疹样病例都喊成 AD”换来的。

### ECZEMA_DERMATITIS

> 中文说明：湿疹；Support = `162`

| 系统 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| Qwen direct | 162 | 141/162 (87.04%) | 93.07% | 162/162 (100.00%) | 87.04% |
| Hulu-Med full agent | 162 | 131/162 (80.86%) | 88.81% | 162/162 (100.00%) | 80.86% |
| DermaToLLaMA direct | 162 | 111/162 (68.52%) | 66.07% | 112/162 (69.14%) | 68.52% |
| Hulu-Med no-memory agent | 162 | 41/162 (25.31%) | 40.20% | 162/162 (100.00%) | 25.31% |
| LLaMA direct | 162 | 10/162 (6.17%) | 11.36% | 19/162 (11.73%) | 6.17% |
| MedAgent-Pro + Hulu-Med | 162 | 0/162 (0.00%) | 0.00% | 162/162 (100.00%) | 0.00% |
| Hulu-Med no-skill agent | 162 | 0/162 (0.00%) | 0.00% | 162/162 (100.00%) | 0.00% |
| Hulu-Med direct | 162 | 0/162 (0.00%) | 0.00% | 162/162 (100.00%) | 0.00% |
| MedGemma direct | 162 | 0/162 (0.00%) | 0.00% | 160/162 (98.77%) | 0.00% |
| SkinVL direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |

**备注**：这是统一大报告里最关键的一类。Qwen direct 为 `141/162`，full agent 为 `131/162`，no-memory 为 `41/162`，MedAgent / no-skill / Hulu-Med direct 则都是 `0/162`。整个系统谱系几乎都在这里分层。

### PSORIASIS

> 中文说明：银屑病；Support = `162`

| 系统 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med full agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-memory agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| MedAgent-Pro + Hulu-Med | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-skill agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med direct | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| MedGemma direct | 162 | 162/162 (100.00%) | 98.48% | 162/162 (100.00%) | 100.00% |
| Qwen direct | 162 | 161/162 (99.38%) | 99.69% | 162/162 (100.00%) | 99.38% |
| DermaToLLaMA direct | 162 | 86/162 (53.09%) | 69.35% | 94/162 (58.02%) | 53.09% |
| LLaMA direct | 162 | 30/162 (18.52%) | 18.75% | 35/162 (21.60%) | 18.52% |
| SkinVL direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |

### VITILIGO

> 中文说明：白癜风；Support = `162`

| 系统 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med full agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-memory agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| MedAgent-Pro + Hulu-Med | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-skill agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Qwen direct | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med direct | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| MedGemma direct | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| DermaToLLaMA direct | 162 | 106/162 (65.43%) | 78.81% | 106/162 (65.43%) | 65.43% |
| LLaMA direct | 162 | 49/162 (30.25%) | 46.45% | 49/162 (30.25%) | 30.25% |
| SkinVL direct | 162 | 0/162 (0.00%) | 0.00% | 0/162 (0.00%) | 0.00% |

### CONDYLOMA_ACUMINATUM

> 中文说明：尖锐湿疣；Support = `86`

| 系统 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med full agent | 86 | 86/86 (100.00%) | 100.00% | 86/86 (100.00%) | 100.00% |
| Hulu-Med no-memory agent | 86 | 86/86 (100.00%) | 100.00% | 86/86 (100.00%) | 100.00% |
| MedAgent-Pro + Hulu-Med | 86 | 86/86 (100.00%) | 100.00% | 86/86 (100.00%) | 100.00% |
| Hulu-Med no-skill agent | 86 | 86/86 (100.00%) | 100.00% | 86/86 (100.00%) | 100.00% |
| Qwen direct | 86 | 86/86 (100.00%) | 100.00% | 86/86 (100.00%) | 100.00% |
| Hulu-Med direct | 86 | 86/86 (100.00%) | 100.00% | 86/86 (100.00%) | 100.00% |
| MedGemma direct | 86 | 85/86 (98.84%) | 98.84% | 85/86 (98.84%) | 98.84% |
| DermaToLLaMA direct | 86 | 80/86 (93.02%) | 94.12% | 81/86 (94.19%) | 93.02% |
| LLaMA direct | 86 | 1/86 (1.16%) | 2.30% | 1/86 (1.16%) | 1.16% |
| SkinVL direct | 86 | 1/86 (1.16%) | 2.30% | 1/86 (1.16%) | 1.16% |

### SKIN_TUMOR

> 中文说明：皮肤肿瘤；Support = `162`

| 系统 | Support | Top-1/Recall | Macro-F1 | Top-3 hit rate | Recall |
| --- | ---: | --- | --- | --- | --- |
| Hulu-Med full agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-memory agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| MedAgent-Pro + Hulu-Med | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med no-skill agent | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| Hulu-Med direct | 162 | 162/162 (100.00%) | 100.00% | 162/162 (100.00%) | 100.00% |
| MedGemma direct | 162 | 161/162 (99.38%) | 98.47% | 162/162 (100.00%) | 99.38% |
| Qwen direct | 162 | 160/162 (98.77%) | 99.07% | 160/162 (98.77%) | 98.77% |
| DermaToLLaMA direct | 162 | 131/162 (80.86%) | 85.06% | 131/162 (80.86%) | 80.86% |
| SkinVL direct | 162 | 43/162 (26.54%) | 41.95% | 43/162 (26.54%) | 26.54% |
| LLaMA direct | 162 | 1/162 (0.62%) | 1.23% | 1/162 (0.62%) | 0.62% |

**备注**：除了 LLaMA、SkinVL、DermaToLLaMA 之外，其余主要系统都接近或达到 100% malignant recall，因此 Xiangya7 的主要研究价值并不在恶性召回，而在 benign 边界类。

## 关键错误结构对照

### 1. direct 系统：open label 与 family-level label 的损失

- `Qwen direct` 和 `Hulu-Med direct` 在 raw final 中大量输出 `Acne`、`Psoriasis` 这类 open label。
- 在宽松口径下，这类输出很容易被解释成“基本对了”；但在 strict exact canonical ID 任务里，它们必须显式收敛到 `COMMON_ACNE` / `PSORIASIS`，否则不能算 Top-1 正确。
- 因此 Xiangya7 对 direct 系统的考验，不只是看懂病灶，而是能否完成最终 canonical landing。

### 2. MedAgent-Pro / no-skill / Hulu-Med direct：AD 吸附型错误

- `MedAgent-Pro + Hulu-Med` 的混淆矩阵里，`ECZEMA_DERMATITIS -> ATOPIC_DERMATITIS` 为 `162` 例。
- `Hulu-Med no-skill agent` 与它 902/902 case-level Top-1 完全一致。
- `Hulu-Med direct` 也表现出同方向偏差，只是因为 `COMMON_ACNE` 没有被 canonical 化，所以外观上略有不同。
- 这三条线共同说明：没有 specialist disambiguation 时，系统会自然退化到“泛湿疹样病例默认收进 AD”的模式。

### 3. no-memory vs full：memory 的真实收益

- no-memory 的主要错误是 `ECZEMA_DERMATITIS -> ATOPIC_DERMATITIS` 121 例；full 降到 31 例。
- 这说明 skill 是 first-order control，memory 是 second-order refinement：前者负责打破 AD 吸附，后者负责进一步把边界拉稳。
- 因此 Xiangya7 上最有解释力的 ablation 不是 full vs direct，而是 full vs no-memory 与 MedAgent/no-skill 的两层断崖。

## 统一混淆矩阵解读

### Full agent

| Truth \\ Pred | COMMON_ACNE | ATOPIC_DERMATITIS | ECZEMA_DERMATITIS | PSORIASIS | VITILIGO | CONDYLOMA_ACUMINATUM | SKIN_TUMOR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| COMMON_ACNE | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| ATOPIC_DERMATITIS | 0 | 4 | 2 | 0 | 0 | 0 | 0 |
| ECZEMA_DERMATITIS | 0 | 31 | 131 | 0 | 0 | 0 | 0 |
| PSORIASIS | 0 | 0 | 0 | 162 | 0 | 0 | 0 |
| VITILIGO | 0 | 0 | 0 | 0 | 162 | 0 | 0 |
| CONDYLOMA_ACUMINATUM | 0 | 0 | 0 | 0 | 0 | 86 | 0 |
| SKIN_TUMOR | 0 | 0 | 0 | 0 | 0 | 0 | 162 |

主要误差几乎只剩 `ECZEMA_DERMATITIS -> ATOPIC_DERMATITIS` 31 例。

### MedAgent-Pro + Hulu-Med

| Truth \\ Pred | COMMON_ACNE | ATOPIC_DERMATITIS | ECZEMA_DERMATITIS | PSORIASIS | VITILIGO | CONDYLOMA_ACUMINATUM | SKIN_TUMOR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| COMMON_ACNE | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| ATOPIC_DERMATITIS | 0 | 6 | 0 | 0 | 0 | 0 | 0 |
| ECZEMA_DERMATITIS | 0 | 162 | 0 | 0 | 0 | 0 | 0 |
| PSORIASIS | 0 | 0 | 0 | 162 | 0 | 0 | 0 |
| VITILIGO | 0 | 0 | 0 | 0 | 162 | 0 | 0 |
| CONDYLOMA_ACUMINATUM | 0 | 0 | 0 | 0 | 0 | 86 | 0 |
| SKIN_TUMOR | 0 | 0 | 0 | 0 | 0 | 0 | 162 |

主要误差是 `ECZEMA_DERMATITIS -> ATOPIC_DERMATITIS` 162 例，整类全吸附。

### Hulu-Med no-memory agent

| Truth \\ Pred | COMMON_ACNE | ATOPIC_DERMATITIS | ECZEMA_DERMATITIS | PSORIASIS | VITILIGO | CONDYLOMA_ACUMINATUM | SKIN_TUMOR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| COMMON_ACNE | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| ATOPIC_DERMATITIS | 0 | 5 | 1 | 0 | 0 | 0 | 0 |
| ECZEMA_DERMATITIS | 0 | 121 | 41 | 0 | 0 | 0 | 0 |
| PSORIASIS | 0 | 0 | 0 | 162 | 0 | 0 | 0 |
| VITILIGO | 0 | 0 | 0 | 0 | 162 | 0 | 0 |
| CONDYLOMA_ACUMINATUM | 0 | 0 | 0 | 0 | 0 | 86 | 0 |
| SKIN_TUMOR | 0 | 0 | 0 | 0 | 0 | 0 | 162 |

主要误差是 `ECZEMA_DERMATITIS -> ATOPIC_DERMATITIS` 121 例，比 MedAgent/no-skill 缓和，但仍明显重于 full。

## 预测分布分析

- `Hulu-Med full agent` prediction_counts：`{"ATOPIC_DERMATITIS": 35, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "ECZEMA_DERMATITIS": 133, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`
- `Hulu-Med no-memory agent` prediction_counts：`{"ATOPIC_DERMATITIS": 126, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "ECZEMA_DERMATITIS": 42, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`
- `MedAgent-Pro + Hulu-Med` prediction_counts：`{"ATOPIC_DERMATITIS": 168, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`
- `Hulu-Med no-skill agent` prediction_counts：`{"ATOPIC_DERMATITIS": 168, "COMMON_ACNE": 162, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`
- `Qwen direct` prediction_counts：`{"ATOPIC_DERMATITIS": 7, "CONDYLOMA_ACUMINATUM": 86, "ECZEMA_DERMATITIS": 141, "PSORIASIS": 161, "SKIN_TUMOR": 161, "VITILIGO": 162}`
- `Hulu-Med direct` prediction_counts：`{"ATOPIC_DERMATITIS": 168, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 162, "SKIN_TUMOR": 162, "VITILIGO": 162}`
- `MedGemma direct` prediction_counts：`{"ATOPIC_DERMATITIS": 149, "CONDYLOMA_ACUMINATUM": 86, "PSORIASIS": 167, "SKIN_TUMOR": 165, "VITILIGO": 162}`
- `DermaToLLaMA direct` prediction_counts：`{"ECZEMA_DERMATITIS": 174, "SKIN_TUMOR": 146, "PSORIASIS": 86, "VITILIGO": 107, "CONDYLOMA_ACUMINATUM": 84, "ATOPIC_DERMATITIS": 7}`
- `LLaMA direct` prediction_counts：`{"PSORIASIS": 158, "ATOPIC_DERMATITIS": 473, "VITILIGO": 49, "ECZEMA_DERMATITIS": 14, "CONDYLOMA_ACUMINATUM": 1, "SKIN_TUMOR": 1}`
- `SkinVL direct` prediction_counts：`{"ECZEMA_DERMATITIS": 121, "PSORIASIS": 85, "SKIN_TUMOR": 43, "ATOPIC_DERMATITIS": 10, "CONDYLOMA_ACUMINATUM": 1}`

这些分布共同构成 Xiangya7 的三层图景：

1. `COMMON_ACNE` 是否能被显式收敛为 canonical，是 direct 与 agent 的第一条分界；
2. `ECZEMA_DERMATITIS` 是否会被整体吸入 `ATOPIC_DERMATITIS`，是 MedAgent/no-skill/no-memory/full 的第二条分界；
3. 其余 5 个高频类大多已接近上限，不再是决定总分的主要矛盾。

## 模型家族级分析

### 1. direct 家族：看得见候选，但不一定能落到严格 canonical 终点

`Qwen direct`、`Hulu-Med direct`、`MedGemma direct` 这三条线有一个共同特点：它们在 `PSORIASIS`、`VITILIGO`、`CONDYLOMA_ACUMINATUM`、`SKIN_TUMOR` 这些相对原型清晰的类别上已经很强，但一旦任务要求“最终标签必须落到严格 canonical ID”，就会在 `COMMON_ACNE` 与 `ECZEMA_DERMATITIS` 这两个类别上暴露明显缺口。

- `Qwen direct` 的整体 direct 排名最高，不是因为它对所有类别都更平衡，而是因为它对 `ECZEMA_DERMATITIS`、`PSORIASIS`、`VITILIGO`、`SKIN_TUMOR` 的 final landing 已经相当稳定。
- 但它把 `COMMON_ACNE` 大量留在 open label `Acne`，导致 strict 口径下整类 Top-1 归零。这种错误在“宽松临床描述”里可能被看成基本正确，在“正式 canonical 评测”里却是硬伤。
- `Hulu-Med direct` 与 `MedGemma direct` 则走向另一种失败模式：它们几乎完全不输出 `ECZEMA_DERMATITIS`，而把湿疹样病例吸入 `ATOPIC_DERMATITIS`。这意味着它们的问题不是不会识别炎症类皮损，而是不能完成 family 内部的细粒度终判。

换句话说，direct 家族在 Xiangya7 上最大的限制不是“视觉能力不足”，而是“最终诊断层缺少足够强的 label-space discipline”。

### 2. MedAgent-Pro / no-skill 家族：agentic 外观下的同一套边界失败模式

`MedAgent-Pro + Hulu-Med` 和 `Hulu-Med no-skill agent` 在这次正式实验里最重要的事实，不是它们总体分数接近，而是：

- Top-1 逐 case 预测 `902/902` 完全一致
- prediction counts 完全一致
- 最关键的病种级错误结构完全一致

这意味着在 Xiangya7 上，`MedAgent-Pro + Hulu-Med` 虽然表面上是一套独立的 agentic reasoning 系统，但在最终输出行为上，它并没有表现出超越 `no-skill agent` 的额外临床边界控制能力。

两条线都表现为：

- `COMMON_ACNE` 可以稳定 canonicalize 到 `COMMON_ACNE`
- `PSORIASIS`、`VITILIGO`、`CONDYLOMA_ACUMINATUM`、`SKIN_TUMOR` 都几乎满分
- 但 `ECZEMA_DERMATITIS` 被 `100%` 吸到 `ATOPIC_DERMATITIS`

这类结构性偏差说明：在 Xiangya7 上，单靠“agentic prompting”或“多步 reasoning 外观”并不足以解决最难的临床边界；真正决定结果的是是否存在显式 specialist disambiguation 机制。

### 3. no-memory 与 full：memory 的价值不是制造候选，而是压低残余边界误差

`Hulu-Med no-memory agent` 已经能达到：

- Top-1 `86.47%`
- Top-3 `100.00%`
- Macro-F1 `78.25%`

这说明仅保留 specialist skill，就足以把系统从 `MedAgent-Pro/no-skill` 这一层明显抬上去。

但 no-memory 仍然无法逼近 full，因为：

- `ECZEMA_DERMATITIS` 只有 `41/162`
- `ATOPIC_DERMATITIS` prediction count 仍高达 `126`

而 full 把这两点进一步压到了：

- `ECZEMA_DERMATITIS` `131/162`
- `ATOPIC_DERMATITIS` prediction count `35`

这说明 memory 在 Xiangya7 上的主要作用，不是简单“把正确类放进 Top-3”，因为 no-memory 已经做到了 `Top-3 = 100%`；memory 的真实价值是通过经验性纠偏，把 family 内部最顽固的残余错误从 final diagnosis 里清掉。

## 各疾病类型详细解读

### 1. COMMON_ACNE：strict canonical 口径下最能区分系统设计的一类

`COMMON_ACNE` 是 Xiangya7 里最值得单独讨论的类别，因为它几乎把整个系统族谱切成了两半：

- `full`、`no-memory`、`MedAgent-Pro`、`no-skill` 全部 `162/162`
- 6 个 direct 全部 `0/162`

这不是视觉上“有没有看到痤疮样病变”的差异，而是最终诊断有没有被强制收敛到 `COMMON_ACNE` 这个 canonical label 的差异。尤其 `Qwen direct` 和 `Hulu-Med direct` 经常给出 `Acne` 作为 raw final，这在宽松文本判读里可能会被当成基本正确，但在正式 strict 评估里必须视为失败。

所以从论文叙事角度看，`COMMON_ACNE` 不是一个“简单类别”，而是一个揭示 label normalization 与 final canonical landing 能力的标志类。

### 2. ATOPIC_DERMATITIS：不能只看 recall，必须结合 precision 和 F1

表面上看，`MedAgent-Pro`、`no-skill`、`Hulu-Med direct`、`MedGemma direct` 在 `ATOPIC_DERMATITIS` 上都达到 `100% recall`，似乎优于 full。

但这是一个典型的假象。

因为 `ATOPIC_DERMATITIS` 的 support 只有 `6`，而这些系统的 prediction count 却高到 `149-168`。这意味着它们并不是“准确识别了 6 个 AD”，而是“把大量本不该是 AD 的病例一起吞进去，碰巧覆盖了全部 6 个 AD”。

因此：

- `Qwen direct` 虽然 recall 只有 `83.33%`，但 F1 却高达 `76.92%`，说明它的 AD 输出是相对克制且校准过的。
- `full agent` recall 只有 `66.67%`，但 F1 `19.51%`，已经明显高于 `MedAgent-Pro/no-skill/direct_hulumed` 的 `6%-8%` 区间，说明它至少在努力控制 AD 过度预测。

所以 `ATOPIC_DERMATITIS` 这类超小样本类，绝不能只看 Recall；真正体现系统是否“像医疗系统而不是标签吸附器”的，是 precision 与 F1。

### 3. ECZEMA_DERMATITIS：十条线真正拉开层级的主战场

`ECZEMA_DERMATITIS` 是这份报告最重要的病种。

在这一个类别上，十条线几乎形成了清晰的层级：

- `Qwen direct`: `141/162`
- `full agent`: `131/162`
- `DermaToLLaMA direct`: `111/162`
- `no-memory agent`: `41/162`
- `LLaMA direct`: `10/162`
- `MedAgent-Pro / no-skill / Hulu-Med direct / MedGemma direct / SkinVL direct`: `0/162`

更重要的是，很多系统在 `Top-3` 上并不差，甚至是 `162/162`，说明它们不是完全没把正确答案考虑进去，而是在 final decision 阶段始终把湿疹落成了 `ATOPIC_DERMATITIS`。

因此 `ECZEMA_DERMATITIS` 不是一个普通“难类”，而是 Xiangya7 对临床边界推理能力最敏感的试金石。

### 4. PSORIASIS：多数系统都能稳定识别，但 strict rescue 仍有价值

`PSORIASIS` 对大多数系统都不算困难：

- `full / no-memory / MedAgent-Pro / no-skill / Hulu-Med direct` 全部 `162/162`
- `Qwen direct` 也只差 `1` 个 case

这说明银屑病在 Xiangya7 中的视觉原型较为稳定，而且 canonical label 本身也不容易发生开放词汇漂移。

但它仍然有一个重要方法学意义：你当前系统允许的 safe canonical rescue 中，`Psoriasis -> PSORIASIS` 是一条明确保留的规则。这使得像 agent 家族这类系统，在正式 strict 口径下可以稳定把 open label 收敛成 canonical，而不会丢失本来就看对的病例。

### 5. VITILIGO：强原型类，主要用于区分弱 direct 模型

`VITILIGO` 是另一个“强原型类”：

- full / no-memory / MedAgent-Pro / no-skill / Qwen / Hulu-Med / MedGemma 都是 `162/162`
- 真正掉队的是 `DermaToLLaMA`、`LLaMA`、`SkinVL`

因此它对高性能系统之间的排序作用不大，但它能很好地区分“系统已经进入可用区间”还是“系统仍处于弱基线区间”。

### 6. CONDYLOMA_ACUMINATUM：几乎所有可用系统都已接近上限

`CONDYLOMA_ACUMINATUM` 的格局和 `VITILIGO` 类似：

- 高性能系统几乎都达到满分
- 差异主要出现在极弱 direct 模型上

这说明在 Xiangya7 中，尖锐湿疣的视觉模式和标签边界相对稳定，不是当前系统迭代的主要瓶颈。

### 7. SKIN_TUMOR：安全底线已经普遍不错，真正区分度不在这里

`SKIN_TUMOR` 是恶性/高风险唯一一类，所以它决定了 malignant recall。

当前格局是：

- `full / no-memory / MedAgent-Pro / no-skill / Hulu-Med direct` 都是 `162/162`
- `MedGemma`、`Qwen` 接近满分
- 真正明显差的是 `DermaToLLaMA`、`SkinVL`、`LLaMA`

因此 Xiangya7 的主要研究贡献并不在“终于把恶性识别做到了从 0 到 1”，而在“在保持恶性不掉的同时，把 benign family 内部的 final canonical landing 做正确”。

## 是否“最好最厉害”

- **如果主指标是 Top-1、Macro-F1、Top-3 的综合诊断能力**：`Hulu-Med full agent` 是最强系统，没有争议。
- **如果主指标是“比 best direct 更强”**：只有 `full agent` 和 `no-memory agent` 明确成立；`MedAgent-Pro + Hulu-Med` 不成立，因为它的 Macro-F1 仍低于 `Qwen direct`。
- **如果主指标是“强于 Hulu-Med direct”**：`MedAgent-Pro + Hulu-Med`、`no-skill agent`、`no-memory agent`、`full agent` 都成立。
- **最合理的论文表述**：Xiángya7 是一个强调 final canonical control 的临床视觉任务。MedAgent-Pro + Hulu-Med 能把 base Hulu-Med 拉升到 no-skill 水平，但真正把 AD / eczema 边界修好的，仍然是当前 full agent。

## 输出文件与目录

- 主报告：`/data/gh/最终数据包/final-data/xiangya/xiangya.md`
- Xiangya 原始 direct / agent 结果：`/data/gh/最终数据包/final-data/xiangya/`
- MedAgent-Pro Xiangya 结果：`/data/gh/最终数据包/final-data/MedAgent-pro/xiangya/`
- MedAgent-Pro Xiangya 8-way shard：`/data/gh/最终数据包/final-data/MedAgent-pro/_shards/xiangya/`
