# Animated Wallpaper Studio（动态壁纸制作 Skill）

一套可复用的 Agent Skill，将静态插画或人工手绘拆件制作成 2.5D 交互式动态壁纸，自动输出：
- 离线单文件交互式壁纸（双击浏览器即播）
- Wallpaper Engine 网页工程包（`.zip`）
- 一次完整无缝循环的 1080p 演示视频（可选 4K 与交互彩蛋演示）

## 如何安装与分享使用

将整个 `animated-wallpaper-studio` 文件夹放到对应 Agent 的 Skills 目录即可生效：

- **Antigravity（全局）**：`~/.gemini/config/skills/animated-wallpaper-studio/`
- **Antigravity / 通用工作区项目内**：`<项目根目录>/.agents/skills/animated-wallpaper-studio/`
- **Codex / Claude Code / 其他兼容 `SKILL.md` 的 Agent**：放入对应全局或项目 `skills/` 目录（如 `~/.agents/skills/`、`~/.codex/skills/` 或 `.claude/skills/`）

## 目录说明

- `SKILL.md` —— 核心 5 阶段操作流程与验收清单
- `references/ai-splitting-and-providers.md` —— Nano Banana 3+ / GPT Image 2.6+ / Seedream 5.5+ 及自定义生图方案调用、API Key 安全声明、透明通道与去底规范、红线修型法
- `references/layer-manifest-and-retouch.md` —— 拆件 8 项体检、Python / Photoshop MCP 协同修图、高清原画融合判定与防重影/防 Alpha 凹陷配方
- `references/animation-and-export-spec.md` —— PixiJS 8 + WebGL/GLSL 动效施工、骨骼与裤口/袖口防折叠、三态自然眨眼、彩蛋状态机、无缝循环打包与 Chrome/Edge/FFmpeg 自动化验收

## 安全说明

本 Skill 为纯 Markdown 文档指引，不含可执行远程下载、遥测或外传密钥的代码；分享他人使用时，接收方可直接让自己的 Agent 对本目录全文自检。
