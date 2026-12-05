# ECO 变更单：ECO-S2-HACK-AMP-MIGRATION-REPAIR

- **工程名称**：`lceda-hack-amp-v2`
- **改版意图**：完成 hack_amp 73 颗器件立创商城 C 编号实库绑定、修复 11 处 MISSFOOTPRINT、修正 L2-L4 标注错误，并确定性修复 62 处 Physical Error 与 185 段缺失走线（23 处 Connection Error）
- **时间**：2026-12-05T11:22:20.401Z
- **最终状态**：**FAILED**
- **改前 SHA-256**：`be9cc86fe9bd7ce91c4b2bd45a61637b54fcaaf0d6b61cc3df86890fb977f86a`
- **改后 SHA-256**：`d027a6cd3f9dd8e9ea3287e240952eb7a44890563080c15e23c94ed4ae905fc0`

## 一、门禁与约束锁验收

| 校验项 | 状态 | 详情 |
| :--- | :---: | :--- |
| **Constraint Guard（约束锁）** | ✅ PASS | 板框锁=true，锁定器件=10，受保护网络=4，违例=0 |
| **原理图 ERC** | ✅ 0 Error | — |
| **PCB 严格 DRC** | ❌ 1 Error | — |
| **网表拓扑守恒** | ✅ 100% 守恒 | — |

## 二、BOM 器件变更明细

