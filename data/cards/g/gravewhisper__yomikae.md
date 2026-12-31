# gravewhisper/yomikae

⭐ 13 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gravewhisper/yomikae) · 个人维护

**给日漫读者的浏览器内原位漫画翻译管线**

Chrome MV3 扩展+本地 Python 服务器：读取页面图片，经 comic-text-detector 定位文本、YOLO 分割气泡、manga-ocr 读取日文、LLM 翻译、LaMa 修复涂销原文并在气泡内排入英文。翻译器可选本地 LLM（LM Studio/OpenAI 兼容端点）、Claude 订阅或经 Codex 的 ChatGPT 账号；图片处理始终在本机进行。仅测试 Linux，含 pixiv/X 适配器、磁盘缓存、气泡级重译与错误上报。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OCR→检测→分割→修复→排字的完整本地漫画翻译管线
- 三种翻译后端可选：本地 LLM、Claude 订阅、经 Codex 的 ChatGPT
- 气泡级 Retranslate、人物表（cast sheet）与页面错误上报
- 内置 pixiv 与 X 适配器，其余站点点击翻译模式

## 适用场景

- 在浏览器里阅读原始日文漫画时获得英文替换页
- 用本地 GPU 翻译以保证页面图片不出本机
- 为其他站点编写适配器接入翻译管线

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L11: Yomikae translates raw Japanese manga into English while you read it in Chrome. A browser extension sends each page
> L196: 1. comic-text-detector finds the text blocks and a mask of the lettering.

## 星数曲线

```mermaid
xychart-beta
    title "gravewhisper/yomikae 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2182868efe00` · [字段定义](../../DATASET.md)*
