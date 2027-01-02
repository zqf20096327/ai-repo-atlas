# qxianhong177-blip/revit2018-mcp

⭐ 3 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/qxianhong177-blip/revit2018-mcp) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 驱动 Revit 2018 建模的服务**

由 C# Revit 2018 Add-in 与 Python stdio MCP Server 组成，共提供 48 个原生工具，使 Antigravity/Cursor/Claude Desktop/Cline 等 MCP 客户端能通过 Revit 2018 API 驱动本机打开的 Revit 生成建筑与结构模型。功能覆盖标高轴网、墙柱梁板、门窗楼梯、16G101 平法真三维配筋、CAD 双墙合并识别、碰撞检查、BOM CSV 算量导出与模型体检。零第三方依赖：C# 端用系统自带 csc.exe 编译，Python 端仅用标准库，通过 127.0.0.1:48884 本地 TCP + Token 鉴权通信。面向国内高校土木/建筑/BIM 专业学生。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个原生 MCP 工具：标高轴网/墙体/柱梁板/门窗楼梯/栏杆等建筑构件生成
- 16G101/22G101 平法标注生成真三维 OST_Rebar 实体钢筋与重量计算
- CAD .dwg/.dxf 链接读取：双墙线自动合并与闭合矩形柱框识别
- revit_clash_check 纯文本碰撞雷达、BOM CSV 算量导出、13 项模型体检与 doctor.bat 环境诊断

## 适用场景

- 机房 Revit 2018 环境下用 AI 客户端完成土木课设/毕设建模
- BIM 技能等级考试备考的全楼自动建模与质检
- 从 CAD 图纸自动翻模生成 Revit 墙柱
- 按平法标注生成三维配筋并导出钢筋/混凝土算量表

## 场景标签

 · 领域:建筑/土木 BIM 工具

## 证据(README 行号)

> L16: **Revit 2018 Bridge MCP** 让 **Antigravity / Cursor / Claude Desktop / Cline** 等 AI Agent 通过原生 Revit 2018 API 直接驱动你电
> L3: > **专为国内高校土木 / 建筑 / 工程造价 / BIM 专业大学生打造的开源 Revit 2018 MCP 服务**
> L74: - **全原生编译 + 内存防泄漏 + 本地门锁**：全部 48 个内置工具均为 C# 原生路由（零动态编译内存泄漏），`/exec` 启用 SHA-256 编译缓存；本地端口内置 **`X-Bridge-Token` 鉴权 + 

## 星数曲线

```mermaid
xychart-beta
    title "qxianhong177-blip/revit2018-mcp 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e98848a44f84` · [字段定义](../../DATASET.md)*
