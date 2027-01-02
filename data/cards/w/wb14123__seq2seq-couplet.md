# wb14123/seq2seq-couplet

⭐ 5,469 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/wb14123/seq2seq-couplet) · [官网](https://ai.binwang.me/couplet) · 个人维护 · 中文 README

**用 seq2seq 深度学习模型生成对联的模型与演示项目**

基于 TensorFlow 实现的 seq2seq 模型项目，用于根据上联生成下联。提供训练脚本 couplet.py（可配置数据位置与超参，经 TensorBoard 查看训练损失与 bleu 分数，支持断点续训）与 server.py 启动 Web 服务运行已训练模型，也提供 Dockerfile 构建 Docker 镜像部署。需要自行下载数据集，作者在 Nvidia GTX-1080 GPU 上训练约 4 天。在线演示位于 ai.binwang.me/couplet。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- seq2seq 模型根据上联生成下联
- 提供训练脚本，TensorBoard 查看训练损失与 bleu 分数，支持 restore_model 续训
- server.py 启动 Web 服务运行已训练模型
- 提供 Dockerfile 可构建 Docker 镜像部署

## 适用场景

- 训练自己的 seq2seq 对对联模型
- 部署在线对对联演示服务
- 作为 seq2seq 学习与实验的示例项目

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L1: This is a project use seq2seq model to play couplets (对对联)。 This project is written with Tensorflow. You can try the
> L29: Open `server.py` and config the `vocab_file` and `model_dir` params. Then run `python server.py` will start a web s

## 星数曲线

```mermaid
xychart-beta
    title "wb14123/seq2seq-couplet 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5468 --> 5475
    line [5473, 5474, 5473, 5474, 5473, 5472, 5473, 5471, 5470, 5469, 5469]
```

2026-12-03 5,473 → 2027-01-02 5,469（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `55ddd8f55730` · [字段定义](../../DATASET.md)*
