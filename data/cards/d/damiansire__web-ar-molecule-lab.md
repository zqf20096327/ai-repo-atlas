# damiansire/web-ar-molecule-lab

⭐ 28 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/damiansire/web-ar-molecule-lab) · [官网](https://damiansire.github.io/web-ar-molecule-lab/) · 个人维护

**浏览器里的语音+手势化学实验游戏：混合原子合成真实分子**

一个完全在浏览器中运行的化学互动实验：用户说出原子名称（Web Speech API）或用 MediaPipe 手势从调色板抓取原子，放入'炼金坩埚'合成分子；合成结果存入可复用的库存，分子之间可继续组合形成'炼金树'化合物。支持西班牙语、英语、意大利语和葡萄牙语界面与语音识别；无摄像头时可用键盘鼠标完整游玩。所有推理在本机浏览器内执行，视频流不上传。库存进度持久化到页面重载后仍保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MediaPipe 手部追踪运行在 Web Worker，推理不阻塞渲染循环
- Web Speech API 语音输入命名原子/分子，随界面语言切换识别区域
- 合成引擎为纯函数域模块（chemistry.ts）并有单元测试覆盖
- 全部在本机运行，摄像头流不离开设备，首次使用前有隐私同意提示

## 适用场景

- 学生通过动手合成的方式学习元素与分子组成
- 没有摄像头也能用键盘鼠标体验完整玩法
- 多语言课堂中用母语语音进行化学演示

## 场景标签

 · 领域:教育/化学互动应用

## 证据(README 行号)

> L85: - **Hand tracking** via MediaPipe Tasks Vision,
> L95: - **Voice** via the Web Speech API (optional; the game works fully with gestures alone). The
> L7: **Combine atoms with your hands and your voice.** A chemistry lab in your browser:

## 星数曲线

```mermaid
xychart-beta
    title "damiansire/web-ar-molecule-lab 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-02 28 → 2026-12-31 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6202be639ae1` · [字段定义](../../DATASET.md)*
