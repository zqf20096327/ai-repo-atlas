# DemonGatanjieu/Anomalous_Model_Browser

⭐ 308 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 内的本地素材管家与创作工作台（AI 可选）**

以 ComfyUI 扩展形式安装（零自定义节点），提供模型页扫描归位、SHA-256 指纹找回缺失模型、输出图库检索与工作流还原、词块提示词工坊、一句话直出、角色设定集与画布存档等功能。AI 部分完全可选：通过 MCP 协议接入用户自备的客户端（如 Claude、Cursor），默认只操作画布副本、支持权限确认与隐私代号替换。100% 本地运行，不占显存，卸载后 ComfyUI 原有内容不受影响。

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

- SHA-256 指纹匹配找回改名/缺失模型，提供下载线索
- 按提示词、checkpoint、LoRA、seed 或哈希检索 output 图库并还原工作流
- 词块提示词工坊支持中文输入转英文词块与权重调整
- 可选 MCP 接入自有 AI 客户端，带权限控制与隐私代号替换

## 适用场景

- 整理散落的 ComfyUI 模型文件并找回红框缺失模型
- 按参数检索过往出图并一键还原整套工作流
- 不连线的情况下写一句话直接出图
- 用自己的 MCP AI 客户端以自然语言操作 ComfyUI 画布

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L23: - **Zero custom nodes, zero lock-in.** Everything uses native ComfyUI nodes; exported PNGs and workflows open clean
> L71: #### 5. Connect your own AI (optional — AMB keeps the rules)
> L159: #### 5. 接上你自己的 AI 副驾驶（完全可选，规矩由 AMB 守住）

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 249 --> 310
    line [254, 260, 265, 266, 271, 272, 274, 275, 279, 282, 285, 287, 288, 290, 292, 294, 296, 299, 300, 302, 305, 305]
```

2026-12-03 254 → 2027-01-02 305（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b1ecaf8349f3` · [字段定义](../../DATASET.md)*
