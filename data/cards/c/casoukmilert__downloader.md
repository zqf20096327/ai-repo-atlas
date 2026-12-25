# casoukmilert/downloader

⭐ 59 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/casoukmilert/downloader) · [官网](https://casoukmilert.github.io/downloader/) · 个人维护

**为视频下载规划 URL→格式→文件名并生成 yt-dlp 风格命令的工具集**

一个 Python 命令行工具集，提供三方面功能：URL 到格式与清晰度的规划、文件名清洗、yt-dlp 风格命令行生成，并附带一个可追踪的队列规划器（README 称 live queue planner with real engine stats）。FAQ 明确说明本工具不执行下载，只做规划与命令生成；声明仅供教育与信息用途。安装方式为 git clone 源码后 pip install 依赖。样例输出展示了对多个下载引擎的评分数字，其计算方式 README 未说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- URL → 格式与清晰度规划器
- 文件名清洗（sanitizer）
- yt-dlp 风格命令行生成
- 可追踪的下载队列规划

## 适用场景

- 生成规范化的视频下载命令
- 批量清洗和规整下载文件名
- 规划下载队列并比较引擎评分

## 场景标签

 · 领域:工具/下载命令生成

## 证据(README 行号)

> L9:  Downloader toolkit: plan downloads (URL → format → filename), generate yt-dlp style command lines and track a queue
> L39: **Does this download anything?** — No — it plans and generates commands.

## 星数曲线

```mermaid
xychart-beta
    title "casoukmilert/downloader 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 63
    line [10, 59, 59]
```

2026-12-21 10 → 2026-12-25 59（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `98053c8d6e9d` · [字段定义](../../DATASET.md)*
