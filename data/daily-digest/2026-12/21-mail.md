# 每日日报 2026-12-21

## HTML 正文

<p style='color:#888;font-size:12px'>数据来源：GitHub Search · 近 7 天活跃仓库 · 共 10 个 · 生成模型 deepseek-chat</p><style>
  .daily-report { font-family: -apple-system, "PingFang SC", "Microsoft YaHei", Helvetica, Arial, sans-serif; color: #1f2937; line-height: 1.75; max-width: 780px; margin: 0 auto; }
  .daily-report h2 { font-size: 18px; color: #1e3a5f; border-left: 4px solid #1e3a5f; padding-left: 10px; margin: 28px 0 14px; }
  .daily-report h3 { font-size: 15px; margin: 20px 0 6px; }
  .daily-report h3 a { color: #1d4ed8; text-decoration: none; }
  .daily-report .meta { font-size: 13px; color: #6b7280; margin: 0 0 6px; }
  .daily-report .desc { font-size: 14px; margin: 0 0 6px; }
  .daily-report .reason { font-size: 14px; margin: 0 0 4px; background: #f3f6fa; border-radius: 4px; padding: 8px 12px; }
  .daily-report .reason strong { color: #1e3a5f; }
  .daily-report p { font-size: 14px; margin: 8px 0; }
  .daily-report ul { font-size: 14px; padding-left: 20px; margin: 8px 0; }
  .daily-report li { margin-bottom: 6px; }
</style>

<div class="daily-report">

<h2>今日概览</h2>
<p>本周榜单呈现出明显的"技能化"倾向：面向编码 Agent 的 Skill 包（设计规范、工程实践、安全审计、代码理解）集体冲上高位，说明生态重心正从"造 Agent"转向"给 Agent 配工具箱"。与此同时，模型路由与网关类项目热度不减，免费额度聚合与统一 OpenAI 兼容接口成为刚需；RAG、爬虫、长任务 SuperAgent 等基础设施型项目依然稳居榜单，构成 Agent 应用的底座。</p>

<h2>Top 仓库榜单</h2>

<h3><a href="https://github.com/pbakaus/impeccable">pbakaus/impeccable</a></h3>
<p class="meta">⭐ 128,914 · 🍴 7,882 · Rust · 更新于 2026-12-20 · Apache-2.0</p>
<p class="desc">为编码 Agent 提供的一套设计"词汇表"：用 polish、bolder 引导风格，用 critique、audit 做评审，在交付前拦截 AI 生成的粗糙感。</p>
<p class="reason"><strong>推荐理由：</strong>把"审美"拆解成可调用的 Agent 技能，切中了 AI 生成代码量大但质感差的痛点，Rust 实现也便于嵌入各类客户端，是本周 star 最高的项目。</p>

<h3><a href="https://github.com/addyosmani/agent-skills">addyosmani/agent-skills</a></h3>
<p class="meta">⭐ 125,937 · 🍴 13,129 · JavaScript · 更新于 2026-12-19 · MIT</p>
<p class="desc">面向 AI 编码 Agent 的生产级工程技能集。</p>
<p class="reason"><strong>推荐理由：</strong>覆盖 Claude Code、Codex、Cursor 等主流客户端的通用技能库，fork 数在榜单位居前列，适合作为团队沉淀工程规范的起点。</p>

<h3><a href="https://github.com/Ebony-Vinyl/dsh-our-free-model">Ebony-Vinyl/dsh-our-free-model</a></h3>
<p class="meta">⭐ 100,265 · 🍴 2,918 · JavaScript · 更新于 2026-12-20 · 许可证未声明（NOASSERTION）</p>
<p class="desc">安装即可免费使用 Kimi、DeepSeek 等前沿模型，本地 AI 路由网关 + Agent 客户端接管：复用各家客户端登录态，为本地 Agent 接入 170+ 家模型额度，统一 OpenAI / Anthropic 接口，支持多账号路由、签到、余额与请求报表管理、长期记忆、智能模型选择，并可一键部署开源本地对话 / TTS / 生图 / 视频模型。</p>
<p class="reason"><strong>推荐理由：</strong>功能覆盖面极广，主打"零成本接入多模型"，但依赖复用客户端登录态，合规性与稳定性需自行评估，许可证亦未明确。</p>

<h3><a href="https://github.com/KnowifyLab/Understand-Anything">KnowifyLab/Understand-Anything</a></h3>
<p class="meta">⭐ 97,180 · 🍴 8,257 · TypeScript · 更新于 2026-12-20 · MIT</p>
<p class="desc">"能教学的图谱胜过好看的图谱"：把任意代码库转成可探索、可搜索、可提问的交互式知识图谱，兼容 Claude Code、Codex、Cursor、Copilot、Gemini CLI 等。</p>
<p class="reason"><strong>推荐理由：</strong>以知识图谱替代纯文本检索来帮助 Agent 理解大型代码库，与当前"上下文工程"方向高度契合，开放 issue 数偏高，仍在快速迭代。</p>

<h3><a href="https://github.com/infiniflow/ragflow">infiniflow/ragflow</a></h3>
<p class="meta">⭐ 95,730 · 🍴 11,657 · Go · 更新于 2026-12-19 · Apache-2.0</p>
<p class="desc">RAGFlow 已演化为 Agent 原生数据库：一个从检索增强生成引擎成长为上下文基础设施的项目。</p>
<p class="reason"><strong>推荐理由：</strong>老牌 RAG 项目持续向"上下文引擎"转型，适合需要自建知识底座的团队；1,281 个开放 issue 说明社区活跃但问题积压较多。</p>

<h3><a href="https://github.com/cheaper-inference/OmniRoute">cheaper-inference/OmniRoute</a></h3>
<p class="meta">⭐ 95,290 · 🍴 15,216 · TypeScript · 更新于 2026-12-21 · MIT</p>
<p class="desc">每月约 118 亿免费 token：540 家服务商（其中 78 家提供免费额度）、311 个免费模型，统一为单个 OpenAI 兼容端点；支持智能路由、配额感知回退、缓存、token 压缩与密钥加密，MIT 开源，兼容 Claude Code、Codex、Cursor、Cline、Copilot。</p>
<p class="reason"><strong>推荐理由：</strong>把多 provider 的免费额度聚合到一个端点，路由与回退机制设计相对完整，是本周 fork 数最高的项目之一。</p>

<h3><a href="https://github.com/OpenMontageInc/OpenMontage">OpenMontageInc/OpenMontage</a></h3>
<p class="meta">⭐ 90,028 · 🍴 12,333 · Python · 更新于 2026-12-18 · AGPL-3.0</p>
<p class="desc">用 AI Agent 创作与剪辑视频：开源视频生产系统，从脚本、动画到配音、剪辑与最终渲染，全部由自然语言提示驱动。</p>
<p class="reason"><strong>推荐理由：</strong>把多模态生成链路串成完整生产流水线，是榜单中少见的"端到端内容生产"项目；AGPL-3.0 许可证对商业使用有约束，需注意。</p>

<h3><a href="https://github.com/unclecode/crawl4ai">unclecode/crawl4ai</a></h3>
<p class="meta">⭐ 89,244 · 🍴 9,352 · Python · 更新于 2026-12-18 · Apache-2.0</p>
<p class="desc">官方 Crawl4AI Cloud：面向 AI Agent 的托管爬取、抽取与搜索 API，提供免费 API key（每月 1,000 credits，无需绑卡）；本仓库即驱动该服务的 Apache-2.0 爬虫，支持自托管。</p>
<p class="reason"><strong>推荐理由：</strong>为 Agent 提供结构化网页数据的成熟方案，输出 Markdown 与 MCP 支持使其易于接入，云服务与开源自托管双轨并行。</p>

<h3><a href="https://github.com/cloudflare/security-audit-skill">cloudflare/security-audit-skill</a></h3>
<p class="meta">⭐ 89,215 · 🍴 6,152 · JavaScript · 更新于 2026-12-17 · MIT</p>
<p class="desc">面向编码 Agent 的技能，用于多阶段安全审计，产出经独立验证、机器可读的发现结果。</p>
<p class="reason"><strong>推荐理由：</strong>由 Cloudflare 出品，强调"可验证、机器可读"的审计结论，适合接入 CI 流程做自动化安全检查，开放 issue 仅 36 个，维护状态健康。</p>

<h3><a href="https://github.com/bytedance/deer-flow">bytedance/deer-flow</a></h3>
<p class="meta">⭐ 86,652 · 🍴 12,320 · Python · 更新于 2026-12-21 · MIT</p>
<p class="desc">开源的长周期 SuperAgent 框架，能研究、编码与创作。借助沙箱、记忆、工具、技能、子 Agent 与消息网关，处理从数分钟到数小时的不同层级任务。</p>
<p class="reason"><strong>推荐理由：</strong>字节跳动开源的多 Agent 编排框架，围绕深度研究与长任务设计，适合作为复杂工作流的参考架构；1,121 个开放 issue 显示演进速度很快。</p>

<h2>趋势洞察</h2>
<ul>
  <li><strong>Skill 成为新的分发单元。</strong>榜单前四中有三个是"给 Agent 装技能"的项目，且横跨设计、工程、安全、代码理解等垂直领域。技能包比框架更轻、更容易被不同客户端复用，正在成为生态竞争的主战场。</li>
  <li><strong>模型路由与成本优化持续高热。</strong>两个网关类项目合计超过 19 万 star，共同卖点是"统一 OpenAI 兼容接口 + 免费额度聚合 + 智能回退"。这反映出用户对多模型切换与推理成本的真实焦虑。</li>
  <li><strong>上下文基础设施走向"Agent 原生"。</strong>RAGFlow 从 RAG 引擎转向上下文数据库，Understand-Anything 用图谱替代检索，crawl4ai 提供结构化数据入口——三者共同指向同一个问题：如何为 Agent 提供高质量、可管理的上下文。</li>
</ul>

<h2>关注建议</h2>
<ul>
  <li><strong>优先试用 addyosmani/agent-skills。</strong>MIT 许可、跨客户端兼容、fork 数领先，投入产出比最高，可直接对照整理团队自己的技能规范。</li>
  <li><strong>关注 cloudflare/security-audit-skill。</strong>由成熟厂商维护、issue 数量少、强调机器可读输出，是目前少数适合直接接入工程流水线的安全类 Skill。</li>
  <li><strong>评估 OmniRoute 与 dsh-our-free-model 时保持谨慎。</strong>两者都主打免费多模型接入，但前者许可证清晰、机制透明；后者功能更全却依赖复用客户端登录态且未声明许可证，建议先在非生产环境验证合规性。</li>
</ul>

</div>

## 纯文本正文

数据来源：GitHub Search · 近 7 天活跃仓库 · 共 10 个 · 生成模型 deepseek-chat

今日概览

本周榜单呈现出明显的"技能化"倾向：面向编码 Agent 的 Skill 包（设计规范、工程实践、安全审计、代码理解）集体冲上高位，说明生态重心正从"造 Agent"转向"给 Agent 配工具箱"。与此同时，模型路由与网关类项目热度不减，免费额度聚合与统一 OpenAI 兼容接口成为刚需；RAG、爬虫、长任务 SuperAgent 等基础设施型项目依然稳居榜单，构成 Agent 应用的底座。

Top 仓库榜单

pbakaus/impeccable

⭐ 128,914 · 🍴 7,882 · Rust · 更新于 2026-12-20 · Apache-2.0

为编码 Agent 提供的一套设计"词汇表"：用 polish、bolder 引导风格，用 critique、audit 做评审，在交付前拦截 AI 生成的粗糙感。

推荐理由：把"审美"拆解成可调用的 Agent 技能，切中了 AI 生成代码量大但质感差的痛点，Rust 实现也便于嵌入各类客户端，是本周 star 最高的项目。

addyosmani/agent-skills

⭐ 125,937 · 🍴 13,129 · JavaScript · 更新于 2026-12-19 · MIT

面向 AI 编码 Agent 的生产级工程技能集。

推荐理由：覆盖 Claude Code、Codex、Cursor 等主流客户端的通用技能库，fork 数在榜单位居前列，适合作为团队沉淀工程规范的起点。

Ebony-Vinyl/dsh-our-free-model

⭐ 100,265 · 🍴 2,918 · JavaScript · 更新于 2026-12-20 · 许可证未声明（NOASSERTION）

安装即可免费使用 Kimi、DeepSeek 等前沿模型，本地 AI 路由网关 + Agent 客户端接管：复用各家客户端登录态，为本地 Agent 接入 170+ 家模型额度，统一 OpenAI / Anthropic 接口，支持多账号路由、签到、余额与请求报表管理、长期记忆、智能模型选择，并可一键部署开源本地对话 / TTS / 生图 / 视频模型。

推荐理由：功能覆盖面极广，主打"零成本接入多模型"，但依赖复用客户端登录态，合规性与稳定性需自行评估，许可证亦未明确。

KnowifyLab/Understand-Anything

⭐ 97,180 · 🍴 8,257 · TypeScript · 更新于 2026-12-20 · MIT

"能教学的图谱胜过好看的图谱"：把任意代码库转成可探索、可搜索、可提问的交互式知识图谱，兼容 Claude Code、Codex、Cursor、Copilot、Gemini CLI 等。

推荐理由：以知识图谱替代纯文本检索来帮助 Agent 理解大型代码库，与当前"上下文工程"方向高度契合，开放 issue 数偏高，仍在快速迭代。

infiniflow/ragflow

⭐ 95,730 · 🍴 11,657 · Go · 更新于 2026-12-19 · Apache-2.0

RAGFlow 已演化为 Agent 原生数据库：一个从检索增强生成引擎成长为上下文基础设施的项目。

推荐理由：老牌 RAG 项目持续向"上下文引擎"转型，适合需要自建知识底座的团队；1,281 个开放 issue 说明社区活跃但问题积压较多。

cheaper-inference/OmniRoute

⭐ 95,290 · 🍴 15,216 · TypeScript · 更新于 2026-12-21 · MIT

每月约 118 亿免费 token：540 家服务商（其中 78 家提供免费额度）、311 个免费模型，统一为单个 OpenAI 兼容端点；支持智能路由、配额感知回退、缓存、token 压缩与密钥加密，MIT 开源，兼容 Claude Code、Codex、Cursor、Cline、Copilot。

推荐理由：把多 provider 的免费额度聚合到一个端点，路由与回退机制设计相对完整，是本周 fork 数最高的项目之一。

OpenMontageInc/OpenMontage

⭐ 90,028 · 🍴 12,333 · Python · 更新于 2026-12-18 · AGPL-3.0

用 AI Agent 创作与剪辑视频：开源视频生产系统，从脚本、动画到配音、剪辑与最终渲染，全部由自然语言提示驱动。

推荐理由：把多模态生成链路串成完整生产流水线，是榜单中少见的"端到端内容生产"项目；AGPL-3.0 许可证对商业使用有约束，需注意。

unclecode/crawl4ai

⭐ 89,244 · 🍴 9,352 · Python · 更新于 2026-12-18 · Apache-2.0

官方 Crawl4AI Cloud：面向 AI Agent 的托管爬取、抽取与搜索 API，提供免费 API key（每月 1,000 credits，无需绑卡）；本仓库即驱动该服务的 Apache-2.0 爬虫，支持自托管。

推荐理由：为 Agent 提供结构化网页数据的成熟方案，输出 Markdown 与 MCP 支持使其易于接入，云服务与开源自托管双轨并行。

cloudflare/security-audit-skill

⭐ 89,215 · 🍴 6,152 · JavaScript · 更新于 2026-12-17 · MIT

面向编码 Agent 的技能，用于多阶段安全审计，产出经独立验证、机器可读的发现结果。

推荐理由：由 Cloudflare 出品，强调"可验证、机器可读"的审计结论，适合接入 CI 流程做自动化安全检查，开放 issue 仅 36 个，维护状态健康。

bytedance/deer-flow

⭐ 86,652 · 🍴 12,320 · Python · 更新于 2026-12-21 · MIT

开源的长周期 SuperAgent 框架，能研究、编码与创作。借助沙箱、记忆、工具、技能、子 Agent 与消息网关，处理从数分钟到数小时的不同层级任务。

推荐理由：字节跳动开源的多 Agent 编排框架，围绕深度研究与长任务设计，适合作为复杂工作流的参考架构；1,121 个开放 issue 显示演进速度很快。

趋势洞察

  Skill 成为新的分发单元。榜单前四中有三个是"给 Agent 装技能"的项目，且横跨设计、工程、安全、代码理解等垂直领域。技能包比框架更轻、更容易被不同客户端复用，正在成为生态竞争的主战场。

  模型路由与成本优化持续高热。两个网关类项目合计超过 19 万 star，共同卖点是"统一 OpenAI 兼容接口 + 免费额度聚合 + 智能回退"。这反映出用户对多模型切换与推理成本的真实焦虑。

  上下文基础设施走向"Agent 原生"。RAGFlow 从 RAG 引擎转向上下文数据库，Understand-Anything 用图谱替代检索，crawl4ai 提供结构化数据入口——三者共同指向同一个问题：如何为 Agent 提供高质量、可管理的上下文。

关注建议

  优先试用 addyosmani/agent-skills。MIT 许可、跨客户端兼容、fork 数领先，投入产出比最高，可直接对照整理团队自己的技能规范。

  关注 cloudflare/security-audit-skill。由成熟厂商维护、issue 数量少、强调机器可读输出，是目前少数适合直接接入工程流水线的安全类 Skill。

  评估 OmniRoute 与 dsh-our-free-model 时保持谨慎。两者都主打免费多模型接入，但前者许可证清晰、机制透明；后者功能更全却依赖复用客户端登录态且未声明许可证，建议先在非生产环境验证合规性。
