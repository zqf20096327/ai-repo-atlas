# abdel-darwish-27/bambu-cloud-mcp

⭐ 61 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/abdel-darwish-27/bambu-cloud-mcp) · 个人维护

**MCP 服务器：让 AI 助手在拓竹云模式下搜索模型、切片并打印**

面向拓竹（Bambu Lab）打印机的 MCP 服务器：接入 MakerWorld 搜索/下载、模型悬空检查、调用用户本机 Bambu Studio 预设切片、生成托盘预览、AMS 料盘读取、摄像头快照与发送打印，全程保持打印机处于云模式，Bambu Handy 可继续使用。打印前强制经过 preview/preflight 确认，print_file 仅接受一次性 preview_id。依赖本机 Bambu Studio、Node.js 18+、Python 3（Pillow）与 ffmpeg；云模式下的暂停/恢复/停止签名设置仅限 Linux Flatpak，Windows 暂不支持该功能，Mac/Windows 打印提交 agent 为默认关闭的实验功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在云模式下工作，无需开发者模式或提取密钥，Bambu Handy 保持可用
- 完整流程工具链：MakerWorld 搜索/下载→悬空分析→切片→托盘预览→打印
- AMS 多料盘管理：读取每个料盘的材料/颜色/余量，支持最多 4 个 AMS（16 托盘）多色打印
- 打印前 preflight 校验：仅接受一次性 preview_id，未切片展示过的文件不会被打印

## 适用场景

- 在 Claude 等 MCP 客户端里用自然语言从 MakerWorld 找模型并直接切片打印
- 打印前让助手检查悬空、料盘匹配和托盘布局
- 查看 AMS 各托盘的材料、颜色、余量并做多色打印映射
- 远程查看打印机状态与摄像头快照

## 场景标签

 · 领域:3D打印/工具

## 证据(README 行号)

> L1: Bambu Cloud MCP. Print with your assistant. Keep Bambu Handy.
> L8: Find a model on MakerWorld, check how it will print, slice it with your Bambu Studio presets, and send it from your 
> L33: { "mcpServers": { "bambu": { "command": "node", "args": ["/path/to/bambu-cloud-mcp/dist/index.js"] } } }

## 星数曲线

```mermaid
xychart-beta
    title "abdel-darwish-27/bambu-cloud-mcp 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 44 --> 62
    line [45, 50, 56, 59, 61]
```

2026-12-18 45 → 2026-12-22 61（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `854ce635c96a` · [字段定义](../../DATASET.md)*
