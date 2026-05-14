# v3.7 修复交付（用户 3 项再修订）

## 用户反馈原文 → v3.7 落地

### ① "充电 SOC 图截到 cc_end_idx 取消，照原来到 100%"
**修复**：rate_lite 和 rate 两个 skill 的 SOC 图 `rate_ranges` 计算中删除 `if is_charge and cc_end_idx > 0: end_off = cc_end_idx` 分支，统一用 `end_off = rec_len - 1`（整段画到 100%）。

### ② "容量保持率/能量保持率两列不能删除，填个公式计算出两列的数据"
**修复**：数据块从 12 列恢复为 14 列，加回 `COL_RET_CAP=8` 和 `COL_RET_E=12`，SOC 列改放在末尾 `COL_SOC=13`，stride=15。

每行公式（动态联动基准下拉）：
```
容量保持率 col9 = IFERROR(C{r}/INDEX($C$row_total_cap:$X$row_total_cap, MATCH($Q$4, $C$5:$X$5, 0)), "")
能量保持率 col13 = IFERROR(D{r}/INDEX($C$row_total_eng:$X$row_total_eng, MATCH($Q$4, $C$5:$X$5, 0)), "")
```
意义：每行表示"该档当前累计 cap / 基准档总容量"，末行就是该档的容量保持率，中间行是过程值。

### ③ "可选基准 — 在文件中做个下拉单元格让我选几C为基准"
**修复**：用 openpyxl `DataValidation(type='list', ...)` 在标题行（rate skill: Q4 / rate_lite: 每文件 Q? 浮动）放下拉单元格。下拉值列表 = 顶部 R5（rate_label_row）的所有倍率字符串。

所有保持率/汇总公式（顶部 R11/R12 + 数据块每行 col9/col13）改用 `INDEX/MATCH` 动态引用下拉单元格的值，下拉一变整张 sheet 自动重算。

CLI `--base` 参数仍保留作"初始默认值"（写入下拉单元格的初始内容）。用户可在 Excel 中即时修改。

## 数据块 14 列布局（v3.7）

| col 偏移 | 字段 | 公式/来源 |
|---|---|---|
| 0 | 电流(A) | records[].i |
| 1 | 电压(V) | records[].v |
| 2 | 容量(Ah) | step-local 累计 |
| 3 | 能量(Wh) | step-local 累计 |
| 4 | 中心温度(℃) T3 | records[].t3 |
| 5 | 正极焊印(℃) T1 | records[].t1 |
| 6 | 负极焊印(℃) T2 | records[].t2 |
| 7 | 环境(℃) | records[].tenv |
| **8** | **充电/放电容量保持率** | `=IFERROR(Cn{r}/INDEX(...), "")` ⭐ v3.7 |
| 9 | △T 中心 | `=E{r}-T3_init` |
| 10 | △T 正极 | `=F{r}-T1_init` |
| 11 | △T 负极 | `=G{r}-T2_init` |
| **12** | **充电/放电能量保持率** | `=IFERROR(Dn{r}/INDEX(...), "")` ⭐ v3.7 |
| 13 | SOC(%) | `=IFERROR(C{r}/MAX(C24:C{end})*100, "")` 充电 / `=IFERROR((1-C{r}/MAX(...))*100, "")` 放电 |

## 基准下拉单元格用法（用户视角）

1. 打开 Excel 测试报告 sheet
2. 找到标题行右侧黄色高亮单元格（默认显示 "1C" 或 CLI 指定的初始值）
3. 点击单元格出现下拉箭头
4. 选择想要的基准倍率（0.33C / 0.5C / 1C / 2C 等）
5. 整张 sheet 所有保持率公式自动重算

LibreOffice / WPS / Excel 2010+ 都支持。

## 验证结果（合成数据）

