# Project ZERO — 定制艺术 PCB（65mm × 95mm）

本项目为基于嘉立创 EDA 专业版制作的定制工艺 PCB（尺寸 `65mm × 95mm`），采用 **哑黑阻焊 + 露铜沉金 + 白色丝印** 工艺设计。仓库提供带嘉立创客编占位符与纯净无客编两个版本，包含完整的 `eprj3` 工程源码、可直接下单的 Gerber 制板文件以及各图层 PNG 预览图。

## 效果图预览

| `v1-with-jlc`（含客编位版） | `v2-clean-no-jlc`（纯净无客编版） |
| :---: | :---: |
| ![含客编位预览](./docs/Final_Preview_1_With_CodeBox.png) | ![纯净版预览](./docs/Final_Preview_2_No_CodeBox.png) |

---

## 版本说明

| 版本目录 | 客编占位符 | 适用场景 |
| :--- | :--- | :--- |
| **`v1-with-jlc/`**（推荐） | 已在丝印层预留标准 12 位 `JLCJLCJLCJLC` | **嘉立创直接下单**。下单时选择“指定位置添加（文件已有位置）”，避免工厂在图案空白处随机加印客编。 |
| **`v2-clean-no-jlc/`** | 无任何客编占位符（纯净图面） | 适合在嘉立创勾选 **不加客编** 服务、发往其他板厂打样，或用于二次修改与图案参考。 |

---

## 目录结构

* **`v1-with-jlc/`**（含 `JLCJLCJLCJLC` 客编占位符）
  * `eda-project/`：嘉立创 EDA 专业版工程（`.eprj3` 入口文件及同级数据目录）
  * `gerber/`：可直接上传下单的 `v1-with-jlc/gerber/Zer0_Renata_65x95mm_JLCPCB_Gerber_With_JLCJLCJLCJLC.zip` 压缩包
  * `layers-png/`：各图层 PNG 导出图（丝印、阻焊开窗、线路等）
* **`v2-clean-no-jlc/`**（纯净版，无客编占位符）
  * `eda-project/`：嘉立创 EDA 专业版工程（`.eprj3` 入口文件及同级数据目录）
  * `gerber/`：可直接上传下单的 `v2-clean-no-jlc/gerber/Zer0_Renata_65x95mm_JLCPCB_Gerber.zip` 压缩包
  * `layers-png/`：各图层 PNG 导出图
* **`docs/`**：3D 渲染图、实物效果展示图
* **`README.md`**：项目说明文档

---

## 嘉立创打样下单参数

下载对应版本的 `gerber/*.zip` 压缩包，前往 [嘉立创下单平台](https://www.jlc.com/) 上传文件，并按以下参数配置（其余未列出选项保持默认即可）：

| 参数项 | 推荐选项 | 说明 |
| :--- | :--- | :--- |
| **板材类型** | `FR-4` | 标准玻纤板 |
| **板子层数** | `2 层板` | 双面板 |
| **外形尺寸** | `65mm × 95mm` | 上传 Gerber 后系统自动识别 |
| **出货方式** | `单片` | 单个独立板出货，无需拼板 |
| **板子厚度** | `1.6mm` | 手感挺括，适合做卡片或挂件 |
| **阻焊颜色** | `哑黑色` | 质感细腻不反光，与金色沉金对比度极佳 |
| **字符颜色** | `白色` | 在哑黑板面上清晰醒目 |
| **表面处理（焊盘喷镀）** | `沉金` | 露铜区域呈现亮金色且防氧化 |
| **阻焊覆盖** | `过孔盖油` | 避免过孔露铜影响整体画面观感 |
| **客编位置** | `指定位置添加(文件已有位置)` | 仅 `v1-with-jlc` 适用；标志增加方式选 **`每个单片内增加`** |
| **隔白纸服务** | 按照个人需求 | 勾选可减少板间运输摩擦划痕，实测是真空包装，没什么必要勾选 |
| **其余选项** | `保持默认` | 无需额外改动（无 SMT 贴片/钢网需求） |

---

## 二次修改方法

1. 克隆或下载本仓库，**切勿单独移动 `.eprj3` 文件**（需保持它与同级数据文件夹在同一目录下）。
2. 打开 **嘉立创 EDA 专业版（LCEDA-Pro）**，点击 `文件 → 打开`，选择对应版本 `eda-project/` 下的 `.eprj3` 文件。
3. 修改完成后按 `Ctrl + S` 保存，点击顶部菜单 `导出 → PCB制板文件(Gerber)` 即可生成新的下单压缩包。

---


## 关于本项目 / About

本项目为《龙族》主题**纯装饰性无源艺术 PCB**（65×95mm，双层板，FR-4 1.6mm，哑黑阻焊、沉金、白色丝印）。
板面**不包含任何电子元器件、走线电路或电源接口**，无需 BOM、钢网及 SMT 贴片，不涉及电气/ESD 保护设计。

## 文件说明（Gerber）

- **含客编占位打样版（`v1-with-jlc/`）**：`v1-with-jlc/gerber/Zer0_Renata_65x95mm_JLCPCB_Gerber_With_JLCJLCJLCJLC.zip`
- **无客编纯净版（`v2-clean-no-jlc/`）**：`v2-clean-no-jlc/gerber/Zer0_Renata_65x95mm_JLCPCB_Gerber.zip`

> 注：下单前请务必在嘉立创 Gerber 查看器与 3D 预览中确认尺寸、开窗与丝印方向。

## 开源协议与免责声明 / License & Disclaimer

- 本仓库原创 PCB 版面与文档基于 **[CC BY-NC-SA 4.0](LICENSE)** 开源：**保留署名**（`RenataZer0` 及本仓库链接）、**禁止商用**、**演绎作品须采用相同协议**。
- 本项目为**非官方《龙族》同人二创作品**，原作相关角色与知识产权归原作者及官方所有，详见 [NOTICE](NOTICE)。
- 所有文件按“现状（AS IS）”提供，仅供个人学习、交流与非商业打样收藏，请勿直接用于商业售卖或去署名倒卖。
- *This is an unofficial, non-commercial fan-art PCB project inspired by Dragon Raja (《龙族》). Original layout and docs by RenataZer0 are licensed under CC BY-NC-SA 4.0; third-party IP belongs to its respective owners. Files are provided "as is".*
