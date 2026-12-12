# flynbird-cyber/Restore

⭐ 3 · JavaScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/flynbird-cyber/Restore) · [官网](https://github.com/flynbird-cyber/Restore/issues/1) · 个人维护

**AUTOMATIC1111 WebUI 扩展：一键恢复丢失的 txt2img 图片画廊**

面向 AUTOMATIC1111 Stable Diffusion WebUI 的画廊恢复扩展：WebUI 重启、浏览器关闭或系统崩溃后，txt2img 输出画廊可能被清空，该扩展从默认输出目录（含子目录）按修改时间扫描已保存的 PNG，将最多 2,000 张图片连同嵌入的生成参数直接恢复到原 txt2img 画廊，无需重新生成即可继续 Hires. fix、img2img、ADetailer 等后续处理。仅支持含生成参数的 PNG；不恢复已删除或未保存的图片；仅适配 v1.10.x/Gradio 3.41.x；不适合暴露给不可信远程用户。源码为 Python，共 132 行，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键批量恢复最多 2,000 张 PNG 及嵌入生成信息到原 txt2img 画廊
- 自动检测默认输出目录并递归扫描子目录
- 不重新生成、不修改、不删除原始图片文件
- 支持环境内无需额外依赖

## 适用场景

- WebUI 崩溃或重启后找回 txt2img 画廊继续工作
- 从已保存图片直接运行 Hires. fix 而不重复首次生成
- 恢复生成参数以便转移图片到 img2img/Inpaint 等功能

## 场景标签

 · 领域:图像生成辅助工具

## 证据(README 行号)

> L15: A txt2img gallery restoration extension for AUTOMATIC1111 Stable Diffusion WebUI.
> L27: Restore loads saved PNG images and their embedded generation information directly into the existing txt2img output 

## 星数曲线

```mermaid
xychart-beta
    title "flynbird-cyber/Restore 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3514f98157bf` · [字段定义](../../DATASET.md)*