| 文件 | 测试报告 charts | 数据块 col 数 | 下拉单元格 | DataValidations |
|---|---|---|---|---|
| SAMPLE-A 充电 v3.7 | ✅ 9 张 | ✅ 14 列 | ✅ Q4="1C" | ✅ 1 个 |
| SAMPLE-B 放电 v3.7 | ✅ 8 张 | ✅ 14 列 | ✅ Q4="1C" | ✅ 1 个 |
| 批量 lite v3.7 | ✅ 17 张 | ✅ 14 列 | ✅ 每文件 1 个 | ✅ 2 个 |

LibreOffice 重算实测：
- R11 容量保持率（vs 1C 基准）：99.96% - 100.01% ✓
- 0.33C 数据块 R500: RET_CAP=42.9%, RET_E=37.5%, SOC=42.9%（中间过程值）
- 0.33C 数据块 R1341: RET_CAP=100.0%, RET_E=99.4%, SOC=100% （末行）
- R8 CC容量: 25.51 Ah ✓

## 关键代码位置

### rate_lite.py（v3.7）
| 行 | 说明 |
|---|---|
| 42-52 | imports 加 DataValidation |
| 1440-1449 | 列定义改 14 列含 COL_RET_CAP=8, COL_RET_E=12, COL_SOC=13 |
| 1502-1547 | 标题行 + 下拉单元格 + base_total_ref helper |
| 1604-1606 | 充电顶部保持率公式 INDEX/MATCH |
| 1697-1700 | 放电顶部保持率公式 |
| 1700-1707 | 子表头加回保持率列 |
| 1853-1872 | 数据块每行 RET_CAP/RET_E/SOC 公式 |
| 1942 | rate_ranges 取消 cc_end_idx 截取 |

### build_excel.py（v3.7）
| 行 | 说明 |
|---|---|
| 19 | imports 加 DataValidation |
| 1505-1518 | 列定义 14 列 |
| 1568-1610 | 标题行下拉 + base_total_ref |
| 1660 | row_total_cap/eng 提到分支外 |
| 1694-1695 | 充电顶部公式动态化 |
| 1746-1747 | 放电顶部公式动态化 |
| 1762-1771 | 子表头 14 列 |
| 1900-1908 | 数据块每行 RET_CAP/RET_E |
| 2095-2105 | SOC 图常量 STRIDE=15, COL_SOC_OFF=13 |
| 2110-2111 | 取消 cc_end_idx 截取 |

### rate_analyze.py（v3.6 保留）
| 行 | 说明 |
|---|---|
| 978-981 | run() 支持 base_rate 参数（仅作初始值） |
| 1255-1283 | base_rate 选择 + 默认 1C 优先 |

## 文件交付

- `/mnt/user-data/outputs/rate_v3.skill` — 重型 skill
- `/mnt/user-data/outputs/rate_lite_v3.skill` — 批量 skill
- `/mnt/user-data/outputs/_progress_v3.7_source.zip` — 源码备份
- `/mnt/user-data/outputs/SAMPLE-A_倍率充电_v3.7.xlsx`
- `/mnt/user-data/outputs/SAMPLE-B_倍率放电_v3.7.xlsx`
- `/mnt/user-data/outputs/批量_倍率汇总_v3.7.xlsx`

## 下次对话起步指令（如需续）

```
继续 rate / rate_lite v3.7 的维护。如果有新反馈：
源码备份：/mnt/user-data/outputs/_progress_v3.7_source.zip
关键位置：
  - 数据块 14 列 stride=15 (rate_lite L1440, build_excel L1508)
  - 基准下拉 Q4（标题行第 17 列）+ DataValidation
  - 保持率公式 INDEX/MATCH 动态引用 (rate_lite L1853-1872, build_excel L1900-1908)
  - SOC 公式 IFERROR (rate_lite L1844-1852, build_excel L1889-1898)
  - SOC 图 ScatterChart x_axis.scaling.orientation='maxMin'（放电反向）
  - SOC 图常量 STRIDE=15, COL_SOC_OFF=13 (build_excel L2095-2105)
```
