# PageWatt/pagewatt

⭐ 3 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PageWatt/pagewatt) · [官网](https://pagewatt.com) · 组织维护

**让浏览器用户自愿出借 GPU 运行 AI 任务的开放协议**

PageWatt 是一个开放协议与配套软件，在征得访客同意后，将小型 AI 任务（搜索索引、转录、图像描述与标签）分发到网站访客的浏览器 GPU 上执行，替代广告模式；闲置算力可用于其他站点或出售给买方。任务为声明式（仅引用经审核的运行时与按哈希固定的模型文件，不含代码），在沙箱 Web Worker 中运行，并提供 open/private fleet/fragmented/encrypted 四级隐私。代码开源（Apache 2.0），托管平台按 1% 任务份额收费，桌面 worker 提供 Windows 与 Linux 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 访客同意机制：计量器可暂停/停止，标签页隐藏即停止，默认排除手机
- 四级隐私等级：open、private fleet、fragmented、homomorphic encryption
- 声明式任务运行于沙箱 Web Worker，运行时需经审核
- monorepo 含浏览器库、Python/JS SDK、Cloudflare Workers 平台、桌面 worker 与 WordPress/MediaWiki 集成

## 适用场景

- 网站访客以出借 GPU 算力替代观看广告
- 机构在自己的设备集群（private fleet）上运行 AI 任务
- 买方采购浏览器端算力处理嵌入、转录等任务

## 场景标签

 · 领域:分布式计算/浏览器端 AI 基础设施

## 证据(README 行号)

> L11: PageWatt is an open protocol and software for running small AI jobs in web browsers with the consent of
> L30: 3. **Declarative jobs.** A job names an approved runtime and model files identified by their hashes, and
> L49: |`apps/platform`|Cloudflare Workers API, Durable Objects (site queues, market), D1|

## 星数曲线

```mermaid
xychart-beta
    title "PageWatt/pagewatt 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `42454134fe19` · [字段定义](../../DATASET.md)*
