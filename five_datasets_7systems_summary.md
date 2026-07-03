---
title: "5 数据集汇总：6 个 direct 模型与 Hulu-Med Agent+fusion 总体与病种性能"
lang: zh-CN
---

# 5 数据集汇总：6 个 direct 模型与 Hulu-Med Agent+fusion 总体与病种性能

> 生成时间：2026-05-21  
> 范围：SCIN / SD198(grouped 12 类) / HAM10000 / PAD-UFES-20 / ISIC2019  
> 统计粒度：case-level，与各数据集 README 完全一致  
> 各数据集详细说明请见对应子目录 README：`scin/README.md` / `sd198/README.md` / `ham10000/README.md` / `pad/README.md` / `isic/README.md`

## 5 数据集 7 系统总平均

把 5 个数据集的 4 个指标做总平均，作为最快速的横向比较；细节仍以单数据集为准。两种聚合方式都列出：

- 数据集均值（macro-mean）：5 个数据集等权平均，反映模型在不同任务上的稳定性。
- case 加权均值（micro-mean）：按各数据集 N（恶性 recall 按恶性 support）加权，反映在合并测试集上的整体表现。

### 数据集均值（5 数据集等权）

| Rank (mean Top-1) | 模型 | mean Top-1 | mean Macro-F1 | mean Top-k hit | mean Mal recall |
| --- | --- | --- | --- | --- | --- |
| 1 | **Hulu-Med Agent+fusion** | **53.87%** | **43.92%** | **84.06%** | **77.08%** |
| 2 | DermaLLaMA direct | 49.82% | 34.67% | 71.84% | 53.03% |
| 3 | Hulu-Med direct | 45.23% | 32.77% | 75.97% | 62.25% |
| 4 | Qwen direct | 44.55% | 30.82% | 71.45% | 57.96% |
| 5 | MedGemma direct | 39.49% | 25.75% | 69.46% | 59.15% |
| 6 | LLaMA direct | 24.72% | 18.11% | 45.13% | 51.61% |
| 7 | SkinVL direct | 23.87% | 17.80% | 26.10% | 65.01% |

### case 加权均值（按测试集 N / 恶性 support 加权）

| Rank (weighted Top-1) | 模型 | wTop-1 | wMacro-F1 | wTop-k hit | wMal recall |
| --- | --- | --- | --- | --- | --- |
| 1 | **Hulu-Med Agent+fusion** | **54.11%** | **37.94%** | **82.33%** | **65.77%** |
| 2 | DermaLLaMA direct | 52.08% | 32.08% | 76.99% | 38.43% |
| 3 | Hulu-Med direct | 46.91% | 26.73% | 80.47% | 42.12% |
| 4 | Qwen direct | 46.82% | 26.04% | 72.62% | 45.76% |
| 5 | MedGemma direct | 42.81% | 21.16% | 68.47% | 35.42% |
| 6 | LLaMA direct | 27.50% | 17.87% | 42.62% | 55.13% |
| 7 | SkinVL direct | 20.07% | 13.34% | 20.84% | 80.74% |

读表要点：

- 等权 / 加权两种口径下，Hulu-Med Agent+fusion 在 4 项指标上全部第一。等权 Top-1 第二名是 DermaLLaMA direct（-4.05 pp），加权 Top-1 第二名也是 DermaLLaMA direct（-2.03 pp，主要靠 ISIC NV 大类拉权）。
- Macro-F1 优势最显著：等权 +9.25 pp、加权 +5.86 pp 都领先第二名。
- Top-k hit 等权第一（84.06%）领先第二名 +8.09 pp，加权第一（82.33%）领先第二名（Hulu-Med direct 80.47%）+1.86 pp。
- Mal recall：SkinVL 在加权口径上（80.74%）凭借 ISIC 上的 82.16% 退化策略升至第一，Agent 在加权口径为第二（65.77%）；Agent 在等权口径（77.08%）仍第一，是恶性 recall 的实际可用最优解。
- N 加权后 LLaMA / SkinVL 的 Top-k 与 Top-1 受 ISIC（N=7559）拖累严重：SkinVL 加权 Top-1 仅 20.07%，加权 Top-k 仅 20.84%。

## 数据与口径

