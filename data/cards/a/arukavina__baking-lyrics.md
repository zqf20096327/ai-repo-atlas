# arukavina/baking-lyrics

⭐ 14 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/arukavina/baking-lyrics) · 个人维护

**面向创作者的 LSTM 歌词与标题自动生成 API 服务**

基于词级 LSTM 语言模型（PyTorch 训练、ONNX 导出、onnxruntime 推理）的歌词与标题自动生成项目，Flask API 提供 Swagger 界面，通过 artist/genre 条件嵌入复现特定歌手风格。数据存于 5 张 DynamoDB 表，支持 moto 本地模拟或真实 AWS；带每客户端生成与分享限流、分页列表、Wikipedia 艺术家页面匹配。需 uv 安装依赖、获取或自行训练模型包；无 --extra ml 时生成端点返回 503。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词级 LSTM 模型（约 25M 参数，100MB ONNX），按歌手/流派条件生成
- 训练用 PyTorch，推理用 onnxruntime，模型与 API 镜像分离
- DynamoDB 五表存储，支持 moto 本地开发免 AWS 账号
- 内置生成/分享每客户端限流与分页 API

## 适用场景

- 输入喜欢的歌手名生成该风格风格的歌词与标题
- 部署一个带限流与分享功能的歌词生成 API
- 用自有歌词 CSV 训练并导出模型包

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L20: Baking-Lyrics works based on a group of Machine and Deep learning models that generates music lyrics and titles aut
> L146: Lyrics and titles come from one conditional word level LSTM language model, trained in PyTorch and served with onn
> L28: Baking lyrics is an automatic generator of lyrics based on a natural language model that is trained using the large

## 星数曲线

```mermaid
xychart-beta
    title "arukavina/baking-lyrics 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `edfbdffeb2fe` · [字段定义](../../DATASET.md)*
