# AmerAlreyahi/OpenCircle

⭐ 82 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/AmerAlreyahi/OpenCircle) · [官网](https://ameralreyahi.com/projects/opencircle) · 个人维护

**Windows/Linux 圈选搜索与整屏翻译的桌面工具**

用 Rust（iced UI）编写的屏幕圈选工具：圈选屏幕任意区域后可浏览器搜索、复制文字、翻译或向 AI 提问；支持整屏原位翻译（一次性下载模型后离线运行、51 个语言直接对）、截图标注、长截图拼接、录屏与步骤导出为 GIF/MP4/WebM。默认路径无需账号与 API key，密钥存于系统 keyring，无遥测。提供 Windows 安装包与 Linux AppImage/deb/rpm，macOS 列为后续计划。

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

- 圈选任意屏幕区域后选择搜索/复制/翻译/问 AI/截图
- 整屏原位离线翻译，含按游戏维护的术语表
- Ask AI 支持自带 key 接入 11 家服务或无 key 的浏览器 Google AI Mode
- 原生 Rust 单程序，无内嵌浏览器引擎，签名自动更新

## 适用场景

- 玩外文游戏时整屏原位翻译 UI 文本
- 从图片、视频、PDF 中圈选并复制文字
- 圈选屏幕内容直接向 AI 提问
- 截图标注并导出操作步骤指南

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Circle to Search for Windows and Linux. Free and open source.
> L46: **Ask AI** (`Ctrl+Shift+E`)
> L51: **Snip** (`Alt+A`)

## 星数曲线

```mermaid
xychart-beta
    title "AmerAlreyahi/OpenCircle 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 58 --> 84
    line [60, 62, 64, 65, 66, 68, 69, 77, 79, 80, 82, 82]
```

2026-11-19 60 → 2026-12-18 82（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cccf85d080e3` · [字段定义](../../DATASET.md)*