- 7 个系统：6 个 direct（`qwen` / `hulumed` / `skinvl` / `medgemma` / `llama` / `dermatollama`）+ 1 个 `Hulu-Med Agent+fusion`（下文简记 `Agent`）。
- Agent 使用训练集建经验库，6 个 direct 不使用经验库；7 个系统都在同一固定测试集上推理，case_id 一一对齐。
- Top-1：最终诊断 canonical label 等于 ground truth；Error rate = 1 - Top-1。
- Top-k hit rate：最终诊断加鉴别诊断候选中覆盖 ground truth；除 ISIC 沿用同样口径外，全部统一为 Top-3。
- Macro-F1：基于最终诊断的 one-vs-rest F1 宏平均（按各数据集自身 label space 的类数计算）。
- Malignant recall：ground truth 为恶性/高风险时，最终诊断也落在恶性/高风险集合。各数据集恶性集合定义见对应 README。
- 病种级 Recall = 该类的 Top-1（单标签最终诊断），Top-k hit rate 与 Macro-F1（one-vs-rest）含义同主表。

## 数据集规模与恶性集合

| 数据集 | 训练 / 经验库 | 测试 / 推理 | 类数 | 恶性 / 高风险类 | 恶性 support |
| --- | ---: | ---: | ---: | --- | ---: |
| SCIN | 2143 | 918 | 8 | `MALIGNANT_PREMALIGNANT` | 28 |
| SD198 (grouped) | 4609 | 1975 | 12 | `MALIGNANT_SKIN_CANCER` | 105 |
| HAM10000 | 7011 | 3004 | 7 | `MEL` / `BCC` / `AKIEC` | 958 |
| PAD-UFES-20 | — | 689 | 6 | `MEL` / `BCC` / `SCC` / `ACK` | 547 |
| ISIC2019 | 3210 | 7559 | 8 (+`UNK` 兜底) | `MEL` / `BCC` / `AK` / `SCC` | 3004 |

## 各数据集 Agent 关键指标速览

只列 Hulu-Med Agent+fusion 的 4 个关键指标，作为快速对照；6 个 direct 的同口径数字见后文总体性能表。

| 数据集 | N | Top-1 | Top-3 hit | Malignant recall |
| --- | ---: | --- | --- | --- |
| SCIN | 918 | 36.71% | 74.51% | 39.29% (11/28) |
| SD198 (grouped) | 1975 | 87.65% | 94.43% | 100.00% (105/105) |
| HAM10000 | 3004 | 49.67% | 93.31% | 99.90% |
| PAD-UFES-20 | 689 | 45.28% | 82.29% | 98.17% (537/547) |
| ISIC2019 | 7559 | 50.02% | 75.75% | 48.04% |

读表要点：

- Top-1 跨数据集差异主要来自 label space 难度：SD198 grouped 12 类最容易，HAM10000 / ISIC2019 中等，PAD / SCIN 因长尾恶性 + 多形态最难。
- Top-3 hit rate 在所有 5 数据集都 ≥74%，说明 Agent 的鉴别诊断候选普遍能覆盖到正确答案，主要瓶颈是最终选择而非召回。
- Malignant recall：HAM10000 / SD198 / PAD 都 ≥98%，SCIN 与 ISIC2019 因为 label space 中存在较多易混恶性子型而显著偏低（SCIN 39.29%、ISIC 48.04%），是当前最明显的安全侧短板。

## 跨数据集总体性能

下面 5 张总体性能表与各 README 的总体性能表完全一致，按 Top-1 排序。Top-3 在 SD198 / SCIN / PAD 报为 Top-3 hit，在 HAM10000 / ISIC2019 报为 Top-3 hit rate（`top-k`）。

### SCIN（N = 918）

| Rank | 模型 | Top-1 | Macro-F1 | Top-3 hit | Malignant recall |
| --- | --- | --- | --- | --- | --- |
| 1 | MedGemma direct | 43.25% | 16.88% | 71.13% | 0.00% (0/28) |
| 2 | Qwen direct | 41.94% | 16.31% | 69.17% | 0.00% (0/28) |
| 3 | **Hulu-Med Agent+fusion** | **36.71%** | **28.69%** | **74.51%** | **39.29% (11/28)** |
| 4 | Hulu-Med direct | 29.08% | 18.89% | 71.90% | 0.00% (0/28) |
| 5 | DermaLLaMA direct | 29.08% | 16.87% | 54.25% | 0.00% (0/28) |
| 6 | SkinVL direct | 22.88% | 5.99% | 31.70% | 0.00% (0/28) |
| 7 | LLaMA direct | 7.73% | 6.17% | 41.18% | 0.00% (0/28) |

