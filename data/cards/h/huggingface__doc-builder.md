# huggingface/doc-builder

⭐ 147 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/huggingface/doc-builder) · 组织维护

**Hugging Face 文档站构建工具：将 markdown/MDX 构建为文档页面**

Hugging Face 用于构建其各仓库文档的 Python 包。提供 preview 本地预览、build 生成 MDX/HTML（HTML 需 Node ≥14）、--version 版本指定、页面级 HTML 构建缓存（hf://bucket 存储）。通过 mock 重量级依赖（如 torch、deepspeed）使文档构建无需安装被文档库的完整依赖树，配 light-install 子命令与 mock_deps 注册表。还支持教程转 notebook、runnable 代码块测试（DocIntegrationTest）、docstring/代码示例样式化（style 子命令与 pre-commit 钩子），以及 --html 时生成每页 Markdown 版本与 llms.txt 系列文件供 agent 读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- preview/build CLI：本地预览与生成 MDX/HTML 文档
- mock 重量级依赖机制，无 torch 等也可构建文档（附 light-install 子命令）
- --html 页面级缓存，仅重建内容变化的页面
- 生成每页 Markdown 版本与 llms.txt/llms-full.txt 供 agent 获取

## 适用场景

- 为 Python 库构建和预览文档站点
- 不安装 torch 等重型依赖即可构建 transformers/accelerate 类库的文档
- 在 CI 中用 DocIntegrationTest 执行文档中的 runnable 代码块
- 为文档站生成 llms.txt 供 agent 按限额获取

## 场景标签

 · 领域:开发者工具/文档构建

## 证据(README 行号)

> L3: This is the package we use to build the documentation of our Hugging Face repos.
> L177: With `--html`, every page also gets a Markdown version (`<page>.md`), served by huggingface.co for "Copy page", fo
> L187: - It splits a section longer than the limit into `llms-full/<section>-<n>.txt` files that each fit. A page longer 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/doc-builder 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-12-18"]
    y-axis "stars" 144 --> 148
    line [145, 146, 147, 147]
```

2026-11-19 145 → 2026-12-18 147（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `12f476094e00` · [字段定义](../../DATASET.md)*
