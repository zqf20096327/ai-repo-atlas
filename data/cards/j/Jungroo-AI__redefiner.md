# Jungroo-AI/redefiner

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Jungroo-AI/redefiner) · [官网](https://jungroo.com/redefiner/) · 组织维护

**0.8B 实体抽取小模型：CPU 本地按自定义规则抽取实体**

ReDefiNER 是一个 0.8B 参数的开放权重模型（0.77 GB int8 文件），通过用户编写的英文规则书定义实体类型，在文本中定位并标注精确字符跨度，非生成式、不产出新文本。提供 extract 与 label 两种模式、置信度阈值与 none_bias 调节，接口为 Python Tagger 与本地 HTTP 服务器。仅支持英文，跨度默认上限 16 tokens；CPU 可运行，NVIDIA GPU 为可选加速路径。Apache-2.0，下载后可离线使用，权重与 arXiv 论文均已发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过编辑纯英文规则书改变抽取行为，无需重训
- 非生成式：返回精确字符跨度、类型与置信度
- CPU 即可运行，下载后离线工作，Apache-2.0 商用可用
- 提供 Python API（Tagger.extract/label）与本地 HTTP 服务

## 适用场景

- 银行、医院、政府等数据不能外发的团队本地做实体抽取
- PII 检测与文本匿名化处理
- 为工单/评论按业务自定义类型做信息抽取

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Pull out the entities you define, using a plain-English rulebook, on your own CPU.**
> L5: An open-source 0.8B model that pulls entities and details out of text by following written guidelines (a plain-Engli
> L61: |Interfaces|Python (`Tagger.extract`, `Tagger.label`) and a local HTTP server (`redefiner serve`)|

## 星数曲线

```mermaid
xychart-beta
    title "Jungroo-AI/redefiner 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-30"]
    y-axis "stars" 9 --> 17
    line [10, 12, 13, 15, 16, 16]
```

2026-12-01 10 → 2026-12-30 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `532b799ae622` · [字段定义](../../DATASET.md)*