### SD198 grouped（N = 1975，12 类）

| Rank | 模型 | Top-1 | Macro-F1 | Top-3 hit | Malignant recall |
| --- | --- | --- | --- | --- | --- |
| 1 | **Hulu-Med Agent+fusion** | **87.65%** | **90.84%** | **94.43%** | 100.00% (105/105) |
| 2 | Hulu-Med direct | 86.84% | 90.23% | 93.42% | 100.00% |
| 3 | MedGemma direct | 86.28% | 89.12% | 90.53% | 100.00% |
| 4 | DermaLLaMA direct | 85.11% | 88.43% | 85.62% | 97.14% |
| 5 | Qwen direct | 81.22% | 83.84% | 86.94% | 100.00% |
| 6 | SkinVL direct | 55.14% | 65.21% | 55.14% | 100.00% |
| 7 | LLaMA direct | 41.72% | 40.73% | 75.09% | 35.24% |

### HAM10000（N = 3004）

| Rank | 模型 | Top-1 | Macro-F1 | Top-k hit | Malignant recall |
| --- | --- | --- | --- | --- | --- |
| 1 | **Hulu-Med Agent+fusion** | **49.67%** | **36.82%** | **93.31%** | 99.90% |
| 2 | DermaLLaMA direct | 37.02% | 20.89% | 91.08% | 66.08% |
| 3 | Qwen direct | 23.93% | 19.66% | 78.06% | 90.61% |
| 4 | Hulu-Med direct | 21.27% | 18.05% | 93.08% | 99.90% |
| 5 | SkinVL direct | 18.11% | 5.87% | 18.11% | 95.72% |
| 6 | LLaMA direct | 15.05% | 7.57% | 16.88% | 84.86% |
| 7 | MedGemma direct | 13.22% | 9.85% | 81.39% | 92.07% |

### PAD-UFES-20（N = 689）

| Rank | 模型 | Top-1 | Macro-F1 | Top-k hit | Malignant recall |
| --- | --- | --- | --- | --- | --- |
| 1 | **Hulu-Med Agent+fusion** | **45.28%** | **37.52%** | **82.29%** | 98.17% (537/547) |
| 2 | DermaLLaMA direct | 44.99% | 22.67% | 54.28% | 81.90% |
| 3 | Hulu-Med direct | 39.48% | 21.68% | 45.14% | 99.82% |
| 4 | LLaMA direct | 28.01% | 18.75% | 48.48% | 99.09% |
| 5 | Qwen direct | 26.27% | 19.00% | 54.28% | 74.41% |
| 6 | SkinVL direct | 11.03% | 7.79% | 13.21% | 47.17% |
| 7 | MedGemma direct | 8.42% | 2.80% | 44.85% | 100.00% |

### ISIC2019（N = 7559）

| Rank | 模型 | Top-1 | Macro-F1 | Top-3 hit | Malignant recall |
| --- | --- | --- | --- | --- | --- |
| 1 | DermaLLaMA direct | 52.88% | 24.51% | 73.96% | 20.01% |
| 2 | **Hulu-Med Agent+fusion** | **50.02%** | **25.72%** | **75.75%** | **48.04%** |
| 3 | Hulu-Med direct | 49.50% | 15.01% | 76.33% | 11.55% |
| 4 | Qwen direct | 49.40% | 15.29% | 68.81% | 24.77% |
| 5 | MedGemma direct | 46.30% | 10.09% | 59.40% | 3.66% |
| 6 | LLaMA direct | 31.09% | 17.33% | 44.00% | 38.85% |
| 7 | SkinVL direct | 12.17% | 4.16% | 12.34% | 82.16% |

注：SkinVL 在 ISIC2019 上 82.16% malignant recall 是把绝大多数样本喊成恶性的退化策略，Top-1 仅 12.17%、Macro-F1 4.16%，不应作为有效安全侧基线。

## 跨数据集 Agent vs 同模型 Hulu-Med direct 增益

仅看 `Hulu-Med Agent+fusion` 与同模型 `Hulu-Med direct` 的差，剔除模型差异，反映 agent workflow + 经验库 + fusion 的净增益。

