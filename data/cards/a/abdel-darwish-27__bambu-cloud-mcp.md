# abdel-darwish-27/bambu-cloud-mcp

⭐ 67 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/abdel-darwish-27/bambu-cloud-mcp) · 个人维护

**让 AI 助手在云模式下搜索、切片并打印 Bambu 打印机任务**

面向 Bambu Lab 打印机的 MCP server：在打印机保持云模式的前提下，通过 MCP 客户端（如 Claude）实现 MakerWorld/Printables 搜索下载、调用 Bambu Studio 命令行切片、悬垂检查、板材预览、相机查看、AMS 多色映射与发送打印。通过加载 Bambu Studio 自带网络插件实现云控制，无需开发者模式或提取密钥。构建需 Node.js 18+、make/g++、ffmpeg 与 Python 3（Pillow）；Linux 云模式暂停/恢复/停止需 Flatpak 版 Studio，Mac/Windows agent 默认关闭且属实验性。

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

- 打印件发送前强制 preflight 预览确认，print_file 仅接受一次性 preview_id
- 读取 AMS 料盘自动匹配耗材颜色，支持多色打印映射
- watch_print 比对前后相机帧，识别拉丝/掉件并暂停任务
- edit_model 纯 Python 实现 STL/3MF 缩放、旋转、放平与加厚底座

## 适用场景

- 在 Claude 等 MCP 客户端中用自然语言完成从找模型到打印的流程
- 打印时保留 Bambu Handy 云模式功能不被中断
- 发送打印前用相机检查热床是否清空

## 场景标签

 · 领域:3D打印/IoT 设备控制

## 证据(README 行号)

> L6: # Bambu Cloud MCP
> L16: **Built to replace Bambu Studio, not to drive it.** Nothing here needs the Studio app running: the server loads Bam
> L44: Add the server to your MCP client, replacing the path with your checkout:

## 星数曲线

```mermaid
xychart-beta
    title "abdel-darwish-27/bambu-cloud-mcp 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 69
    line [45, 50, 56, 59, 61, 62, 64, 65, 66, 67, 67]
```

2026-12-18 45 → 2027-01-02 67（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `f1cfeb038c9f` · [字段定义](../../DATASET.md)*
