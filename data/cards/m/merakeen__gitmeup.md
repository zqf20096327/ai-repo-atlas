# merakeen/gitmeup

⭐ 21 · Python · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/merakeen/gitmeup) · [官网](https://pypi.org/project/gitmeup/) · 个人维护

**面向开发者的 CLI：用 Gemini 将 git 改动生成原子化提交命令**

gitmeup 是一个 Python CLI 工具：聚合 git diff/status 上下文（排除图片、锁文件、压缩产物以防止 token 耗尽），发送给 Gemini 生成符合 Conventional Commits 1.0.0 的分批 git add/rm/mv 与 git commit 命令。默认 dry-run 只展示命令计划，需 --apply 显式执行；从不生成 git push。提供严格路径引号处理、路径大小写自动纠正、commit 头校验、范围限定到指定文件等安全机制。支持 env 文件、环境变量与 CLI 参数三种方式配置 API key 与模型。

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

- 将改动分组为原子化语义批次并生成 Conventional Commits 命令
- 默认 dry-run 模式，--apply 才执行，从不输出 git push
- 排除图片/锁文件等高噪声内容防止 token 耗尽
- 支持按文件限定范围，校验器拒绝越界命令

## 适用场景

- 复杂改动需要拆分成多个语义化提交时减少手工整理
- 为包含空格或特殊字符的文件路径安全生成 git add 命令
- 团队要求提交信息遵循 Conventional Commits 规范

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: `gitmeup` leverages popular LLMs to organize changes into atomic, semantic batches, and generates precise `git add` 
> L9: > It is designed for strict safety: it runs in **dry-run mode by default**, never pushes to remotes, and handles com
> L74: `gitmeup` interacts with Google Gemini via `google-genai`. It needs:

## 星数曲线

```mermaid
xychart-beta
    title "merakeen/gitmeup 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b1ca2a616924` · [字段定义](../../DATASET.md)*
