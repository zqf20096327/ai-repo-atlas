# serpapi/serpapi-golang

⭐ 33 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/serpapi/serpapi-golang) · [官网](https://serpapi.com) · 组织维护

**给 Go 开发者接入 SerpApi 搜索数据的官方封装库**

SerpApi 官方 Go 语言客户端，将 Google、Google Maps、Google Shopping、Baidu、Yandex、Yahoo、eBay、应用商店等多引擎的搜索结果集成进 Go 应用。库封装 Search（JSON 转 Go map）、Md（为 LLM 和 AI agent 优化的 token 高效 Markdown 输出）、Html（原始响应）三种返回格式，并提供 Location、Image 上传（供 google_lens 等引擎使用）、Search Archive、Account API 封装；全部方法带 Context 变体支持超时取消，HTTP 错误返回结构化的 *serpapi.HTTPError 以便显式处理限流与鉴权失败。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Md 接口返回为 LLM 与 AI agent 优化的 Markdown 格式（表格、链接、YAML frontmatter）
- 覆盖 Google 30 余个垂直引擎及 Amazon/Baidu/Yahoo/eBay/Walmart/Naver 等搜索 API 示例
- Image API 上传 JPG/PNG/WebP（≤500KB）供 Google Lens 等引擎使用
- 全部方法提供 Context 变体支持请求级取消与超时

## 适用场景

- 在 Go 应用中集成 Google/Baidu 等搜索引擎的结构化结果
- 为 AI agent 提供搜索工具的 token 高效数据源
- 通过 Google Lens 反向图片搜索识别图片
- 抓取电商（Amazon/eBay/Walmart）商品搜索数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Integrate search data into your Go application. This library is the official wrapper for SerpApi.
> L37: Use `Md` for a token-efficient Markdown string optimized for LLMs and AI agents:
> L102: `Md` returns the search results as markdown instead of JSON. The format is

## 星数曲线

```mermaid
xychart-beta
    title "serpapi/serpapi-golang 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-02", "2026-12-08"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-08 31 → 2026-12-08 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8e6246f10981` · [字段定义](../../DATASET.md)*