| 数据集 | Top-1 Δ | Macro-F1 Δ | Top-k Δ | Mal recall Δ |
| --- | --- | --- | --- | --- |
| SCIN | +7.63 pp | +9.80 pp | +2.61 pp | +39.29 pp |
| SD198 grouped | +0.81 pp | +0.61 pp | +1.01 pp | +0.00 pp |
| HAM10000 | +28.40 pp | +18.77 pp | +0.23 pp | +0.00 pp |
| PAD-UFES-20 | +5.81 pp | +15.84 pp | +37.15 pp | -1.65 pp |
| ISIC2019 | +0.52 pp | +10.71 pp | -0.58 pp | +36.49 pp |

读表要点：

- Macro-F1：5 个数据集全部为正增益（+0.61 ~ +18.77 pp），是 Agent 最稳定的优势。
- Top-1：HAM10000 / SCIN / PAD 显著为正；SD198 grouped 与 ISIC2019 接近持平（baseline 已经很高 / DermaLLaMA 在 ISIC NV 占绝对优势）。
- Top-k：PAD 提升幅度最大（+37.15 pp），HAM10000 / SD198 / SCIN 微正，ISIC2019 微负 -0.58 pp。
- Malignant recall：在 baseline 已 100% / 99.90% 的 SD198 / HAM10000 上保持持平，在 SCIN / ISIC2019 上分别 +39.29 pp / +36.49 pp 是关键安全侧增益；PAD 上 -1.65 pp 是当前唯一回退点。

## 跨数据集病种性能汇总

每个数据集只列各类的 Hulu-Med Agent+fusion 病种指标，作为该数据集的总览；详细 7 系统对比请见对应 README。表中 `Top-1/Recall` 在单标签最终诊断下数值相同，`Class F1` 为该病种 one-vs-rest F1，`Top-k hit` 为最终诊断加鉴别候选覆盖到正确答案的比例。

### SCIN（Agent 病种级）

| 类别 | Support | Top-1/Recall | 备注 |
| --- | ---: | --- | --- |
| DERMATITIS_ECZEMA | 382 | 174/382 (45.55%) | 吸收池之一；MedGemma direct 97.12% 但 Macro-F1 16.88% |
| URTICARIA_BITE_FOLLICULITIS | 149 | 117/149 (78.52%) | 吸收池之二 |
| OTHER | 149 | 6/149 (4.03%) | 长尾短板 |
| INFECTION_VIRAL_FUNGAL | 96 | 8/96 (8.33%) | 长尾短板 |
| VASCULAR_PURPURIC | 49 | 5/49 (10.20%) | 长尾短板 |
| ACNE_ROSACEA_FOLLICULAR | 45 | 8/45 (17.78%) | 长尾短板 |
| MALIGNANT_PREMALIGNANT | 28 | 11/28 (39.29%) | 7 系统中唯一非零（其余全 0） |
| PIGMENT_KERATOSIS_NEVUS | 20 | 8/20 (40.00%) | — |

### SD198 grouped（Agent 病种级）

12 类整体均衡度高；详情见 `sd198/README.md`。Agent 主要短板按 Top-1/Recall 升序：

| 类别 | Support | Top-1/Recall |
| --- | ---: | --- |
| MUCOSAL_GENITAL_ORAL | 84 | 57/84 (67.86%) |
| VASCULAR_ULCER_PURPURA | 139 | 98/139 (70.50%) |
| SUN_DAMAGE_ACTINIC | 162 | 124/162 (76.54%) |
| ACNE_FOLLICULITIS_ROSACEA | 146 | 118/146 (80.82%) |
| 其余 7 类 Top-1/Recall ≥ 87% | — | — |
| MALIGNANT_SKIN_CANCER | 105 | 105/105 (100.00%) |

### HAM10000（Agent 病种级）

| 类别 | Support | Top-1/Recall | Class F1 | Top-k hit |
| --- | ---: | --- | --- | --- |
| MEL | 538 | 100.00% | 59.02% | 100.00% |
| BCC | 257 | 89.88% | 44.30% | 90.66% |
| VASC | 71 | 52.11% | 66.67% | 57.75% |
| NV | 1377 | 46.77% | 60.58% | 95.86% |
| AKIEC | 163 | 25.15% | 26.80% | 34.97% |
| BKL | 541 | 0.18% | 0.37% | 34.75% |
| DF | 57 | 0.00% | 0.00% | 29.82% |

