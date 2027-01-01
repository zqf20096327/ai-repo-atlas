# huggingface/doc-builder

⭐ 147 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/huggingface/doc-builder) · 组织维护

**Hugging Face 仓库文档构建工具：MDX/HTML 生成与预览**

Hugging Face 用于构建其各仓库文档的 Python 包，命令行提供 preview 预览与 build 构建两个核心命令，输出 MDX 与可选 HTML（需 Node 14+）。机制包括：版本号自动推断与 --version 覆盖、页面级 HTML 缓存、通过 mock 依赖跳过 torch 等重型依赖的轻量安装、notebook 转换、runnable 代码块标记与 pytest 集成测试、docstring/mdx 格式化及 pre-commit hook。构建时同步生成 Markdown 版页面与 llms.txt 系列订阅文件供 agent 读取。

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

- preview/build 命令行，生成 MDX 与 HTML 文档
- mock 重型依赖的轻量安装路径（light-install），无需装 torch 即可构建
- 构建同时输出页面 Markdown 版与 llms.txt/llms-full.txt 供 agent 获取
- doc-builder style 格式化与 pre-commit hook 集成

## 适用场景

- 为 Python 库构建并本地预览文档站点
- 在 CI 中只装轻量依赖完成大型库的文档构建
- 将文档教程转换为 Colab notebook
- 为 agent 提供按节切分的 llms.txt 文档订阅

## 场景标签

 · 领域:开发者工具/文档工程

## 证据(README 行号)

> L3: This is the package we use to build the documentation of our Hugging Face repos.
> L43: doc-builder build {package_name} {path_to_docs} --build_dir {build_dir}
> L177: With `--html`, every page also gets a Markdown version (`<page>.md`), served by huggingface.co for "Copy page", fo

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/doc-builder 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 146 --> 148
    line [147, 147]
```

2026-12-02 147 → 2027-01-01 147（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9be068e87146` · [字段定义](../../DATASET.md)*
