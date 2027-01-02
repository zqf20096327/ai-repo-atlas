# zly258/P3dPyPad

⭐ 25 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/zly258/P3dPyPad) · [官网](https://zly258.github.io/P3dPyPad/) · 个人维护 · 中文 README

**不会编程也能创建 Plant 3D 参数化构件的 AI 辅助工具包**

面向 AutoCAD Plant 3D 工程师的参数化构件工具集：提供 Plant 3D 插件（F5 免重启热更新、批量验证、一键部署/清理回滚）、基于 PySide6 + Manifold-3D 的独立离线工作台（无需 AutoCAD 即可复刻外形、生成预览图、管理 .pcat/.acat/.pspc 库）、WebAssembly 浏览器预览，以及 plant3d-python-cad-generator 技能包——任何支持 Skills 的 AI Agent 可按其规则从图纸、尺寸表或自然语言需求生成参数化脚本、规格 CSV、四档缩略图与库文件。README 明确 AI 仅辅助生成，工程人员仍需核验数据与真机结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Skills 技能包固化规则与 API 手册，AI 按白名单原生 API 生成双端兼容脚本与同名 6 件套交付物
- PYPAD 通过 DEV_PROXY 与 PnP3dACPAdapter.arx 实现 F5 免重启热更新
- 同时编译 net472（Plant 3D 2019-2024）与 net8.0-windows（2025-2027）多版本兼容
- 内置 PYTRAYCONV/PYTRAYFLIP 槽式电缆桥架转换与弯通翻转，依据 T/CECS 31-2017 / JB/T 10216

## 适用场景

- 从厂家样本图纸和尺寸表生成 Plant 3D 参数化构件脚本与元件库
- 不改脚本重启即可在 CAD 视口热更新调试三维实体
- 不启动 AutoCAD 离线核对构件外形、端口并发布管理库
- 把圆管路径批量转换为矩形电缆桥架等级库

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14: **从厂家样本到可用元件库，不必先学会 Python。** 提供图纸、尺寸表或自然语言需求，配合支持 Skills 的 AI Agent 即可按规则生成参数化 Python 脚本、规格 CSV 和四档缩略图。再用 Plant 3D
> L22: |AI Skills|依据尺寸表、图纸或描述生成参数化脚本及同名交付资产|Skills 文档；任何能读取技能文件并运行所需工具的 Agent 均可按规范使用|
> L25: **注意**：插件需要相应版本的 AutoCAD Plant 3D；独立工作台和浏览器是离线几何复刻，不等于 Plant 3D 原生 ACIS 实体验证。AI 生成的脚本仍须按目标版本做真实尺寸、端口、布尔结果及真机检查。

## 星数曲线

```mermaid
xychart-beta
    title "zly258/P3dPyPad 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-28 23 → 2027-01-02 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d3ad9d7814c7` · [字段定义](../../DATASET.md)*