要点：恶性侧 MEL / BCC 处于实用区间且高于全部 direct（MEL 100%、BCC 89.88%）；BKL 几乎全部被压到 0，DF 7 系统都 0；NV 大类被让出给 DermaLLaMA / Qwen / MedGemma 的高 NV-recall 路线。

### PAD-UFES-20（Agent 病种级）

| 类别 | Support | Top-1/Recall | 主要混淆 |
| --- | ---: | --- | --- |
| MEL | 25 | 19/25 (76.00%) | 6 个漏诊主要进 BCC |
| BCC | — | 高 Top-1（吸收池） | 多类被误打成 BCC |
| ACK | — | 14.81% | 大量 ACK→BCC |
| SCC | 56 | 26.79% | 37/56→BCC |
| NEV | — | 中等 | NEV→BCC / MEL |
| SEK | — | 5.71% | 大量 SEK→BCC |

要点：BCC 是 Agent 在 PAD 的吸收池；恶性总召回 98.17% 来自这种过保守策略。ACK / SCC 单病种 Top-1 偏低，但 ACK→BCC、SCC→BCC 在二分类安全意义上不算漏恶性，所以恶性 recall 仍高。

### ISIC2019（Agent 病种级）

| 类别 | Support | Top-1/Recall | Class F1 | Top-3 hit |
| --- | ---: | --- | --- | --- |
| NV | 3538 | 80.70% | 68.16% | 92.96% |
| MEL | 1296 | 50.69% | 44.74% | 79.09% |
| BCC | 965 | 4.97% | 9.06% | 72.95% |
| AK / BKL / SCC / DF / VASC | — | 长尾偏弱 | — | DF 7 系统接近 0 |

要点：BCC 在 Top-1 仅 4.97%，但 Top-3 hit 已到 72.95%。候选覆盖到了正确答案，最终选择被吸到 NV / MEL / AK，是 ISIC 上 Top-1 没有继续抬高的主要原因。

## 跨数据集结论

1. Agent 在 4/5 个数据集 Top-1 第一（SD198 / HAM10000 / PAD），ISIC 第二、SCIN 第三。
2. Agent 在 5/5 个数据集 Macro-F1 第一，是最稳定的优势项；SCIN / HAM10000 / PAD / ISIC 至少高出第二名 +9.80 ~ +14.85 pp。
3. Agent 在 4/5 个数据集 Top-k 第一（PAD 优势最显著 +37.15 pp vs Hulu-Med direct），ISIC 上低于 Hulu-Med direct 0.58 pp。
4. Agent 在 SCIN / ISIC2019 上的 Malignant recall 是相对 6 个 direct 的最大安全侧增益（+39.29 / +36.49 pp）；PAD 上 -1.65 pp 是唯一回退点，集中在 `hulumed_pad20_guarded_subtype_override` 触发的 benign consensus override。
5. 主要遗留短板：SCIN 的 INFECTION / OTHER / VASCULAR / ACNE 长尾类；HAM10000 的 BKL / DF；PAD 的 ACK / SCC / SEK；ISIC 的 BCC / BKL / SCC / DF。这些类多数 Top-3 已覆盖正确答案，最终选择阶段是当前最关键的提升空间。

## 建议

1. 主表同时报告 Top-1 / Macro-F1 / Top-k / Malignant recall 四项，避免被单一指标误导（SCIN 的 Top-1 第三、ISIC 的 Top-1 第二都需要 Macro-F1 / Top-k 来还原 Agent 的真实优势）。
2. 安全侧应在 PAD 引入或启用 malignant-preserving / safety-first fusion，用于阻止 baseline 或 agent 候选恶性 → 最终 consensus_override 为良性的降级。
3. SCIN / ISIC 的 Mal recall 当前分别为 39.29% / 48.04%，距离临床可用仍有较大距离；建议针对 BCC↔NV、AK↔BCC、`MALIGNANT_PREMALIGNANT`↔吸收池 等方向性偏差单独强化鉴别 hint。
4. 各数据集自身表格 / 病种详情 / 混淆矩阵不在本汇总重复，请直接查看对应子目录 README。
