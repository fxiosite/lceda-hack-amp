# lceda-hack-amp

> 基于开源 KiCad 功放工程 [`hack_amp`](https://github.com/hack-apollo/hack_amp)（TPA3116D2 Power Amp）的嘉立创 EDA（`.eprj3`）迁移与改造验证仓库。  
> 用于记录并验证 [`lceda-eprj-refactor`](https://github.com/fxiosite/lceda-eprj-refactor) 在**真实传统非 AI 硬件工程跨生态迁移、立创商城 C 编号治理、ERC/DRC 闭环与增量改版**场景下的工程可行性。

---

## 一、目录结构

```text
lceda-hack-amp/
├── source/
│   └── kicad/                   # 上游 hack_amp 必需原始工程文件（KiCad 5，只读基线）
│       ├── amp.pro              # KiCad 5 工程配置（2 层板 / 1.6mm）
│       ├── amp.sch              # KiCad 5 原理图
│       ├── amp.kicad_pcb        # KiCad 5 PCB 版图
│       ├── amp-cache.lib        # KiCad 5 符号缓存库（导入必需）
│       ├── sym-lib-table        # 符号库映射表
│       ├── amp.net              # 原始网表真值（73 器件 / 51 网络，用于迁移网表守恒比对）
│       ├── Power_amp_v1.1_bom.xlsx  # 原始 BOM（用于立创商城 C 编号匹配与对照）
│       ├── amp.pdf              # 原始原理图 PDF 视觉基线
│       ├── LICENSE              # 上游 GPL v3 许可协议
│       └── README.md            # 上游原作者说明与版权声明
├── project/                     # 迁移并治理后的嘉立创 EDA (.eprj3) 工程目录（待生成）
├── reports/                     # 迁移诊断、ERC/DRC 检查、网表比对与 ECO 变更单记录
├── refactor-lock.yaml           # 约束锁配置（供 lceda-eprj-refactor 校验板框/器件/网络守恒）
├── .gitignore
├── LICENSE
└── README.md
```

> 注：上游仓库中的派生制造产物（`Power_amp_Gerber_v1.1/`、`Power_amp_Gerber_v1.1.zip`）与成品展示图未纳入本仓库，仅保留可复现迁移与对照验证所必需的源工程文件。

---

## 二、原始工程基线（`source/kicad/`）

| 指标 | 基线值 | 来源 |
| :--- | :--- | :--- |
| 核心芯片 | TPA3116D2（D 类音频功放） | `amp.sch` / `README.md` |
| 原始工具链 | KiCad 5（双层板，板厚 1.6mm） | `amp.pro` |
| 器件总数 | **73** | `amp.net` |
| 网络总数 | **51** | `amp.net` |
| 立创商城 C 编号绑定率（导入前） | **0%** | KiCad 原生工程 |

---

## 三、`lceda-eprj-refactor` 可行性验证清单

按阶段记录本工程在 `lceda-eprj-refactor` 引擎上的实测推进情况：

- [x] **S0 基线初始化**：归档 `hack_amp` 必需 KiCad 5 源工程文件、原始网表（`amp.net`）与原始 BOM（`Power_amp_v1.1_bom.xlsx`），建立 `project/`、`reports/` 与 `refactor-lock.yaml`。
- [x] **S1 原生导入与离线解析**：已通过 `lceda-pro 4.1.126` 完成 KiCad 5 → `.eprj3` 导入（[project/](project/)），并通过 `eprj3-parser` 与在线 ERC/DRC 完成基线诊断，详见 [reports/S1-baseline-diagnosis.md](reports/S1-baseline-diagnosis.md) 与 [reports/s1-baseline-audit.json](reports/s1-baseline-audit.json)。
  - 关键实证：发现原生直接导入会静默丢失全部 108 个原理图符号实例；经 `amp-cache.lib` 拆分 + `sym-lib-table` 相对路径预处理后 **108/108 符号与 73/73 器件 100% 恢复**，PCB **51/51 网络拓扑 100% 守恒**；当前基线存在 **0% 立创 C 编号绑定、ERC 11 Fatal / 97 Warn、PCB 严格 DRC 86 处违例**。
- [x] **S2 立创化 BOM 治理与转换损伤修复**：
  - 反哺 `lceda-eprj-refactor/packages/eprj3-parser` 修复 `DEVICE META` 属性继承，离线解析准确识别 **73/73 BOM 器件**（`BREATH-555` 单测 3/3 零回归）；
  - 实时检索并原位绑定 **73/73（100%）立创商城 C 编号**，修复 `L2/L3/L4` `10uF` → `10uH` 标注错误，并通过轨道 A 补齐 11 处 `MISSFOOTPRINT` 封装 UUID，**原理图 ERC 降至 0 Error**；
  - 对齐 `amp.pro` 线宽规则（0.2–5.0mm）消除 **62 处 Physical Error**，并从 `source/kicad/amp.kicad_pcb` 确定性恢复全部 **185 段导入丢弃的铜走线**，重建双面 GND 铺铜后 **23 处 Connection Error 降至 0**；
  - 约束锁守卫（[refactor-lock.yaml](refactor-lock.yaml)）**0 违例 / 0 mil 偏移**，51 网络 **100% 守恒**，详见 [reports/S2-eco-report.md](reports/S2-eco-report.md) 与 [reports/s2-lcsc-bom-binding.json](reports/s2-lcsc-bom-binding.json)。
- [ ] **S3 最终门禁收敛（0 Netlist Error）**：清理空白模板 `Schematic1` / `PCB1`，对齐原理图与 PCB 网络前缀差异后执行增量同步，收敛最后 1 处 `Netlist Error` 至 **严格 DRC 0 Error**。
- [ ] **S4 ECO 与回滚闭环验证**：输出标准 Markdown + JSON ECO 变更单至 `reports/`，并验证异常约束冲突/不存在料号时的无损快照回滚（SHA-256 一致）。

---

## 四、上游出处与许可说明

- 上游硬件工程：`hack-apollo/hack_amp`（作者：HACK实验室）
- 上游原始硬件设计文件（`source/kicad/` 下）遵循 **GNU General Public License v3.0 (GPL-3.0)**，完整协议与原作者版权声明保留于 [source/kicad/LICENSE](source/kicad/LICENSE) 与 [source/kicad/README.md](source/kicad/README.md)。
