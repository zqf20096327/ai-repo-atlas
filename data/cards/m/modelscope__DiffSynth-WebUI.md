# modelscope/DiffSynth-WebUI

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/modelscope/DiffSynth-WebUI) · 组织维护 · 中文 README

**浏览器中完成扩散模型 LoRA 微调训练的 WebUI**

基于 DiffSynth-Studio 构建的开源训练 WebUI，把图像/视频/音频生成模型的 LoRA 微调全流程搬到浏览器：数据集管理与多种导入方式、接入 OpenAI 兼容多模态模型做批量自动打标、按模型架构选择训练配方并配置 LoRA/分辨率/优化器、训练日志与损失曲线实时监控、训练完成后自动采样并可在页面下载 checkpoint。每次运行的完整配置被保存，结果可复现与重跑；训练在独立进程运行，关闭浏览器不中断。需 Node.js ≥20 构建前端，通过 git clone 与 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据集管理支持文件/文件夹/元数据/Studio 示例四种导入方式与 metadata.jsonl 维护
- 接入 OpenAI 兼容多模态模型批量生成或改写样本描述
- 训练任务实时监控：状态、启动命令、流式日志与损失曲线
- 训练结束自动用最新 checkpoint 生成采样结果供验证

## 适用场景

- 不用写命令行脚本，在浏览器里为图像/视频模型训练 LoRA
- 批量给训练数据集做自动打标或人工编辑提示词
- 训练过程中实时查看损失曲线并下载 safetensors 产物

## 场景标签

`微调` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An Open-Source Training WebUI for Diffusion Models**
> L19: Run the entire diffusion LoRA fine-tuning workflow from your browser: **no training scripts, no YAML to edit, no co
> L259: Studio provides the model implementations and the training framework, while the WebUI brings the whole training wo

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-WebUI 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-23", "2027-01-01"]
    y-axis "stars" 59 --> 69
    line [60, 61, 62, 65, 66, 68, 68]
```

2026-12-02 60 → 2027-01-01 68（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `63077ccc3371` · [字段定义](../../DATASET.md)*
