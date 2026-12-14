# 每日日报 2026-12-14

## HTML 正文

<p style='color:#888;font-size:12px'>数据来源：GitHub Search · 近 7 天活跃仓库 · 共 10 个 · 生成模型 deepseek-chat</p><h2 style="color:#1a2b4c;border-bottom:2px solid #1a2b4c;padding-bottom:8px;">今日概览</h2>
<p style="color:#333;line-height:1.8;">本周 AI Agent 生态呈现明显的「基础设施化」与「技能化」双轨趋势：头部仓库 star 数普遍突破 10 万量级，竞争焦点从单一模型能力转向上下文记忆、令牌效率、浏览器/信息获取等 agent 底层能力。与此同时，以 Agent Skills 为形态的垂直工具（设计、图表、视频）密集涌现，Claude Code / Codex / Cursor 已成为事实上的技能运行宿主。</p>

<h2 style="color:#1a2b4c;border-bottom:2px solid #1a2b4c;padding-bottom:8px;">Top 仓库榜单</h2>

<h3 style="color:#1a2b4c;margin-bottom:4px;">1. <a href="https://github.com/earendil-works/pi" style="color:#1a5fb4;text-decoration:none;">earendil-works/pi</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 127,081 · 🍴 16,489 · TypeScript · 更新于 2026-12-14 · MIT</p>
<p style="color:#333;line-height:1.7;">AI agent 工具包：统一 LLM API、agent 循环、TUI 与编码 agent CLI。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>把 agent 开发所需的 API 抽象、执行循环与终端交互打包为一体，适合作为自建编码 agent 的起点，star 量级印证其社区认可度。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">2. <a href="https://github.com/JuliusBrussee/caveman" style="color:#1a5fb4;text-decoration:none;">JuliusBrussee/caveman</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 126,653 · 🍴 7,411 · Go · 更新于 2026-12-08 · Apache-2.0</p>
<p style="color:#333;line-height:1.7;">用更少 token 办更多事。面向编码 agent 的 Skill + 本地代理：更短回答、更小工具输出，且原始内容可恢复。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>直击 agent 运行成本痛点，以本地代理方式压缩上下文且保留可回溯性，思路轻量、落地成本低。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">3. <a href="https://github.com/browser-use/browser-use" style="color:#1a5fb4;text-decoration:none;">browser-use/browser-use</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 123,431 · 🍴 13,828 · Python · 更新于 2026-12-12 · MIT</p>
<p style="color:#333;line-height:1.7;">面向 AI agent 的隐身浏览器基础设施，在 Stealth Bench V2 中以 90.5% 通过率位列 7 个方案之首。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>浏览器操作是 agent 落地的关键瓶颈，该项目在反爬对抗上有量化基准支撑，适合需要网页自动化的 agent 场景。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">4. <a href="https://github.com/thedotmack/claude-mem" style="color:#1a5fb4;text-decoration:none;">thedotmack/claude-mem</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 122,855 · 🍴 10,753 · TypeScript · 更新于 2026-12-14 · Apache-2.0</p>
<p style="color:#333;line-height:1.7;">为每个 agent 提供跨会话的持久上下文：捕获会话行为、用 AI 压缩，并在后续会话中注入相关上下文。支持 Claude Code、OpenClaw、Codex、Gemini、Hermes、Copilot、OpenCode 等。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>长期记忆是当前 agent 体验的核心短板，该方案多宿主兼容、封装完整，适合需要连续工作流的开发者。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">5. <a href="https://github.com/paperclipai/paperclip" style="color:#1a5fb4;text-decoration:none;">paperclipai/paperclip</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 121,737 · 🍴 20,336 · TypeScript · 更新于 2026-12-14 · MIT</p>
<p style="color:#333;line-height:1.7;">人人都在用的开源应用，用于在工作中管理 agent。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>聚焦多 agent 编排与治理，覆盖技能、工作流与项目管理，适合团队级 agent 协作场景；注意其 open issues 数量较高，需评估稳定性。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">6. <a href="https://github.com/Panniantong/Agent-Reach" style="color:#1a5fb4;text-decoration:none;">Panniantong/Agent-Reach</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 120,171 · 🍴 10,899 · Python · 更新于 2026-12-12 · MIT</p>
<p style="color:#333;line-height:1.7;">为 AI agent 装上「看遍整个互联网」的眼睛：读取并搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书——一个 CLI，零 API 费用。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>以单一 CLI 打通多平台信息获取，省去逐平台接入成本，适合需要外部信息输入的研究型 agent。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">7. <a href="https://github.com/nexu-io/open-design" style="color:#1a5fb4;text-decoration:none;">nexu-io/open-design</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 112,180 · 🍴 12,603 · TypeScript · 更新于 2026-12-14 · Apache-2.0</p>
<p style="color:#333;line-height:1.7;">首个协作式 AI 设计 Agent 工作区，本地优先、开源。与团队和 AI agent 共同创作动效、原型、网站、应用、仪表盘、演示、图像与视频，在同一工作区分享与迭代。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>把设计协作与 agent 能力结合，本地优先契合数据敏感团队；open issues 较多，反映迭代活跃但成熟度仍在演进。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">8. <a href="https://github.com/google-gemini/gemini-cli" style="color:#1a5fb4;text-decoration:none;">google-gemini/gemini-cli</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 109,963 · 🍴 15,158 · TypeScript · 更新于 2026-12-14 · Apache-2.0</p>
<p style="color:#333;line-height:1.7;">开源 AI agent，将 Gemini 的能力直接带入终端。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>官方出品、MCP 客户端/服务端齐备，是终端编码 agent 的稳健选择，生态与文档支持较完善。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">9. <a href="https://github.com/tt-a1i/archify" style="color:#1a5fb4;text-decoration:none;">tt-a1i/archify</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 109,936 · 🍴 7,594 · JavaScript · 更新于 2026-12-14 · Apache-2.0</p>
<p style="color:#333;line-height:1.7;">把任何想法、方案或代码库转成可交互图表或一页式答案：10 种图表类型、架构诊断、故事视频与 PR 走查。面向 Claude Code、Codex、Cursor 等的 Agent Skill。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>典型的高复用 Skill 形态，把架构可视化与代码理解结合，适合团队文档与评审场景。</p>

