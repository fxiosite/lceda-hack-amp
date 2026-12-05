# S1 基线迁移与离线/在线诊断报告（`hack_amp` → `.eprj3`）

- **诊断时间**：2026-12-05
- **客户端版本**：嘉立创 EDA 专业版 `lceda-pro 4.1.126.e878aa07`（`HALF_OFFLINE` 模式）
- **原始基线**：`source/kicad/`（KiCad 5，`amp.net` 真值：**73 器件 / 51 网络**）
- **导入产物**：`project/lceda-hack-amp.eprj3`（`sch/amp/amp.esch2` + `pcb/amp.epcb2`）
- **原始审计数据**：[s1-baseline-audit.json](s1-baseline-audit.json)

---

## 一、核心结论摘要

| 检查维度 | 原始 KiCad 基线 | 直接原生导入 | 预处理后导入（当前基线） | 结论 / 风险等级 |
| :--- | :---: | :---: | :---: | :--- |
| **SCH 符号实例数** | 108（73 器件 + 35 电源） | **0（仅 1 图框）** | **109（73 器件 + 35 电源 + 1 图框）** | 🟢 预处理后 100% 恢复 |
| **PCB 封装数** | 73 电气 + 6 机械/丝印 | 79 | **79（73/73 电气 100% 对齐）** | 🟢 100% 对齐 |
| **PCB 网表拓扑守恒** | 51 网络 | 51/51 (100%) | **51/51 (100% 引脚集合一致)** | 🟢 拓扑零丢失 |
| **PCB 板框尺寸** | 99.50 × 75.90 mm | 99.50 × 75.90 mm | **99.50 × 75.90 mm** | 🟢 坐标精确 |
| **立创商城 C 编号绑定率** | 0% | 0% | **0 / 73 (0%)** | 🔴 需 S2 立创化治理 |
| **原理图 ERC** | — | — | **108 条（11 Fatal + 97 Warn）** | 🔴 需 S2/S3 治理 |
| **PCB 严格 DRC** | — | — | **86 处违例（未通过）** | 🔴 需 S3 治理 |

---

## 二、关键工程发现（直接验证 `lceda-eprj-refactor` 价值）

### 发现 1：KiCad 5 直接导入存在“原理图器件静默全丢”缺陷，需确定性预处理
- **现象**：直接将 `source/kicad/`（`amp.pro` + `amp.sch` + `amp.kicad_pcb` + `amp-cache.lib` + `sym-lib-table`）打包并通过 `eda.sys_FileManager.importProjectByProjectFile(..., 'KiCad')` 导入后：
  - `amp.epcb2` 完整导入（79 封装 / 51 网络）；
  - `amp.esch2` 仅 85 KB，**全部 108 个原理图符号实例（73 器件 + 35 电源符号）被静默丢弃**，仅保留 42 条导线（177 线段）、24 段文本与 1 个 A4 图框。
- **根因**：`source/kicad/sym-lib-table` 引用了原作者本机 Windows 绝对路径（`D:/software/KICAD/NewLibcool.pretty-master/LibCool.lib`），且 `amp-cache.lib` 中的符号名带有库前缀下划线（如 `LibCool_C(M)`），与 `amp.sch` 中的 `LibCool:C(M)` 无法直接匹配。
- **确定性解法（建议沉淀为 `lceda-eprj-refactor` 的 `kicad5-sanitizer` 模块）**：
  1. 离线解析 `amp-cache.lib`，按前缀确定性拆分为 `LibCool.lib`（11 符号）、`amp-rescue.lib`（4 符号）、`power.lib`（3 符号），并还原 `DEF <symbolName>`；
  2. 生成相对路径 `${KIPRJMOD}/<lib>.lib` 的 `sym-lib-table` 并同步写入 `amp.pro` `[eeschema/libraries]`；
  3. 重新导入后 `amp.esch2` 由 85 KB 增至 1.1 MB，**108 / 108 符号实例（73 器件 + 35 电源）100% 恢复**。

### 发现 2：`eprj3-parser` 离线解析器暴露 2 处真实适配缺口
运行 `lceda-eprj-refactor/packages/eprj3-parser` 对 `project/` 进行离线解析时：
1. **PCB 解析完全准确**：成功提取全部 79 个封装、51 个网络（与 `source/kicad/amp.net` 引脚集合 **51/51 100% 一致**）及板框几何（`99.50 × 75.90 mm`）。
2. **`bomComponents` 统计偏少（0 vs 73）**：KiCad 导入生成的 `.esch2` 将 `"Add into BOM": "yes"` 写在 `DEVICE` 的 `META` 块中，而未在每个 `COMPONENT` 实例上重复写入 `ATTR`，导致当前 `circuit-graph.ts` 仅查实例 `ATTR` 时返回 `bomComponentCount: 0`（而在线 `getState_AddIntoBom()` 可正确读出）。需在 `eprj3-parser` 中补充 `DEVICE META` 属性继承逻辑。
3. **空模板文档共存**：`createProject` + `Existing Project` 导入后会并存默认空白文档（`Schematic1/P1.esch2`、`PCB1.epcb2`）与导入文档（`amp.esch2`、`amp.epcb2`），解析器与驱动层需按有效板级文档过滤，并在治理阶段清理空模板文档。

