# palewire/storysniffer

⭐ 41 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/palewire/storysniffer) · [官网](https://palewi.re/docs/storysniffer/) · 个人维护

**给数据记者判断 URL 是否为新闻报道的 Python 分类库**

提供 storysniffer Python 包：输入一个 URL，用训练好的分类器估计该页面是否包含新闻报道。包发布在 PyPI，文档在 palewi.re，测试通过 GitHub Actions 运行；社区在 Hugging Face 镜像了拟合后分类器的 ONNX 导出与 PHP 推理示例。README 仅含链接清单，未展开安装命令、使用示例与训练数据细节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入 URL 输出是否为新闻故事的估计结果
- 提供 ONNX 导出的分类器与 PHP 推理示例（社区镜像）
- PyPI 打包发布并配备自动化测试

## 适用场景

- 新闻抓取流程中筛选新闻故事链接
- 数据新闻项目中批量判断候选 URL 类型

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: * Packaging: pypi.python.org/pypi/storysniffer
> L7: * A community mirror on Hugging Face includes ONNX exports of the fitted classifiers and a PHP inference example.

## 星数曲线

```mermaid
xychart-beta
    title "palewire/storysniffer 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-02"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-03 40 → 2027-01-02 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `b627d48efecc` · [字段定义](../../DATASET.md)*
