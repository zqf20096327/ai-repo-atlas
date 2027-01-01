# sudolulo/winnow

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/sudolulo/winnow) · [官网](https://github.com/sudolulo/winnow/wiki) · 个人维护

**从 Immich 相库自动挑选照片，作为 Frigate 人脸识别训练数据**

winnow 是一个自托管的 Docker 化流水线工具：读取用户 Immich 相库，用 InsightFace Buffalo_L 嵌入按多样性选照片，上传为 Frigate 人脸识别的训练数据。通过 JSON 文件跨运行持久化已上传/已拒绝的资源 ID，只操作自己上传的文件，不触碰手动整理的图片。面向同时运行 Immich 与 Frigate 的自托管家庭用户，定位为手动训练的补充而非替代。README 明确标注处于早期开发状态，删除类功能未经过大规模验证，建议保留备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 AI 嵌入的多样性选图策略（adaptive/standard/broad）
- 只操作自身上传的文件，手动整理的数据不受质量替换/清理影响
- 提供 NVIDIA CUDA、AMD ROCm、Intel OpenVINO 与纯 CPU 四种镜像变体
- 支持 CRON 定时调度、容器健康检查与协作式停止

## 适用场景

- 为 Frigate 中出现频率不足以手动训练的人脸补充样本
- 从家庭 Immich 相库自动筛选高质量多样化人脸照片
- 在可信内网中以定时任务方式无人值守运行选图上传

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: `winnow` pulls photos from your Immich library, selects the most diverse and highest-quality subset using AI embedd
> L14: The best Frigate training data is images you curate manually — photos taken specifically for recognition, in contro

## 星数曲线

```mermaid
xychart-beta
    title "sudolulo/winnow 星数(近 3 点)"
    x-axis ["2026-11-16", "2026-11-19", "2027-01-01"]
    y-axis "stars" 14 --> 18
    line [15, 17, 17]
```

2026-11-16 15 → 2027-01-01 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `4d5a8c72766a` · [字段定义](../../DATASET.md)*
