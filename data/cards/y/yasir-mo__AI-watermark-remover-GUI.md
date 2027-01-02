# yasir-mo/AI-watermark-remover-GUI

⭐ 95 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yasir-mo/AI-watermark-remover-GUI) · [官网](https://yasir-mo.github.io/AI-watermark-remover-GUI/) · 个人维护

**检测并清除文本与文件中 AI 水印及隐藏元数据的本地工具**

本地运行的研究工具，分三层处理：Layer A 以确定性方式移除不可见 Unicode 字符（零宽字符、双向控制符等）；元数据层重建 PNG/JPEG/SVG/PDF/Office 等文件结构，清除 C2PA、EXIF、XMP 与文档属性；Layer B 通过调用外部模型改写文本以干扰统计水印（KGW、SynthID-Text 等），支持改写强度与多候选筛选。提供 CLI、HTTP 服务与 Web UI，附 SKILL.md 供编码 agent 驱动。核心仅依赖 Python 3.10+ 标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层架构：不可见字符清除、元数据剥离、统计水印改写
- 核心仅用 Python 3.10+ 标准库，可选工具与 ML 后端运行时检测
- 保留功能性不可见字符（emoji 组合、波斯文/阿拉伯文正字法等）的上下文检查
- 提供 SKILL.md 让 AI 编码 agent 通过 HTTP API 驱动服务

## 适用场景

- 发布文档前清除 AI 工具留下的隐藏字符与溯源元数据
- 检查文本中是否存在零宽字符等隐形痕迹
- 通过改写文本干扰统计水印模式

## 场景标签

`网络安全` `图像视频处理` · 领域:学习与行业

## 证据(README 行号)

> L11: The core needs only the Python 3.10+ standard library. Optional tools and ML
> L174: The watermark is in the word choices, so there are no characters to remove.
> L182: Backends: `print-prompt` (the default, which calls nothing and shows you the prompt),

## 星数曲线

```mermaid
xychart-beta
    title "yasir-mo/AI-watermark-remover-GUI 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-20", "2027-01-02"]
    y-axis "stars" 93 --> 96
    line [94, 95, 95]
```

2026-12-03 94 → 2027-01-02 95（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d7dcb957027e` · [字段定义](../../DATASET.md)*
