# abdel-darwish-27/bambu-cloud-mcp

⭐ 67 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/abdel-darwish-27/bambu-cloud-mcp) · 个人维护

**MCP 服务器：让 AI 助手在云模式下搜索、切片并打印 Bambu 模型**

面向 Bambu Lab 打印机用户的 MCP 服务器：助手可在 MakerWorld/Printables 搜索并下载模型，检查悬空与朝向，用用户自己的 Bambu Studio 预设切片，预览托盘后发送打印，并通过摄像头帧监控打印、识别拉丝等异常并暂停作业。打印机保持云模式，Bambu Handy 可继续使用。依赖已安装并登录的 Bambu Studio（加载其网络插件、后台运行其命令行切片器）；暂停/恢复/停止的云模式签名仅 Linux 支持，Mac 与 Windows agent 为实验性且默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MakerWorld/Printables 搜索、下载与模型编辑（缩放/旋转/放平/加厚底座）
- 使用用户自己的 Bambu Studio 预设后台切片并生成托盘预览
- 读取 AMS 料盘并支持多色打印映射（ams_mapping）
- print_file 仅接受 10 分钟内一次性的 preview_id，先预览后打印

## 适用场景

- 通过对话在 MakerWorld 找模型并直接发送到 Bambu 打印机
- 打印中让助手看摄像头帧，发现拉丝或掉件时自动暂停
- 多色模型自动匹配 AMS 料盘与耗材设置

## 场景标签

 · 领域:3D打印/工具

## 证据(README 行号)

> L8: Find a model on MakerWorld, check how it will print, slice it with your Bambu Studio presets, and send it from your 
> L16: **Built to replace Bambu Studio, not to drive it.** Nothing here needs the Studio app running: the server loads Bam
> L114: Run `preflight_print` to see the selected plate, the matched AMS tray and a filament check. `print_file` only acce

## 星数曲线

```mermaid
xychart-beta
    title "abdel-darwish-27/bambu-cloud-mcp 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 43 --> 69
    line [45, 50, 56, 59, 61, 62, 64, 65, 66, 67]
```

2026-12-18 45 → 2027-01-01 67（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9458d1f93b8e` · [字段定义](../../DATASET.md)*
