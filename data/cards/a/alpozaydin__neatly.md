# alpozaydin/neatly

⭐ 23 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/alpozaydin/neatly) · [官网](https://alpozaydin.github.io/neatly/) · 个人维护

**Mac 文件自动重命名工具：为下载、截图、照片生成可读名称**

运行于 macOS 菜单栏的文件重命名应用：监控下载、按屏幕内容命名截图、按内容与拍摄地命名照片，并可批量整理文件夹、集成 Finder 右键操作，每项修改可撤销并支持"规则"记忆。命名流程先用规则匹配发票/收据类文件，再调用 Apple 设备端模型；输出经校验（修正拼写、丢弃编造词）。需要 Apple silicon 与 macOS 26+，仅在线查询更新、arXiv 论文标题与 Apple Maps 地名，文件本身不上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载文件弹出建议名称与目标文件夹，用户不在时不阻塞
- 截图拍摄瞬间按屏幕内容命名，一键撤销
- Apple 设备端模型命名，文件不上传、无需账户
- 每条改动带 Revert，可保存为固定规则

## 适用场景

- 自动整理 Downloads 里的杂乱文件名
- 给截图、照片起有意义的名字
- 批量重命名桌面或指定文件夹的文件

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An AI file renamer for Mac: downloads, screenshots and photos get real names and the right folder.
> L75: 🔒 **Everything happens on your Mac.** neatly reads your files with Apple's on-device model. No account,
> L103: Needs a Mac with Apple silicon and macOS 26+. Turn on Apple Intelligence for the best names.

## 星数曲线

```mermaid
xychart-beta
    title "alpozaydin/neatly 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-21"]
    y-axis "stars" 13 --> 24
    line [14, 15, 16, 18, 19, 21, 22, 23, 23]
```

2026-11-22 14 → 2026-12-21 23（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3f94af5f15ce` · [字段定义](../../DATASET.md)*