<h3 style="color:#1a2b4c;margin-bottom:4px;">10. <a href="https://github.com/heygen-com/hyperframes" style="color:#1a5fb4;text-decoration:none;">heygen-com/hyperframes</a></h3>
<p style="color:#666;font-size:13px;margin:4px 0;">⭐ 102,431 · 🍴 9,707 · TypeScript · 更新于 2026-12-14 · Apache-2.0</p>
<p style="color:#333;line-height:1.7;">开源 AI 视频编辑器：可剪辑自有素材，或用 Claude Code、Codex 及免费 Studio 应用创作与重制任意视频。写 HTML，渲染 MP4，由 HeyGen 出品。</p>
<p style="color:#333;line-height:1.7;"><strong>推荐理由：</strong>以 HTML 到视频的路径降低 AI 视频生产门槛，兼顾 Skill 与独立应用两种形态，适合内容与营销团队试用。</p>

<h2 style="color:#1a2b4c;border-bottom:2px solid #1a2b4c;padding-bottom:8px;">趋势洞察</h2>
<ul style="color:#333;line-height:1.9;">
<li><strong>上下文与成本成为主战场：</strong>caveman（token 压缩）与 claude-mem（跨会话记忆）双双逼近 12 万 star，说明开发者更关注 agent 的「可持续运行」而非单纯能力上限。</li>
<li><strong>Agent Skills 垂直化爆发：</strong>archify（图表）、hyperframes（视频）、open-design（设计）均以 Skill 形态切入，Claude Code / Codex / Cursor 正演化为技能分发平台。</li>
<li><strong>感知层基础设施受追捧：</strong>browser-use 与 Agent-Reach 分别解决「操作网页」与「读取互联网」，agent 的输入输出边界正被系统性拓宽。</li>
</ul>

<h2 style="color:#1a2b4c;border-bottom:2px solid #1a2b4c;padding-bottom:8px;">关注建议</h2>
<ul style="color:#333;line-height:1.9;">
<li><strong>caveman：</strong>若你在意 agent 运行成本，其本地代理方案接入成本低、可逆性强，值得本周实测压缩效果。</li>
<li><strong>claude-mem：</strong>多宿主兼容使其成为跨工具记忆层的务实选择，适合已有 Claude Code / Codex 工作流的团队。</li>
<li><strong>archify：</strong>作为 Skill 形态的代表，可快速验证「技能即工具」的开发范式，并直接用于架构评审与文档产出。</li>
</ul>

## 纯文本正文

数据来源：GitHub Search · 近 7 天活跃仓库 · 共 10 个 · 生成模型 deepseek-chat
今日概览

本周 AI Agent 生态呈现明显的「基础设施化」与「技能化」双轨趋势：头部仓库 star 数普遍突破 10 万量级，竞争焦点从单一模型能力转向上下文记忆、令牌效率、浏览器/信息获取等 agent 底层能力。与此同时，以 Agent Skills 为形态的垂直工具（设计、图表、视频）密集涌现，Claude Code / Codex / Cursor 已成为事实上的技能运行宿主。

Top 仓库榜单

1. earendil-works/pi

⭐ 127,081 · 🍴 16,489 · TypeScript · 更新于 2026-12-14 · MIT

AI agent 工具包：统一 LLM API、agent 循环、TUI 与编码 agent CLI。

推荐理由：把 agent 开发所需的 API 抽象、执行循环与终端交互打包为一体，适合作为自建编码 agent 的起点，star 量级印证其社区认可度。

2. JuliusBrussee/caveman

