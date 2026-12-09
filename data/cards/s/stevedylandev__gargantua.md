# stevedylandev/gargantua

⭐ 3 · Go · GPL-3.0 · 推送 2026-11-17 · [GitHub](https://github.com/stevedylandev/gargantua) · 个人维护

**用 Go 编写的爬虫蜜罐迷宫：拖住并困住违规 LLM 爬虫**

约 400 行 Go 实现的爬虫陷阱服务器：网站在页面中放置隐藏链接并配合 robots.txt 诱导不遵守规则的爬虫，将其永久重定向到本服务，服务器以慢速滴流方式写出 Markov 链生成的无意义文本和无限相对链接，长时间占用爬虫连接。支持环境变量配置延迟、数据块大小、端口与日志格式，提供 systemd/OpenRC 服务文件，文件描述符上限决定可困住的爬虫数量。GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 慢速滴流（slow drip）输出延长爬虫停留时间
- 隐藏链接 + robots.txt 组合诱导违规爬虫入陷阱
- goroutine 承载连接，单个静态二进制部署
- 提供 systemd 与 OpenRC 服务文件及 Docker 部署

## 适用场景

- 为自己的网站部署陷阱消耗违规 LLM 爬虫的资源
- 在 robots.txt 中排除陷阱路径以保护合规爬虫
- 以守护进程方式长期运行反爬蜜罐服务

## 场景标签

 · 领域:网络安全/反爬虫工具

## 证据(README 行号)

> L7: A simple scraper tar pit and maze written in ~400 lines of Go.
> L93: LLM scrapers love to eat content, so this gives them something to feed on. Heavily inspired by Nepenthes, this seve
> L113: We may not have a chance to stand again the onslaught of big AI, but it's fun to try.

## 星数曲线

```mermaid
xychart-beta
    title "stevedylandev/gargantua 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d0090e68544c` · [字段定义](../../DATASET.md)*
