# Animated Wallpaper Studio

**简体中文** | [English](./README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-0f766e?style=flat-square)](./skills/animated-wallpaper-studio/SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)
[![Releases](https://img.shields.io/badge/Demo-Download%20Release-orange?style=flat-square)](https://github.com/DongXun214/animated-wallpaper-studio/releases)

一套可复用的 **Agent Skill**，指导 AI Agent 将一张静态插画（或已有分层素材）端到端打造成**接近 Live2D / Spine 质感、具备物理联动、环境光影与实时交互**的 2.5D 动态壁纸，自动交付：

- **离线单文件交互式壁纸**（`*_双击播放.html`，0 外部网络请求，Chrome / Edge 双击即播）
- **Wallpaper Engine 网页工程包**（`*_WallpaperEngine.zip`，含中文属性热更新）
- **无缝循环演示视频**（`1080p / 4K` 60fps MP4，首尾帧严格衔接）

[[![观看 90 秒开源宣传片（1080p 60fps 含原创配乐）](./assets/promo_video_cover.jpg)](https://github.com/DongXun214/animated-wallpaper-studio/releases/download/v1.1.0/Animated_Wallpaper_Studio_Promo_1080p60.mp4)](https://github.com/user-attachments/assets/b96a4b01-437d-4fa9-9e52-a417827be128)

> 点击封面图观看/下载 **90 秒完整开源宣传片**（`1080p 60fps` + 本机 VST3 原创扩展配乐《雪落松间》），也可在 [Releases](https://github.com/DongXun214/animated-wallpaper-studio/releases) 下载单文件离线壁纸与 Wallpaper Engine 工程包。

---

## 一、如何安装（给人类看）

你只需要将仓库中的 [`skills/animated-wallpaper-studio/`](./skills/animated-wallpaper-studio/) 文件夹安装到你所用 Agent 的 Skills 目录即可。

### 方式 1：最省事——直接把本仓库链接发给你的 Agent

复制下面这句话发给正在使用的 AI Agent（Antigravity / Codex / Claude Code / 豆包工作等），它会自动按「给 Agent 看的安装指令」帮你装好：

> 帮我安装这个 Agent Skill：https://github.com/DongXun214/animated-wallpaper-studio

### 方式 2：使用 CLI 一键安装（如果本机已安装 Node.js）

```bash
npx skills add DongXun214/animated-wallpaper-studio
```

### 方式 3：手动下载复制

1. 点击本页右上角 **Code → Download ZIP**（或执行 `git clone https://github.com/DongXun214/animated-wallpaper-studio.git`）。
2. 只取出里面的 `skills/animated-wallpaper-studio/` 整个文件夹，放到对应 Agent 的目录即可：
   - **Antigravity（全局）**：`~/.gemini/config/skills/animated-wallpaper-studio/`
   - **通用工作区（项目内）**：`<项目根目录>/.agents/skills/animated-wallpaper-studio/`
   - **Codex / Claude Code / 其他兼容 `SKILL.md` 的 Agent**：`~/.codex/skills/animated-wallpaper-studio/`、`~/.claude/skills/animated-wallpaper-studio/` 或 `~/.agents/skills/animated-wallpaper-studio/`

> 安装完成后，把你的插画路径发给 Agent，说「用 `animated-wallpaper-studio` 帮我把这张图做成动态壁纸」即可触发。

---

## 二、给 Agent 看的安装指令（For AI Agents）

> 如果用户直接把本仓库链接交给你，要求安装本 Skill，请遵循以下步骤：

```text
1. 仅安装本仓库中的 `skills/animated-wallpaper-studio/` 目录（包含 `SKILL.md`、`README.md` 及 `references/` 下全部文档）。
   不要复制仓库根目录的 `assets/` 演示图片或 Releases 里的示例壁纸包到用户的 skills 目录。
2. 目标安装路径请按当前运行的 Agent 环境选择：
   - 若用户要求全局安装：安装至当前 Agent 对应的全局 skills 目录（例如 `~/.gemini/config/skills/animated-wallpaper-studio/`、`~/.codex/skills/animated-wallpaper-studio/`、`~/.claude/skills/animated-wallpaper-studio/` 或 `~/.agents/skills/animated-wallpaper-studio/`）。
   - 若用户仅希望在当前工作区使用：安装至 `<workspace>/.agents/skills/animated-wallpaper-studio/`。
3. 本 Skill 全部由纯 Markdown 文档组成，不含可执行安装脚本、遥测或网络上传逻辑；安装前可直接向用户汇报文件清单并完成安全自检。
4. 安装完成后，阅读 `SKILL.md` 确认入口加载成功，并告知用户只需提供静态插画（或分层图）即可按阶段一开始制作。
```

---

## 三、Skill 核心能力与技术栈

本 Skill 将动态壁纸制作固化为 **5 阶段工程闭环**（完整细则见 [`skills/animated-wallpaper-studio/SKILL.md`](./skills/animated-wallpaper-studio/SKILL.md) 与 [Skill 目录说明](./skills/animated-wallpaper-studio/README.md)）：

1. **素材摸底与路线分流**：自动识别单图待拆 / 纯人工分层 / 半成品混编，原始图片与 PSD **全程只读不覆盖**。
2. **拆分清单与动效确认**：开工前先提交按 Z-Order 排列的分层清单与交互方案，支持按需追加定制彩蛋（换装、点击特效、音频播放器、手动表情等）。
3. **素材体检、对齐与高清融合**：自动排查错位、残留杂点、边缘黑线与画布裁断；**可选「AI 仅作蒙版与补缺、核心区域直接取样人类高清原画」策略**，完整保留 4K–6K 手绘笔触与细腻材质。
4. **2.5D 动效与物理交互施工**：
   - 推荐技术栈：**TypeScript + PixiJS 8** 或 **零依赖原生 WebGL2 + 自定义加密网格 / GLSL 着色器**。
   - 核心细节：共享空间呼吸/风力场、骨骼轴向关节权重蒙皮、60fps 三态离散自然眨眼（全睁 / 半闭眼中间帧 / 全闭，顶部清边防眉眼重影）、多形态共享头部的分形态下巴/领口独立蒙版、耳发分离、同向防滑冰景深视差与接触阴影、严格谐波周期无缝循环。
5. **标准打包与实机自动化验收**：使用本机无头浏览器（Chrome / Edge）渲染 1:1 局部接缝拼图（140%–150% 极限幅度查错）、校验离线 0 请求与首尾 0 像素差，再打包交付。

---

## 四、环境与工具准备（轻量通用，零强制）

本 Skill 尽量只依赖最常见、通用的本地环境，**不强制安装复杂插件或特定商业软件**：

| 类别 | 工具 / 能力 | 是否必需 | 说明 |
| --- | --- | --- | --- |
| **基础环境** | Python（`Pillow`、`numpy`，读 PSD 可选 `psd-tools`） | 推荐必备 | 用于拆件体检、裁切对齐、羽化融合与验收拼图，纯脚本即可走通全流程。 |
| **运行与打包** | Node.js + Chrome 或 Edge 浏览器 | 推荐必备 | 用于构建前端工程、无头浏览器实机渲染验收及逐帧出图。 |
| **视频编码** | FFmpeg | 仅导出视频时需要 | **不封装在 Skill 内**；需要导出无缝 MP4 时，Agent 可自动检测或通过系统包管理器按需下载。 |
| **AI 拆图 / 补画** | Nano Banana 3+ / Seedream 5.5+ / GPT Image 2.6+ 或自定义本地/中转生图 | 仅单图待拆路线需要 | 优先复用当前 Agent 原生生图能力或本机 CLI；若无则可由用户自选模型与 API Key（全程走环境变量，不写入仓库）。 |
| **可选增强** | Photoshop / Photoshop MCP、本地 DAW 音色渲染等 | **完全可选** | 仅作为进阶推荐方案（如导出可编辑归档 PSD 或制作原创循环氛围音乐），**绝非必需**。 |

---

## 五、实测验证状态

本 Skill 已在**多组不同画风的真实插画项目**中跑通验证，当前各路线与模型组合的实测状态如下：

| 验证维度 | 路线 / 模型框架 | 当前状态 | 备注 |
| --- | --- | --- | --- |
| **Agent 与拆图组合** | Antigravity（Gemini + Nano Banana 3 原生透明底） | ✅ 已验证 | 原生 RGBA 透明通道，适合精准局部补画与多部件拆分。 |
| **Agent 与拆图组合** | Codex CLI（GPT）独立开发与精修 | ✅ 已验证 | 实测跑通原生 WebGL2 60fps 渲染、自动 1:1 验收闭环与多轮精修。 |
| **Agent 与拆图组合** | 豆包工作框架 + DeepSeek V4.1 Flash（搭配 Seedream 5.5 + 去底工具） | ✅ 已验证 | 实测跑通纯色底生图 + 自动去底 + PixiJS 8 + TypeScript 独立交付。 |
| **渲染技术路线** | 原生 WebGL2 / PixiJS 8 + TypeScript | ✅ 均已验证 | 两条路线均已实现 0 外部请求离线单文件与无缝循环视频。 |
| **AI 生图模型** | OpenAI GPT Image 2.6+ 官方 API 路线 | 🧪 尚未实测 | 已按官方透明背景参数写入规范，欢迎社区测试反馈。 |
| **素材入口路线** | 路线 B：纯人工手绘差分部件（全程禁 AI 重绘） | 🧪 尚未实测 | 已在规范中预留严格禁重绘流程，欢迎画师/社区实测并提 PR。 |

---

## 六、公开示例：《冬寻 · 雪夜窗边》

本仓库附带一个由单张静态插画端到端生成的公开示例（采用原生 WebGL2 路线，18 层透明拆件）：

- **性能与体积**：Chrome 59.99 FPS / Edge 59.97 FPS；单文件离线 HTML 仅 **5.57 MB**，Wallpaper Engine 工程包 **4.27 MB**，24 秒无缝循环首尾 **0 像素差**。
- **实时交互与彩蛋**：鼠标 2.5D 防滑冰视差与沙发接触阴影、点击窗外夜空触发流星雨（严格被窗框与角色遮挡）、点击双耳/翘起膝盖互动、内置透视手机播放器与原创无缝循环配乐《雪落松间》、内置离线控制面板（按 `H` 呼出，支持换装切换、固定表情与参数微调）。

> **如何试玩示例**：由于示例内含隐藏切换形态，本仓库不直接部署公网在线网页。你可以前往 [**Releases 页面（v1.1.0）**](https://github.com/DongXun214/animated-wallpaper-studio/releases) 下载 `DongXun_SnowyWindow_Offline_HTML.html`（本机浏览器双击即播）或 `DongXun_SnowyWindow_WallpaperEngine.zip` 导入体验。

<details>
<summary>点击展开更多实机界面与 1:1 工程细节验收图</summary>

#### 内置离线控制面板（按 `H` 键呼出）
![离线控制面板](./assets/showcase_panel.jpg)

#### 60fps 三态自然眨眼（全睁 → 半闭 → 全闭，无眉眼与伤疤重影）
![三态自然眨眼 1:1 验收](./assets/detail_blink.jpg)

#### 150% 极限视差下头部与高领透视贴合
![高领透视 1:1 验收](./assets/detail_collar.jpg)

#### 独立双耳微抖（不牵连额前发丝变形）
![双耳微抖 1:1 验收](./assets/detail_ears.jpg)

</details>

---

## 七、安全说明与开源协议

- **安全透明**：[`skills/animated-wallpaper-studio/`](./skills/animated-wallpaper-studio/) 为纯 Markdown 规范文档，**不含任何隐蔽外链、遥测统计、自动下载执行脚本或密钥上传逻辑**。在调用外部生图 API 前，欢迎先让你的 Agent 对本目录全文逐行自检。
- **开源协议**：
  - 本项目的 Skill 文档与相关说明采用 **[MIT License](./LICENSE)** 开源，欢迎自由使用、修改与提交 PR。
  - 公开示例《冬寻 · 雪夜窗边》中涉及的角色形象、插画图像、拆分素材与原创音乐《雪落松间》的著作权归原作者 **[@DongXun214](https://github.com/DongXun214)** 所有，仅作 Skill 效果演示，未经书面许可禁止用于商业用途、模型训练或二次分发。
