# hwdsl2/parsecrate

⭐ 16 · Jupyter Notebook · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/hwdsl2/parsecrate) · [官网](https://parsecrate.com) · 个人维护 · 中文 README

**自托管的文档处理 API：将 PDF/DOCX 等转为 Markdown/JSON**

基于 Docling 与 docling-serve 构建的 Docker 化文档转换服务，部署在用户自己的服务器上。将 PDF、DOCX、PPTX、XLSX、HTML、LaTeX 等格式转换为结构化 Markdown、JSON 或 HTML，提供同步/异步转换、RAG 分块端点、可选 Web UI 与 API key 认证。模型预置在镜像内，支持离线与气隙部署。CPU 运行最低约 2 GB 内存；GPU 加速需 NVIDIA 驱动 575.57.08+（Linux）及 Container Toolkit，:cuda 镜像仅支持 linux/amd64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 PDF/DOCX/PPTX/XLSX/HTML/LaTeX 等转 Markdown/JSON/HTML，含 OCR 与表格结构识别
- 同步与异步转换端点，RAG 分层/混合分块端点
- 模型预置于镜像内，DOCLING_LOCAL_ONLY 支持离线/气隙运行
- API key 认证与 _FILE 密钥文件加载、轮换机制

## 适用场景

- 在私有服务器上批量将文档转为供 RAG 使用的 Markdown/JSON
- 内网或气隙环境下做本地文档 OCR 与结构化解析
- 为 RAG 应用生成分层/混合分块

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L9: ParseCrate is a self-hosted document processing API powered by Docling and docling-serve. Convert PDF, DOCX, PPTX, X
> L17: - **Layout, OCR, and tables:** powered by IBM Docling for high-accuracy layout analysis, OCR, and table structure r
> L19: - **RAG chunking:** hierarchical and hybrid chunking endpoints for RAG applications.

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/parsecrate 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-31"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-02 14 → 2026-12-31 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `794b1735ed2e` · [字段定义](../../DATASET.md)*
