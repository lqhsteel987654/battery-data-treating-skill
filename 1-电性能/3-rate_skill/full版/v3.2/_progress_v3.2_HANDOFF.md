# 倍率 Skill v3.2 当前进度交接（2026-05-08）

## 本次对话已完成

### ✅ rate（重型）v3.2 全部 4 项修复
1. **倍率减半问题**（用户反馈"实际倍率的 1/2"）
   - `rate_analyze.py` `_guess_rated_capacity` common 列表加 28/48/56/85/95/110 等动力电芯容量；容差从 12% 收紧到 6%；外推 fallback 用四舍五入实测值
   - `run()` 加 sanity check：若 formation_cap > 1.3×rated 或 < 0.5×rated，cap_basis 回退到 rated_ah
   - 充电样品兜底：没大放电步时用充电工步最大容量作 formation_cap

2. **倍放主表 → 测试报告**
   - `build_excel.py` 中 `build_template_report` 的 sheet 名直接改为"测试报告"（之前是"倍充主表"/"倍放主表"）
   - 注意：旧 `build_main_table` 函数（line 631-893）仍在文件中但未被调用，可清理也可保留

3. **图表（按用户画图.txt）**
   - 新增 `_write_template_charts(ws, r, main_points, base)` 函数
   - 倍充 5 张：恒流容量充入比、容量保持率、中心温升、正极温升、负极温升
   - 倍放 4 张：放电容量保持率、中心温升、负极温升、正极温升
   - 数据源附在 sheet 末尾隐藏区，图锚点在 col N+ 处（不挡顶部公式区）
   - 每张图大小 12.5×7.5cm，2 列布局

4. **额定容量识别**
   - 28 加入 common 列表 → 27.92Ah 正确 snap 到 28（不再 30）

打包：`/mnt/user-data/outputs/rate_v3.skill` (48 KB)
样例：`/mnt/user-data/outputs/SAMPLE-A_倍率充电_v3.2.xlsx`、`SAMPLE-B_倍率放电_v3.2.xlsx`

## ⚠️ rate_lite v3 没同步以下改动（下次对话需要补）

用户反馈是统一的，rate_lite 也需要同步：

1. **rate_lite 测试报告 sheet 也需加图表**
   - 当前 rate_lite 有"原始数据画图"sheet（叠加多样品折线图），但用户的画图模板是按单样品的"测试报告"sheet 内画图
   - 需要在 rate_lite 的 `_write_template_report` 末尾加同样的 `_write_template_charts`，每个样品自己的小图

2. **rate_lite 也存在倍率减半风险**
   - rate_lite 的 actual_capacity 算法（`find_actual_capacity` 在 rate_lite.py ~line 762）需要同步加 sanity check：actual ≤ 1.3×rated_ah，超出回退
   - rate_lite 没有 rated_ah 推断逻辑，需要参考 rate_analyze 的 `_guess_rated_capacity`

3. **rate_lite 需要用 `_guess_rated_capacity` 推断标称**
   - 当前 rate_lite 仅从文件名抽 `\d+Ah`，需要加上从工步层 max(cap) 反推 + common 列表 + 6% 容差

## 关键代码位置（rate v3.2）

### rate_analyze.py（1312 行）
| 行 | 说明 |
|---|---|
| 170-220 | `RatePoint` dataclass（v3 字段：records, cc_cap_Ah, cc_energy_Wh, cc_end_idx）|
| 371-389 | `_guess_rated_capacity` ⭐ v3.2 修复（28Ah 等加入 common，6% 容差）|
| 480-575 | `_extract_cc_cv` v2 路径 |
| 583-740 | `_extract_step_records` v3 全量记录抽取 + step-local 归一化 + CC 切片 |
| 1047-1075 | formation_cap 计算 ⭐ v3.2（充电 fallback + sanity check）|
| 1099-1115 | rated_ah + formation_cap_for_basis 计算 ⭐ v3.2 |
| 1144-1148 | rate_C 计算 |

### build_excel.py（约 2080 行）
| 行 | 说明 |
|---|---|
| 333 | `build_summary` |
| 631-893 | 旧 `build_main_table`（未调用，可删）|
| 894 | `build_details` |
| 1141 | `build_charge_tracking` |
| 1206 | `build_discharge_tracking` |
| 1276 | `build_health_check` |
| ~1442-1880 | `_write_template_report` v3 测试报告核心（从 rate_lite 复制）|
| ~1886-1950 | `build_template_report` ⭐ v3.2：sheet 名"测试报告"+ 调用图表函数 |
| ~1955-2050 | `_write_template_charts` ⭐ v3.2 新增：5/4 张图 + 数据源 |
| ~2055 | `build()` 主函数 |

## 测试结果

合成数据 SAMPLE-A（充电 7 档 0.33-5C）：
- sheet：分析概要、测试报告、分析详情、充电特性追踪、健康度体检（5 sheet）
- 测试报告 R4：实测容量 27.920Ah，rated 28Ah，基准 1C
- 测试报告 R5：0.33C/0.5C/1C/2C/3C/4C/5C ✓
- 测试报告含 5 张图 ✓
- 顶部 12 行公式溯源 ✓
- 数据块 7 个 ✓

合成数据 SAMPLE-B（放电 8 档 0.33-6C）：
- sheet：分析概要、测试报告、分析详情、放电特性追踪、健康度体检
- 测试报告 R4：实测容量 28.191Ah，rated 28Ah
- 4 张图 ✓
- 顶部 9 行公式 ✓

## 下次对话起步建议

```
继续未完成工作：rate_lite v3 同步 rate v3.2 的 4 项改动：
  1) rate_lite 的"测试报告"sheet 加趋势图（5/4 张），参考 rate v3.2 中的 _write_template_charts 函数
  2) find_actual_capacity 加 sanity check
  3) 加 _guess_rated_capacity 逻辑（从工步层 max(cap) 反推 + 6% 容差 common 列表含 28/48/56）
  4) 处理用户合成数据中倍率被识别错误的边界情况

参考实现位置：
  - /home/claude/work/new_skill/rate/scripts/rate_analyze.py (line 371-389: _guess_rated_capacity)
  - /home/claude/work/new_skill/rate/scripts/build_excel.py (line ~1955: _write_template_charts)

当前 skill 状态：
  - rate v3.2 已打包 /mnt/user-data/outputs/rate_v3.skill
  - rate_lite v3 已打包但需同步上述改动
```

## 用户的 4 项反馈原文（供下次对话参考）

> "1.里面的倍率都是实际倍率的1/2，这不对吧？
>  2.倍放主表不要了，用测试报告代替；
>  3.测试报告里的图一张也没有按倍充倍放画图txt文件画图；
>  4.额定容量是28Ah你标的30Ah哪里来的？"

针对 rate（重型）已全部修复，针对 rate_lite 待同步。
