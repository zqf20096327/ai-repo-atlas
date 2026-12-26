# fjdaj0419/snaptranslate-releases

⭐ 3 · 推送 2026-12-21 · [GitHub](https://github.com/fjdaj0419/snaptranslate-releases) · [官网](https://fjdaj0419.github.io/snaptranslate-releases/) · 个人维护 · 中文 README

**Apple Silicon Mac 的截屏翻译工具，离线与 AI 双引擎本机处理**

面向 Apple Silicon Mac（macOS 15+）的截屏翻译桌面应用：框选屏幕区域后通过 Vision OCR 识别并翻译，短句走 Apple 系统离线翻译，长文可切换至本机 Ollama/MLX 或自定义云端 AI，支持通用、学术、代码、口语等风格。对公式、表格、双栏 PDF 提供视觉识别直译，附液态玻璃浮窗、悬浮查词与双语定位。隐私上截屏与 OCR 默认本机处理，API Key 存钥匙串，外发数据需逐次确认。仓库为 DMG 版本发布与反馈通道，不含源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 离线（Apple 翻译）与 AI（本机 Ollama/MLX 或云端）双引擎自动切换
- 截屏与 Vision OCR 默认本机处理，外发数据前弹窗确认
- API Key 存 macOS 钥匙串，SHA-256 校验安装包
- 历史记录本机存储（上限 300 条），支持逐条删除与一键清空

## 适用场景

- 阅读含公式、表格或双栏排版的 PDF 外文资料时框选即译
- 在无网络或注重隐私的环境下离线翻译屏幕文字
- 接入本机 Ollama/MLX 对长文和专业语境做定制风格翻译

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L9:  面向 Apple Silicon Mac 的液态玻璃截屏翻译工具 · 离线与 AI 双引擎 · 隐私本机优先
> L25:  短句由 Apple 离线翻译 本机秒出；长文与专业语境可无缝切换至本机 Ollama / MLX 或自定义云端流式 AI，支持通用、学术、代码、口语多风格。
> L31:  截屏与 Vision OCR 默认本机处理，不录制系统音频；API Key 存 macOS 钥匙串 （改址自动隔离旧密钥）；向任何非回环地址外发前均需明确确认。

## 星数曲线

```mermaid
xychart-beta
    title "fjdaj0419/snaptranslate-releases 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d45f61b72974` · [字段定义](../../DATASET.md)*