⭐ 126,653 · 🍴 7,411 · Go · 更新于 2026-12-08 · Apache-2.0

用更少 token 办更多事。面向编码 agent 的 Skill + 本地代理：更短回答、更小工具输出，且原始内容可恢复。

推荐理由：直击 agent 运行成本痛点，以本地代理方式压缩上下文且保留可回溯性，思路轻量、落地成本低。

3. browser-use/browser-use

⭐ 123,431 · 🍴 13,828 · Python · 更新于 2026-12-12 · MIT

面向 AI agent 的隐身浏览器基础设施，在 Stealth Bench V2 中以 90.5% 通过率位列 7 个方案之首。

推荐理由：浏览器操作是 agent 落地的关键瓶颈，该项目在反爬对抗上有量化基准支撑，适合需要网页自动化的 agent 场景。

4. thedotmack/claude-mem

⭐ 122,855 · 🍴 10,753 · TypeScript · 更新于 2026-12-14 · Apache-2.0

为每个 agent 提供跨会话的持久上下文：捕获会话行为、用 AI 压缩，并在后续会话中注入相关上下文。支持 Claude Code、OpenClaw、Codex、Gemini、Hermes、Copilot、OpenCode 等。

推荐理由：长期记忆是当前 agent 体验的核心短板，该方案多宿主兼容、封装完整，适合需要连续工作流的开发者。

5. paperclipai/paperclip

⭐ 121,737 · 🍴 20,336 · TypeScript · 更新于 2026-12-14 · MIT

人人都在用的开源应用，用于在工作中管理 agent。

推荐理由：聚焦多 agent 编排与治理，覆盖技能、工作流与项目管理，适合团队级 agent 协作场景；注意其 open issues 数量较高，需评估稳定性。

6. Panniantong/Agent-Reach

⭐ 120,171 · 🍴 10,899 · Python · 更新于 2026-12-12 · MIT

为 AI agent 装上「看遍整个互联网」的眼睛：读取并搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书——一个 CLI，零 API 费用。

推荐理由：以单一 CLI 打通多平台信息获取，省去逐平台接入成本，适合需要外部信息输入的研究型 agent。

7. nexu-io/open-design

⭐ 112,180 · 🍴 12,603 · TypeScript · 更新于 2026-12-14 · Apache-2.0

首个协作式 AI 设计 Agent 工作区，本地优先、开源。与团队和 AI agent 共同创作动效、原型、网站、应用、仪表盘、演示、图像与视频，在同一工作区分享与迭代。

推荐理由：把设计协作与 agent 能力结合，本地优先契合数据敏感团队；open issues 较多，反映迭代活跃但成熟度仍在演进。

8. google-gemini/gemini-cli

⭐ 109,963 · 🍴 15,158 · TypeScript · 更新于 2026-12-14 · Apache-2.0

开源 AI agent，将 Gemini 的能力直接带入终端。

推荐理由：官方出品、MCP 客户端/服务端齐备，是终端编码 agent 的稳健选择，生态与文档支持较完善。

9. tt-a1i/archify

⭐ 109,936 · 🍴 7,594 · JavaScript · 更新于 2026-12-14 · Apache-2.0

把任何想法、方案或代码库转成可交互图表或一页式答案：10 种图表类型、架构诊断、故事视频与 PR 走查。面向 Claude Code、Codex、Cursor 等的 Agent Skill。

推荐理由：典型的高复用 Skill 形态，把架构可视化与代码理解结合，适合团队文档与评审场景。

10. heygen-com/hyperframes

⭐ 102,431 · 🍴 9,707 · TypeScript · 更新于 2026-12-14 · Apache-2.0

开源 AI 视频编辑器：可剪辑自有素材，或用 Claude Code、Codex 及免费 Studio 应用创作与重制任意视频。写 HTML，渲染 MP4，由 HeyGen 出品。

推荐理由：以 HTML 到视频的路径降低 AI 视频生产门槛，兼顾 Skill 与独立应用两种形态，适合内容与营销团队试用。

趋势洞察

上下文与成本成为主战场：caveman（token 压缩）与 claude-mem（跨会话记忆）双双逼近 12 万 star，说明开发者更关注 agent 的「可持续运行」而非单纯能力上限。

Agent Skills 垂直化爆发：archify（图表）、hyperframes（视频）、open-design（设计）均以 Skill 形态切入，Claude Code / Codex / Cursor 正演化为技能分发平台。

感知层基础设施受追捧：browser-use 与 Agent-Reach 分别解决「操作网页」与「读取互联网」，agent 的输入输出边界正被系统性拓宽。

关注建议

caveman：若你在意 agent 运行成本，其本地代理方案接入成本低、可逆性强，值得本周实测压缩效果。

claude-mem：多宿主兼容使其成为跨工具记忆层的务实选择，适合已有 Claude Code / Codex 工作流的团队。

archify：作为 Skill 形态的代表，可快速验证「技能即工具」的开发范式，并直接用于架构评审与文档产出。
