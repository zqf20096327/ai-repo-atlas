# justjavac/glitch-token

⭐ 24 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/justjavac/glitch-token) · [官网](https://glitch-token.denohub.com) · 个人维护 · 中文 README

**LLM 故障 token 编目站：166 条异常 token 附复现链接**

收录 166 个已公开记录的 glitch token，覆盖 22-23 个模型系列（GPT-2/3/4、Llama、Qwen、Gemma 等），按模型聚合浏览，支持关键词搜索并按欠训练验证/不可说/多义性/指纹四类行为筛选。每条附异常表现、来源与复现链接；提供指纹 token 鉴别中转 API 的验证指南。数据经 /tokens.json、/llms.txt 等端点开放，无需 API key；站点为 Next.js 构建，代码 MIT 许可，接受 issue 贡献新条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 166 个故障 token、22 个模型系列的编目
- 每条附异常表现、来源与在线复现链接
- 四类行为筛选与关键词搜索
- 无需 API key 的 JSON/llms.txt 程序化访问

## 适用场景

- 查某个 token 是否属于已记录的故障 token
- 用指纹 token 验证中转 API 是否掺水
- 程序化拉取故障 token 数据做研究

## 场景标签

`模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L3: > 大模型故障 token（glitch token）资料库：**166 个**已公开记录的异常 token，覆盖 **22 个模型系列**，每条附具体异常表现、来源与复现链接。
> L25: - **166 个故障 token**：支持关键词搜索，可按模型、按行为类型筛选（欠训练验证 / 不可说 / 多义性 / 指纹）
> L36: |`/tokens.json`|全量双语目录（JSON）|

## 星数曲线

```mermaid
xychart-beta
    title "justjavac/glitch-token 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 25
    line [17, 18, 19, 21, 22, 21, 22, 24, 24]
```

2026-11-27 17 → 2026-12-26 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fba03cd2514c` · [字段定义](../../DATASET.md)*
