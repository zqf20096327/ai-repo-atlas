# abdel-darwish-27/bambu-cloud-mcp

⭐ 59 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/abdel-darwish-27/bambu-cloud-mcp) · 个人维护

**让 AI 助手在云模式下搜索、切片并打印 Bambu 打印机的 MCP server**

面向 Bambu Lab 3D 打印机用户的 MCP server，接入助手的对话流程：在 MakerWorld 搜索/下载模型、用本地 Bambu Studio 预设切片、生成悬空与盘面预览、经 preflight 校验 AMS 料盘匹配后发送打印，并提供状态、暂停/恢复/停止、相机快照与热床检查等工具。打印机保持云模式，Bambu Handy 可继续使用；打印前强制经过切片预览与 preview_id 校验。需本地安装 Bambu Studio、Node.js 18+ 等依赖，从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MakerWorld 搜索/下载 + 本地 Bambu Studio 预设切片 + 盘面预览的完整打印链路
- preflight_print 校验 AMS 料盘材质与颜色，print_file 仅接受 10 分钟内一次性 preview_id
- 云模式下直接读取相机实时帧（libBambuSource 路径），Handy 与云连接不受影响
- 读取全部 AMS 托盘的材质、颜色与余量，支持最多 4 个 AMS、16 托盘多色打印

## 适用场景

- 在助手里从 MakerWorld 找模型并直接切片发送到 Bambu 打印机
- 打印前让 AI 检查料盘匹配、悬空方向与热床是否清空
- 多色打印时让助手生成 AMS 料盘映射
- 远程查看打印进度与腔体相机画面而不退出云模式

## 场景标签

 · 领域:3D 打印/硬件控制

## 证据(README 行号)

> L8: Find a model on MakerWorld, check how it will print, slice it with your Bambu Studio presets, and send it from your 
> L28: Add the server to your MCP client, replacing the path with your checkout:
> L89: |Slicing and printing|`slice_for_print`, `preview_plate`, `preflight_print`, `print_file`; `start_print` and `start

## 星数曲线

```mermaid
xychart-beta
    title "abdel-darwish-27/bambu-cloud-mcp 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 44 --> 60
    line [45, 50, 56, 59]
```

2026-12-18 45 → 2026-12-21 59（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6d69dfbb353f` · [字段定义](../../DATASET.md)*
