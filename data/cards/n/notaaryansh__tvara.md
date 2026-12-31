# notaaryansh/tvara

⭐ 17 · Swift · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/notaaryansh/tvara) · [官网](https://trytvara.com) · 个人维护

**macOS 本地优先的 ⌘K 启动器，支持内容级照片搜索**

面向 macOS 用户的启动器：按 ⌘K 唤起，可检索 iMessage/WhatsApp/Discord 消息、应用文件、邮件备忘、按图片内容搜索照片、剪贴板与浏览器历史，并提供窗口吸附与系统动作。本地运行、无账号无统计；自然语言查询仅在用户自填 OpenAI API key 时联网调用；自托管构建脚本下载 CLIP 模型。需 macOS 14+ 与 Apple Silicon，以 .dmg 安装包分发，源码 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按图片内容搜索本地照片（自托管 CLIP 模型）
- 检索 iMessage/WhatsApp/Discord 等多来源本地数据
- 窗口吸附与 sleep/restart 等系统动作
- 无账号无统计，全部本地运行

## 适用场景

- 用 ⌘K 快速检索消息、文件与应用
- 按内容关键词找照片
- 键盘流操作窗口分屏与系统控制

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: A launcher for Mac. Press `⌘K`, type, press `↩`.
> L62: - OpenAI, for natural-language queries, only if you add your own API key.
> L68: scripts/fetch-clip-models.sh

## 星数曲线

```mermaid
xychart-beta
    title "notaaryansh/tvara 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `af1d3cbc4672` · [字段定义](../../DATASET.md)*
