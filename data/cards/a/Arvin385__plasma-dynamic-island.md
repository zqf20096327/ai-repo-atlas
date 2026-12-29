# Arvin385/plasma-dynamic-island

⭐ 13 · QML · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Arvin385/plasma-dynamic-island) · 个人维护

**KDE Plasma 6 面板的灵动岛式状态组件，可显示本地 LLM 等活动**

面向 KDE Plasma 6 / Wayland 的面板组件，以胶囊形式显示当前活动，悬停展开 System、Media、Local LLM、Packages 四张卡片，点击可跳转到对应窗口。由 QML 界面与后台 Bash 采集脚本构成，脚本以约 3 次/秒的频率写缓存 JSON 供组件读取。依赖 Plasma 6、kpackagetool6 与 python3；playerctl、nvidia-smi、LM Studio/Ollama 等为可选依赖，分别解锁对应卡片。另有默认关闭的 Ambient Intelligence 功能，可配置 OpenAI 兼容 API 端点进行自动检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬停展开 System / Media / Local LLM / Packages 四卡片，点击可聚焦对应窗口
- 后台 Bash 采集脚本约 3 次/秒写缓存 JSON 驱动 QML 界面
- 可选显示本地 LLM 模型名与生成速度（LM Studio 或 Ollama）
- Ambient Intelligence 支持自定义 OpenAI 兼容 API 端点，默认关闭

## 适用场景

- 在 Plasma 面板一眼查看包安装进度、媒体播放与系统负载
- 本地跑 LLM 时在面板显示模型状态与 tokens/sec
- 点击卡片直接跳到 htop、播放器或 LLM 运行器

## 场景标签

 · 领域:桌面工具/系统监控

## 证据(README 行号)

> L3: A Dynamic Island for the **KDE Plasma 6** panel. One small widget sits in your bar and shows whatever is happening r
> L35: Hover and it expands into four cards — **System**, **Media**, **Local LLM**, **Packages** — always all four, so you
> L87: |LM Studio / Ollama|The Local LLM card|

## 星数曲线

```mermaid
xychart-beta
    title "Arvin385/plasma-dynamic-island 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8a1e0e668936` · [字段定义](../../DATASET.md)*
