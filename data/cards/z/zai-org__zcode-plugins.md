# zai-org/zcode-plugins

⭐ 173 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/zai-org/zcode-plugins) · 组织维护 · 中文 README

**ZCode 官方插件市场：浏览安装内置与社区插件**

ZCode 的官方插件市场仓库，收录官方维护与社区贡献的插件，覆盖开发工具、办公效率、金融数据、法律研究等类别。插件以 MCP 服务与 Skills 形式接入 ZCode；UI 插件（Excalidraw、九个 Craft 编辑器等）需从源码构建，发布管线用 Node.js 24+ 与 pnpm 构建并发布 ZIP。用户可在 ZCode 插件管理器中直接安装，或从源码注册本地市场测试；部分旧版金融插件已退役需手动卸载。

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

- 官方与社区插件统一收录，通过 GitHub PR 提交新插件
- 金融类别含 5 个独立数据源插件（Wind/同花顺 iFinD/天眼查/SEC 等）与 1 个领域插件（11 个 Skills）
- 九个 Craft UI 插件内嵌 Trunk/WASM 编辑器，连接 334 个上游 MCP 工具定义
- 从源码测试插件：pnpm 构建 dist/local-marketplace 后在插件市场中注册

## 适用场景

- 在 ZCode 中一站式安装 GitHub/GitLab/阿里云等 CLI 工作流插件
- 为 ZCode 接入金融或法律数据源的 MCP 服务
- 开发自己的 ZCode 插件并通过本地市场测试

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: The official plugins marketplace for ZCode, featuring plugins maintained by ZCode and contributions from the communi
> L54: The finance category contains five independent data-source plugins and one `finance` domain plugin. Data sources ex

## 星数曲线

```mermaid
xychart-beta
    title "zai-org/zcode-plugins 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 154 --> 175
    line [155, 156, 157, 159, 160, 162, 164, 165, 166, 169, 170, 171, 172, 173, 174, 172]
```

2026-11-18 155 → 2026-12-17 172（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `2afca2ad4282` · [字段定义](../../DATASET.md)*