### 发现 3：在线 ERC / 严格 DRC 与原始工程脏数据诊断
1. **原理图 ERC（11 Fatal + 97 Warn）**：
   - **11 条 `fatalError`** 均为 `MISSFOOTPRINT`（原理图器件与封装未正确绑定，含 `C1`、`C2`、`L1`–`L4` 等）；
   - **97 条 `warn`** 涉及未标注/悬空引脚与电源网络检查告警。
2. **PCB 严格 DRC（86 处违例，`strictDrcPassed: false`）**：
   - `Physical Error`（`Track` 线宽/间距违例）：**62 处**
   - `Connection Error`（开路/断连飞线）：**23 处**（涉及 `/IN_R`×5、`VCC`×6、`/IN_L`×2、`Net-(CON1-Pad1)`×2、`Net-(C19-Pad1)`×2、`Net-(C36-Pad2)`×2、`Net-(C22-Pad1)`×2、`Net-(C33-Pad2)`×2）
   - `Netlist Error`（原理图与 PCB 网表不同步）：**1 处**
3. **原始工程脏数据与 BOM 绑定率**：
   - 立创商城 C 编号绑定率为 **0 / 73 (0%)**，无法直接进行嘉立创 SMT 贴片下单；
   - PCB 中 `L2`/`L3`/`L4` 功率电感的值字段在原工程中被误标为 `10uF`（应为 `10uH`，与 `L1` 及原理图注释 `CDRH127 10uH/5.4A` 一致）。

### 发现 4：本机 KiCad 10.0.5 跨工具链对照归因（原工程缺陷 vs 转换损伤）
使用本机 **KiCad 10.0.5**（`kicad-cli`）对 `source/kicad/` 隔离副本执行原生 ERC/DRC 对照：

| 维度 | KiCad 10.0.5 原生基线 | 嘉立创 EDA 4.1.126 导入后 | 归因结论 |
| :--- | :---: | :---: | :--- |
| **PCB 未连接 / 断连** | **`0` unconnected items** | **`23` Connection Errors** | 🔴 **100% 跨软件转换损伤**（原板完全连通） |
| **PCB 物理 Error** | **`6` Errors**（1 处 `Net-(C21-Pad1)` 0.0000mm 幽灵线段交叉 + 5 处铺铜间距 0.5068mm vs 0.5080mm） | **`62` Physical Errors** | 🟡 原工程 6 处轻微问题，叠加嘉立创更严工艺规则与坐标微偏放大 |
| **PCB Warning** | 109（`lib_footprint_issues: 79`、`silk_edge_clearance: 22`、`track_dangling: 6`、`silk_over_copper: 2`） | — | 原工程历史告警 |
| **SCH ERC** | 42 Error（`wire_dangling: 35`、`label_dangling: 7`）+ 301 Warn（含 `endpoint_off_grid: 107`） | 11 Fatal（`MISSFOOTPRINT`）+ 97 Warn | 两者互补：KiCad 暴露原图离格，嘉立创暴露封装解绑 |
| **旧格式升级能力** | `kicad-cli sch upgrade` 不支持 KiCad 5 `.sch`（仅支持 KiCad 6+）；`pcb upgrade` 可升级 `.kicad_pcb` | 依赖预处理后导入 | 证明纯 Node.js `kicad5-sanitizer` 具备不可替代性 |

---

## 三、下一步建议（S2–S3）

1. **反哺 `lceda-eprj-refactor` 内核**：
   - 在 `eprj3-parser` 中补齐 `DEVICE META` 属性继承，使 `bomComponents` 在 KiCad 导入工程上准确返回 73；
   - 将 KiCad 5 `*-cache.lib` 拆分预处理逻辑沉淀为独立迁移工具模块。
2. **推进 S2（立创化 BOM 治理）**：
   - 清理空模板 `Schematic1` / `PCB1`；
   - 基于 `source/kicad/Power_amp_v1.1_bom.xlsx` 对 73 颗器件执行立创商城实库检索与回读绑定（优先修复 11 颗 `MISSFOOTPRINT` 器件与阻容基础库归一化），并修正 `L2/L3/L4` 的 `10uF` → `10uH` 标注错误。
3. **推进 S3（ERC/DRC 收敛与约束锁守卫）**：
   - 启用更新后的 [refactor-lock.yaml](../refactor-lock.yaml) 锁定板框与板边接口（`P2`/`P3`/`P4`/`RV1`/`SW1`/`U4` 等），修复 23 处 `Connection Error` 与 62 处 `Physical Error`，收敛至 **ERC 0 Error + 严格 DRC 0 Error + 51 网络 100% 守恒**。