| 动作 | 位号 | 变更明细 |
| :--- | :--- | :--- |
| 替换/修改 | `C1` | `supplierPart`:  → C20485565; `footprint`:  → 0b9e9d6cd95f1e8c |
| 替换/修改 | `C10` | `supplierPart`:  → C30034; `footprint`:  → 47498788829b9539 |
| 替换/修改 | `C11` | `supplierPart`:  → C116352 |
| 替换/修改 | `C12` | `supplierPart`:  → C116352 |
| 替换/修改 | `C13` | `supplierPart`:  → C116352 |
| 替换/修改 | `C15` | `supplierPart`:  → C116352 |
| 替换/修改 | `C16` | `supplierPart`:  → C116352 |
| 替换/修改 | `C17` | `supplierPart`:  → C116352 |
| 替换/修改 | `C19` | `supplierPart`:  → C5378 |
| 替换/修改 | `C2` | `supplierPart`:  → C20485565; `footprint`:  → 0b9e9d6cd95f1e8c |
| 替换/修改 | `C20` | `supplierPart`:  → C5378 |
| 替换/修改 | `C21` | `supplierPart`:  → C5378 |
| 替换/修改 | `C22` | `supplierPart`:  → C5378 |
| 替换/修改 | `C27` | `supplierPart`:  → C46653 |
| 替换/修改 | `C28` | `supplierPart`:  → C46653 |
| 替换/修改 | `C29` | `supplierPart`:  → C38141 |
| 替换/修改 | `C3` | `supplierPart`:  → C38141 |
| 替换/修改 | `C30` | `supplierPart`:  → C38141 |
| 替换/修改 | `C31` | `supplierPart`:  → C346939; `footprint`:  → 47498788829b9539 |
| 替换/修改 | `C32` | `supplierPart`:  → C346939; `footprint`:  → 47498788829b9539 |
| 替换/修改 | `C33` | `supplierPart`:  → C9900012295 |
| 替换/修改 | `C34` | `supplierPart`:  → C9900012295 |
| 替换/修改 | `C35` | `supplierPart`:  → C9900012295 |
| 替换/修改 | `C36` | `supplierPart`:  → C9900012295 |
| 替换/修改 | `C37` | `supplierPart`:  → C9900015724 |
| 替换/修改 | `C38` | `supplierPart`:  → C9900015724 |
| 替换/修改 | `C39` | `supplierPart`:  → C9900015724 |
| 替换/修改 | `C4` | `supplierPart`:  → C38141 |
| 替换/修改 | `C40` | `supplierPart`:  → C9900015724 |
| 替换/修改 | `C5` | `supplierPart`:  → C38141 |
| 替换/修改 | `C51` | `supplierPart`:  → C38141 |
| 替换/修改 | `C52` | `supplierPart`:  → C38141 |
| 替换/修改 | `C6` | `supplierPart`:  → C346939; `footprint`:  → 47498788829b9539 |
| 替换/修改 | `C7` | `supplierPart`:  → C346939; `footprint`:  → 47498788829b9539 |
| 替换/修改 | `C8` | `supplierPart`:  → C38141 |
| 替换/修改 | `C9` | `supplierPart`:  → C38141 |
| 替换/修改 | `CON1` | `supplierPart`:  → C9900017043 |
| 替换/修改 | `D1` | `supplierPart`:  → C9900004127 |
| 替换/修改 | `D2` | `supplierPart`:  → C9900011189 |
| 替换/修改 | `L1` | `supplierPart`:  → C2452998; `footprint`:  → 08a8ea9dff5f4dbe |
| 替换/修改 | `L2` | `supplierPart`:  → C2452998; `footprint`:  → 08a8ea9dff5f4dbe |
| 替换/修改 | `L3` | `supplierPart`:  → C2452998; `footprint`:  → 08a8ea9dff5f4dbe |
| 替换/修改 | `L4` | `supplierPart`:  → C2452998; `footprint`:  → 08a8ea9dff5f4dbe |
| 替换/修改 | `P2` | `supplierPart`:  → C22355830 |
| 替换/修改 | `P3` | `supplierPart`:  → C9900089420 |
| 替换/修改 | `P4` | `supplierPart`:  → C9900089420 |
| 替换/修改 | `R1` | `supplierPart`:  → C38522 |
| 替换/修改 | `R10` | `supplierPart`:  → C4328 |
| 替换/修改 | `R11` | `supplierPart`:  → C17817 |
| 替换/修改 | `R12` | `supplierPart`:  → C149504 |
| 替换/修改 | `R13` | `supplierPart`:  → C149504 |
| 替换/修改 | `R14` | `supplierPart`:  → C149504 |
| 替换/修改 | `R15` | `supplierPart`:  → C149504 |
| 替换/修改 | `R16` | `supplierPart`:  → C149504 |
| 替换/修改 | `R17` | `supplierPart`:  → C17737 |
| 替换/修改 | `R2` | `supplierPart`:  → C38522 |
| 替换/修改 | `R20` | `supplierPart`:  → C17634 |
| 替换/修改 | `R21` | `supplierPart`:  → C17634 |
| 替换/修改 | `R22` | `supplierPart`:  → C17634 |
| 替换/修改 | `R23` | `supplierPart`:  → C17634 |
| 替换/修改 | `R3` | `supplierPart`:  → C4328 |
| 替换/修改 | `R4` | `supplierPart`:  → C4328 |
| 替换/修改 | `R5` | `supplierPart`:  → C38522 |
| 替换/修改 | `R6` | `supplierPart`:  → C38522 |
| 替换/修改 | `R7` | `supplierPart`:  → C149504 |
| 替换/修改 | `R8` | `supplierPart`:  → C149504 |
| 替换/修改 | `R9` | `supplierPart`:  → C38522 |
| 替换/修改 | `RV1` | `supplierPart`:  → C9900272306 |
| 替换/修改 | `SW1` | `supplierPart`:  → C9900166555 |
| 替换/修改 | `U1` | `supplierPart`:  → C32710639 |
| 替换/修改 | `U2` | `supplierPart`:  → C183068 |
| 替换/修改 | `U3` | `supplierPart`:  → C183068 |
| 替换/修改 | `U4` | `supplierPart`:  → C2865736 |

## 三、PCB 坐标与板框变更

- **板框（Layer 11）**：✅ 0 偏移
- **器件位移**：无位移器件。

## 四、网络拓扑变更

_全部网络拓扑 100% 守恒，无变化。_
