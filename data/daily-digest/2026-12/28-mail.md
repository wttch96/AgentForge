# 每日日报 2026-12-28

## HTML 正文

<p style='color:#888;font-size:12px'>数据来源：GitHub Search · 近 7 天活跃仓库 · 共 10 个 · 生成模型 deepseek-chat</p><style>
  .daily-report { font-family: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif; color: #1f2937; line-height: 1.7; max-width: 760px; margin: 0 auto; }
  .daily-report h2 { font-size: 19px; color: #12335c; border-left: 4px solid #12335c; padding-left: 10px; margin: 28px 0 14px; }
  .daily-report h3 { font-size: 16px; color: #1a4b8c; margin: 18px 0 6px; }
  .daily-report a { color: #1a4b8c; text-decoration: none; }
  .daily-report .meta { font-size: 13px; color: #5b6b7f; margin: 2px 0 6px; }
  .daily-report .desc { font-size: 14px; color: #374151; margin: 4px 0; }
  .daily-report .reason { font-size: 14px; color: #1f2937; background: #f4f7fb; border-left: 3px solid #9db8d8; padding: 8px 12px; margin: 6px 0 4px; }
  .daily-report .repo { border-bottom: 1px solid #e5ebf2; padding-bottom: 12px; margin-bottom: 6px; }
  .daily-report .insight li, .daily-report .watch li { margin-bottom: 8px; font-size: 14px; }
</style>

<div class="daily-report">

  <h2>今日概览</h2>
  <p>本周榜单呈现出鲜明的“Skill 化”特征：前十名中有半数以上是以 Agent Skill / 技能包形态交付的项目，覆盖社交情报、写作去痕、营销增长与科学研究等垂直场景，说明生态正从“造 Agent 框架”转向“给 Agent 装能力”。与此同时，上下文工程（token 压缩、实时文档注入）与浏览器/终端自动化等基础设施类项目热度居高不下，反映出开发者对“更省 token、更可靠执行”的普遍诉求。榜单头部项目 star 数普遍在 5 万以上，且多为近一年内新建仓库，竞争已进入白热化阶段。</p>

  <h2>Top 仓库榜单</h2>

  <div class="repo">
    <h3><a href="https://github.com/mvanhorn/last30days-skill">mvanhorn/last30days-skill</a></h3>
    <p class="meta">⭐ 88,151 · 🍴 7,833 · Python · 最近更新 2026-12-27</p>
    <p class="desc">描述：号称排名第一的 Agent 社交搜索引擎。一个可在 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 来源上调研任意主题的 AI Agent 技能。</p>
    <p class="reason">推荐理由：把多源社交数据检索封装成标准 Agent Skill，配合 MCP、Claude Code、Cursor 等多端兼容，是目前“情报类技能”中覆盖面最广的一个，适合做舆情与竞品调研。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/blader/humanizer">blader/humanizer</a></h3>
    <p class="meta">⭐ 85,019 · 🍴 6,788 · Python · 最近更新 2026-12-24</p>
    <p class="desc">描述：一个用于去除文本中 AI 生成痕迹的 Agent 技能。</p>
    <p class="reason">推荐理由：切中“AI 味”这一真实痛点，实现轻量、开箱即用，可嵌入写作与内容生产流水线；单点功能做到 8 万 star，也说明工具型 Skill 的爆发力。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/headroomlabs-ai/headroom">headroomlabs-ai/headroom</a></h3>
    <p class="meta">⭐ 82,678 · 🍴 6,580 · Python · 最近更新 2026-12-26</p>
    <p class="desc">描述：在工具输出、日志、文件与 RAG 分块进入 LLM 之前进行压缩。编码 Agent 可减少约 20% token，JSON 可减少 60–95%，答案质量不变。提供库、代理与 MCP Server 三种形态。</p>
    <p class="reason">推荐理由：直击上下文窗口与成本瓶颈，同时提供 SDK、Proxy 与 MCP 三种接入方式，落地门槛低；437 个 open issue 也提示项目仍在快速演进，接入前建议评估稳定性。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/code-yeongyu/oh-my-openagent">code-yeongyu/oh-my-openagent</a></h3>
    <p class="meta">⭐ 71,649 · 🍴 5,858 · TypeScript · 最近更新 2026-12-28</p>
    <p class="desc">描述：OmO——在提示词中输入“mass ulw”关键词，即可成为图工程（graph engineering）的主宰。</p>
    <p class="reason">推荐理由：以 TUI 与编排（orchestration）为核心，兼容 Claude、Codex、Gemini 等多个模型后端，属于 Agent 编排层的探索型项目；描述偏口号化，实际能力需结合仓库文档验证，近 2400 个 open issue 值得留意。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/coreyhaines31/marketingskills">coreyhaines31/marketingskills</a></h3>
    <p class="meta">⭐ 68,867 · 🍴 10,324 · JavaScript · 最近更新 2026-12-25</p>
    <p class="desc">描述：面向 Claude Code 与 AI Agent 的营销技能集，覆盖 CRO、文案写作、SEO、数据分析与增长工程。</p>
    <p class="reason">推荐理由：fork 数在榜单中最高，说明其被大量二次定制使用；把营销工作流拆成 skill.md 规范，适合增长团队快速搭建自动化内容与投放流程。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/upstash/context7">upstash/context7</a></h3>
    <p class="meta">⭐ 67,040 · 🍴 3,434 · TypeScript · 最近更新 2026-12-25</p>
    <p class="desc">描述：Context7 平台——为 AI Agent 提供保持最新的文档。</p>
    <p class="reason">推荐理由：以 MCP Server 形态解决“模型知识过时”问题，是 vibe coding 场景中被广泛引用的文档注入方案，接入简单、生态兼容性好。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/crewAIInc/crewAI">crewAIInc/crewAI</a></h3>
    <p class="meta">⭐ 62,318 · 🍴 9,676 · Python · 最近更新 2026-12-27</p>
    <p class="desc">描述：用于编排角色扮演式自主 AI Agent 的框架。通过协作智能让多个 Agent 无缝协同，处理复杂任务。</p>
    <p class="reason">推荐理由：榜单中资历最老的多智能体框架之一（2023 年创建），生态成熟、案例丰富，适合需要多角色协作的复杂任务编排；open issue 较多，建议关注官方版本节奏。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/K-Dense-AI/scientific-agent-skills">K-Dense-AI/scientific-agent-skills</a></h3>
    <p class="meta">⭐ 61,930 · 🍴 5,395 · Python · 最近更新 2026-12-21</p>
    <p class="desc">描述：把任意 AI Agent 变成“AI 科学家”。面向科学的 Agent Skills 库，宣称被全球 25 万+ 科研人员使用，提供 177 个经过验证的即用技能与 100+ 科学数据库，覆盖生物、化学、医学与药物发现，兼容 Cursor、Claude Code、Codex 等。</p>
    <p class="reason">推荐理由：垂直领域技能库的代表作，把生信、化学信息学等专业能力标准化封装，对科研场景的 Agent 落地有较高参考价值。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/aaif-goose/goose">aaif-goose/goose</a></h3>
    <p class="meta">⭐ 58,286 · 🍴 6,852 · Rust · 最近更新 2026-12-25</p>
    <p class="desc">描述：一个开源、可扩展的 AI Agent，不止于代码补全——可用任意 LLM 完成安装、执行、编辑与测试。</p>
    <p class="reason">推荐理由：Rust 实现、支持 ACP 与 MCP，定位本地可执行型 Agent，适合希望把 Agent 能力从“建议”推进到“动手执行”的开发者。</p>
  </div>

  <div class="repo">
    <h3><a href="https://github.com/vercel-labs/agent-browser">vercel-labs/agent-browser</a></h3>
    <p class="meta">⭐ 56,931 · 🍴 3,933 · Rust · 最近更新 2026-12-26</p>
    <p class="desc">描述：面向 AI Agent 的浏览器自动化 CLI。</p>
    <p class="reason">推荐理由：由 Vercel Labs 出品、Rust 编写，为 Agent 提供标准化的浏览器操作入口，是补齐“网页交互”环节的基础设施型项目；仓库未提供 topics，生态定位需进一步查看文档。</p>
  </div>

  <h2>趋势洞察</h2>
  <ul class="insight">
    <li><strong>Skill 化交付成为主流：</strong>榜单头部集中了社交搜索、写作去痕、营销增长、科学研究等技能包，且普遍兼容 Claude Code、Cursor、Codex 与 MCP，说明“标准化技能分发”正在取代“各自造轮子”。</li>
    <li><strong>上下文工程是刚需：</strong>headroom 的 token 压缩与 context7 的实时文档注入同时上榜，反映出成本控制与知识新鲜度已成为 Agent 落地的两个核心瓶颈。</li>
    <li><strong>执行层向 Rust 迁移：</strong>goose 与 agent-browser 均以 Rust 实现，强调本地执行与浏览器自动化，Agent 正从“对话助手”走向“可动手的运行时”。</li>
  </ul>

  <h2>关注建议</h2>
  <ul class="watch">
    <li><strong>headroomlabs-ai/headroom：</strong>若你的 Agent 流程存在长日志、大 JSON 或 RAG 分块，优先试用其 MCP Server 形态，可快速验证 token 节省效果。</li>
    <li><strong>upstash/context7：</strong>做 vibe coding 或依赖快速迭代框架的团队，接入成本低、收益直接，适合作为本周首个试点。</li>
    <li><strong>coreyhaines31/marketingskills：</strong>增长与内容团队可参考其 skill.md 组织方式，fork 数最高意味着社区定制案例充足，便于二次改造。</li>
  </ul>

</div>

## 纯文本正文

数据来源：GitHub Search · 近 7 天活跃仓库 · 共 10 个 · 生成模型 deepseek-chat

  今日概览

  本周榜单呈现出鲜明的“Skill 化”特征：前十名中有半数以上是以 Agent Skill / 技能包形态交付的项目，覆盖社交情报、写作去痕、营销增长与科学研究等垂直场景，说明生态正从“造 Agent 框架”转向“给 Agent 装能力”。与此同时，上下文工程（token 压缩、实时文档注入）与浏览器/终端自动化等基础设施类项目热度居高不下，反映出开发者对“更省 token、更可靠执行”的普遍诉求。榜单头部项目 star 数普遍在 5 万以上，且多为近一年内新建仓库，竞争已进入白热化阶段。

  Top 仓库榜单

  
    mvanhorn/last30days-skill

    ⭐ 88,151 · 🍴 7,833 · Python · 最近更新 2026-12-27

    描述：号称排名第一的 Agent 社交搜索引擎。一个可在 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 来源上调研任意主题的 AI Agent 技能。

    推荐理由：把多源社交数据检索封装成标准 Agent Skill，配合 MCP、Claude Code、Cursor 等多端兼容，是目前“情报类技能”中覆盖面最广的一个，适合做舆情与竞品调研。

  

  
    blader/humanizer

    ⭐ 85,019 · 🍴 6,788 · Python · 最近更新 2026-12-24

    描述：一个用于去除文本中 AI 生成痕迹的 Agent 技能。

    推荐理由：切中“AI 味”这一真实痛点，实现轻量、开箱即用，可嵌入写作与内容生产流水线；单点功能做到 8 万 star，也说明工具型 Skill 的爆发力。

  

  
    headroomlabs-ai/headroom

    ⭐ 82,678 · 🍴 6,580 · Python · 最近更新 2026-12-26

    描述：在工具输出、日志、文件与 RAG 分块进入 LLM 之前进行压缩。编码 Agent 可减少约 20% token，JSON 可减少 60–95%，答案质量不变。提供库、代理与 MCP Server 三种形态。

    推荐理由：直击上下文窗口与成本瓶颈，同时提供 SDK、Proxy 与 MCP 三种接入方式，落地门槛低；437 个 open issue 也提示项目仍在快速演进，接入前建议评估稳定性。

  

  
    code-yeongyu/oh-my-openagent

    ⭐ 71,649 · 🍴 5,858 · TypeScript · 最近更新 2026-12-28

    描述：OmO——在提示词中输入“mass ulw”关键词，即可成为图工程（graph engineering）的主宰。

    推荐理由：以 TUI 与编排（orchestration）为核心，兼容 Claude、Codex、Gemini 等多个模型后端，属于 Agent 编排层的探索型项目；描述偏口号化，实际能力需结合仓库文档验证，近 2400 个 open issue 值得留意。

  

  
    coreyhaines31/marketingskills

    ⭐ 68,867 · 🍴 10,324 · JavaScript · 最近更新 2026-12-25

    描述：面向 Claude Code 与 AI Agent 的营销技能集，覆盖 CRO、文案写作、SEO、数据分析与增长工程。

    推荐理由：fork 数在榜单中最高，说明其被大量二次定制使用；把营销工作流拆成 skill.md 规范，适合增长团队快速搭建自动化内容与投放流程。

  

  
    upstash/context7

    ⭐ 67,040 · 🍴 3,434 · TypeScript · 最近更新 2026-12-25

    描述：Context7 平台——为 AI Agent 提供保持最新的文档。

    推荐理由：以 MCP Server 形态解决“模型知识过时”问题，是 vibe coding 场景中被广泛引用的文档注入方案，接入简单、生态兼容性好。

  

  
    crewAIInc/crewAI

    ⭐ 62,318 · 🍴 9,676 · Python · 最近更新 2026-12-27

    描述：用于编排角色扮演式自主 AI Agent 的框架。通过协作智能让多个 Agent 无缝协同，处理复杂任务。

    推荐理由：榜单中资历最老的多智能体框架之一（2023 年创建），生态成熟、案例丰富，适合需要多角色协作的复杂任务编排；open issue 较多，建议关注官方版本节奏。

  

  
    K-Dense-AI/scientific-agent-skills

    ⭐ 61,930 · 🍴 5,395 · Python · 最近更新 2026-12-21

    描述：把任意 AI Agent 变成“AI 科学家”。面向科学的 Agent Skills 库，宣称被全球 25 万+ 科研人员使用，提供 177 个经过验证的即用技能与 100+ 科学数据库，覆盖生物、化学、医学与药物发现，兼容 Cursor、Claude Code、Codex 等。

    推荐理由：垂直领域技能库的代表作，把生信、化学信息学等专业能力标准化封装，对科研场景的 Agent 落地有较高参考价值。

  

  
    aaif-goose/goose

    ⭐ 58,286 · 🍴 6,852 · Rust · 最近更新 2026-12-25

    描述：一个开源、可扩展的 AI Agent，不止于代码补全——可用任意 LLM 完成安装、执行、编辑与测试。

    推荐理由：Rust 实现、支持 ACP 与 MCP，定位本地可执行型 Agent，适合希望把 Agent 能力从“建议”推进到“动手执行”的开发者。

  

  
    vercel-labs/agent-browser

    ⭐ 56,931 · 🍴 3,933 · Rust · 最近更新 2026-12-26

    描述：面向 AI Agent 的浏览器自动化 CLI。

    推荐理由：由 Vercel Labs 出品、Rust 编写，为 Agent 提供标准化的浏览器操作入口，是补齐“网页交互”环节的基础设施型项目；仓库未提供 topics，生态定位需进一步查看文档。

  

  趋势洞察

  
    Skill 化交付成为主流：榜单头部集中了社交搜索、写作去痕、营销增长、科学研究等技能包，且普遍兼容 Claude Code、Cursor、Codex 与 MCP，说明“标准化技能分发”正在取代“各自造轮子”。

    上下文工程是刚需：headroom 的 token 压缩与 context7 的实时文档注入同时上榜，反映出成本控制与知识新鲜度已成为 Agent 落地的两个核心瓶颈。

    执行层向 Rust 迁移：goose 与 agent-browser 均以 Rust 实现，强调本地执行与浏览器自动化，Agent 正从“对话助手”走向“可动手的运行时”。

  

  关注建议

  
    headroomlabs-ai/headroom：若你的 Agent 流程存在长日志、大 JSON 或 RAG 分块，优先试用其 MCP Server 形态，可快速验证 token 节省效果。

    upstash/context7：做 vibe coding 或依赖快速迭代框架的团队，接入成本低、收益直接，适合作为本周首个试点。

    coreyhaines31/marketingskills：增长与内容团队可参考其 skill.md 组织方式，fork 数最高意味着社区定制案例充足，便于二次改造。
