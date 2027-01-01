# steve-trantn/Steve-AI-Connect

⭐ 9 · PowerShell · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/steve-trantn/Steve-AI-Connect) · 个人维护

**把 ZWCAD/AutoCAD/ADSCivil 连到 Claude/ChatGPT/Gemini 的 MCP 连接器**

面向越南语 CAD 用户的桌面安装工具：通过一键安装包在 Windows 上部署多个 MCP server（ZWCAD/AutoCAD 76 tool、ADSCivil 约 290 tool、Revit 38 tool、Office 26 tool），把已安装的 Claude Code、ChatGPT Codex、Antigravity (Gemini) 等助手接入 CAD，使其读取图层、绘图、改图、统计、建 3D、导出 IFC。注册一次（邮箱验证）后可离线使用；exe 未签名会触发 SmartScreen 警告；助手需另行登录各厂商账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 ZWCAD/AutoCAD 提供 76 个 MCP tool：读图层、量算、绘图、改图、3D 建模、导出 IFC4/IFC4.3
- 内置 Vietnamese 语言 skill：cong-3d、boc-khoi-luong、xuat-ifc、kiem-tra-ban-ve 等，并支持自建 skill
- 非 AI 面板功能：图纸检查、块统计、图框填写可直接输出 Excel，不消耗 AI 调用
- 两种安装包：Full 版内置 Python 3.12 与全部依赖可离线安装，Setup 版在线下载依赖

## 适用场景

- 在 ZWCAD/AutoCAD 里用越南语对话读取图层、统计对象、绘制和修改图形
- 从 DWG/PDF 构建排水管 3D 模型并导出 IFC 4.3
- 按 TCVN 5729:2012 / 4054:2005 对线路与纵断面做 KCS 检查并出 Excel 报表
- 用 AI 批量读写 Word/Excel/PowerPoint 文件生成工程文档

## 场景标签

 · 领域:CAD/工程设计

## 证据(README 行号)

> L5: Sau khi kết nối, bạn chỉ cần trò chuyện với trợ lý AI bằng tiếng Việt và nó sẽ **điều khiển trực tiếp phần mềm đang 
> L76: |CAD|MCP server|Yêu cầu|Chi tiết|

## 星数曲线

```mermaid
xychart-beta
    title "steve-trantn/Steve-AI-Connect 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-27", "2027-01-01"]
    y-axis "stars" 3 --> 10
    line [4, 6, 7, 8, 9, 9]
```

2026-12-04 4 → 2027-01-01 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9f3a6434fd99` · [字段定义](../../DATASET.md)*
