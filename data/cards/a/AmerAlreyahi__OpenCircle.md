# AmerAlreyahi/OpenCircle

⭐ 84 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AmerAlreyahi/OpenCircle) · [官网](https://ameralreyahi.com/projects/opencircle) · 个人维护

**给 Windows/Linux 用户的圈选搜索、整屏翻译与 AI 问答桌面工具**

用 Rust 与 iced 编写的原生桌面工具，提供圈选搜索（跳转 Google Lens）、OCR 取词复制、整屏原地翻译（离线模型、51 个直接语言对、面向游戏场景）、Ask AI 问答、截图标注、录屏与步骤导出（GIF/MP4/WebM）。无需账号，默认不上传数据；Ask AI 默认走浏览器内 Google AI Mode，也可填自己的 API key 使用十余家服务。提供 Store、安装包与 AppImage 等分发方式，支持 Windows 10/11 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 圈选屏幕任意区域后可选搜索、复制、翻译、问 AI 或截图
- 整屏原地翻译，一次性下载模型后离线运行，含游戏词汇表机制
- Ask AI 支持自填 key 接入 OpenRouter、Ollama、LM Studio 等多个后端
- 原生 Rust 实现，无内嵌浏览器引擎，密钥存于系统 keyring

## 适用场景

- 玩外文游戏时把整屏文字原地替换成母语
- 从视频、图片、PDF 里圈选并复制文字
- 圈选屏幕内容直接向 AI 提问
- 截图标注并导出为图文教程或 GIF/MP4

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Circle to Search for Windows and Linux. Free and open source.
> L48: **Ask AI** (`Ctrl+Shift+E`)
> L49: - No key needed: Google AI Mode in your browser. Or chat in OpenCircle with your own key (OpenRouter, OpenAI, Anthr

## 星数曲线

```mermaid
xychart-beta
    title "AmerAlreyahi/OpenCircle 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 60 --> 86
    line [62, 64, 65, 66, 68, 69, 77, 79, 80, 82, 83, 84, 84]
```

2026-11-28 62 → 2026-12-27 84（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e20c1e48f574` · [字段定义](../../DATASET.md)*
