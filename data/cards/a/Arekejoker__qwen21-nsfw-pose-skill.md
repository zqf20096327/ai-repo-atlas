# Arekejoker/qwen21-nsfw-pose-skill

⭐ 5,425 · JavaScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Arekejoker/qwen21-nsfw-pose-skill) · [官网](https://ai-pose-gallery.anhao.app/) · 个人维护 · 中文 README

**Qwen-Image 2.1 NSFW/姿势出图配方：agent 技能+姿势库**

以 agent 技能形式打包的 ComfyUI 出图配方：包含作者级提示词结构、NSFW LoRA 配置、136 个 VNCCS 3D 骨骼姿势库、288 组在线姿势参考图目录与 12 库角色参考（5,703 条，图片按需下载）。提供四条路线：文字出图、已有角色换姿势、脚本姿势迁移、VNCCS PoseStudio 精确 3D 姿势控制。附 doctor.py 自检脚本与 install/setup.md 安装指南。底模文件约 16GB，需 NVIDIA 12GB 以上显存或 Apple Silicon 统一内存；三方素材与代码采用不同授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 136 个 VNCCS 3D 骨骼姿势 + 288 组/1,439 张在线姿势参考，按需下载
- 统一 CLI（qpose）支持 --json，agent 可直接调用
- 四条路线：T2I、Edit 保角色换姿势、脚本姿势迁移、3D 人偶精确姿势
- doctor.py 自检 ComfyUI 连通性、模型/LoRA/节点完整性

## 适用场景

- 在本地 ComfyUI 复现作者的 NSFW/姿势出图效果
- 给已有角色图换姿势同时保留脸与服装
- 通过 Claude Code/Cursor 等 agent 按配方自动出图
- 按多角度姿势参考与角色素材库检索构图素材

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Qwen-Image 2.1 本地 NSFW / 姿势出图完整配方** — 作者级提示词结构 + NSFW LoRA + 136 个 VNCCS 3D 骨骼姿势 + 288 组 / 1,439 张在线姿势参考 + 12 库角色参
> L11: - 适用：Claude Code / Codex / Cursor / OpenClaw（agent 技能）+ 人类手动使用
> L92: - **统一 CLI（`qpose`）**：`python3 qpose.py capabilities --json` 列出全部命令；`pose` / `gallery` / `ref` / `generate` 全部支持 `-

## 星数曲线

```mermaid
xychart-beta
    title "Arekejoker/qwen21-nsfw-pose-skill 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4248 --> 5532
    line [4355, 4386, 4407, 4419, 4434, 4456, 4469, 4486, 4516, 4533, 4560, 4581, 4608, 4620, 4644, 4707, 4760, 4788, 4811, 4945, 5192, 5256, 5284, 5378, 5425, 5425]
```

2026-11-12 4,355 → 2026-12-11 5,425（+1,070）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5350dab5c5e4` · [字段定义](../../DATASET.md)*
