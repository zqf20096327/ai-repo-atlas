# lsj5031/jf

⭐ 14 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/lsj5031/jf) · 个人维护

**通过 jina.ai Reader 将网页抓取为 Markdown 的 CLI**

Rust 编写的命令行工具：在 URL 前加 jf 即可调用 jina.ai Reader API，抓取网页并输出适合 LLM 的干净 Markdown。支持保存到文件、等待 JavaScript 渲染、批量处理文件中的多个 URL、stdin 管道输入、CSS 选择器内容提取。内置指数退避自动重试（网络瞬断、5xx、429）、错误分类区分 jina.ai 与目标站问题、URL 校验。安装方式为 cargo（crate 名为 jf-cli）、GitHub Releases 二进制或源码构建，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- URL 前加 jf 即输出 LLM-ready Markdown
- 批量模式与 Unix 管道支持
- CSS 选择器提取页面特定内容
- 指数退避重试与错误分类（网络/5xx/429 重试，4xx 不重试）

## 适用场景

- 为 LLM 应用批量抓取网页转成 Markdown 语料
- 在 shell 脚本管道中抓取并处理页面内容
- 用 CSS 选择器定向提取页面片段保存为 Markdown

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Ultra-fast CLI to fetch any webpage as clean Markdown via jina.ai Reader.**
> L130: `jf` uses the jina.ai Reader API which:
> L135: 4. Converts to clean Markdown

## 星数曲线

```mermaid
xychart-beta
    title "lsj5031/jf 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2026-12-11 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `222a2a03c762` · [字段定义](../../DATASET.md)*
