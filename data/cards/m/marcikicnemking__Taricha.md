# marcikicnemking/Taricha

⭐ 33 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/marcikicnemking/Taricha) · 个人维护

**把工程/设计/媒体桌面应用连为一体的本地工作室**

Taricha 是一个运行在本机的免费桌面工作室，通过 bridge 连接 74 个应用与工具（Blender、FreeCAD、KiCad、QGIS 等），在一个工作区内并排显示真实窗口，并在保存时把变更同步到另一应用：脚本在各应用内执行，文件（STL、STEP、SVG、GeoJSON）在保存后重读，公式表可向各应用发送带单位的数值。含 17 个领域的技能包、文件浏览器/时间线/源码管理，以及可选的本地模型或自有 API key 的 AI 助手；连接需手动点击 Start，应用未签名会触发系统警告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 74 个应用与工具，保存即同步（Blender/FreeCAD/KiCad/QGIS 等实时桥接）
- 公式表提供单位与 116 种材料，数值可双向回传
- AI 助手可用本地模型或自有 key，需点击确认才生效
- 提供文件浏览器、编辑器、时间线与源码管理

## 适用场景

- OpenSCAD 画的模型保存后自动出现在 Blender 中
- FreeCAD 与 SolidWorks/Fusion 360 之间用 STEP 文件交换精确形状
- 在一个工作区内管理 CAD、仿真与设计类桌面软件

## 场景标签

 · 领域:工程/设计工具集成

## 证据(README 行号)

> L5: Taricha is a free desktop studio that brings your engineering, design and media apps together.
> L24: |**Bridges**|Links 74 apps and tools, such as Blender, FreeCAD and KiCad: the whole list|
> L29: |**AI assistant**|With a free model on your computer, or your own key. It changes nothing without your click|

## 星数曲线

```mermaid
xychart-beta
    title "marcikicnemking/Taricha 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 36
    line [3, 14, 29, 31, 33, 33]
```

2026-12-27 3 → 2027-01-02 33（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2cbd9094dcd2` · [字段定义](../../DATASET.md)*
