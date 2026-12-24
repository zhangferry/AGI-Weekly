# AGI 摸鱼周报 #29：这一次，开发者开始抵制 Claude 了

![](https://cdn.zhangferry.com/Images/x-cover.png)

## 📈 本周趋势

Anthropic 刚把新编程语言 Rattle 放上 GitHub，就有人提了个 PR，建议把代码全删了。标题只有两个词，叫「No Thanks」。到周四晚上，这条 PR 收到的赞已经超过 1.1 万个。提 PR 的人说自己起初只是开个玩笑，没想到这里成了开发者抵制 Claude 的地方。

翻到 Anthropic 的[公告](https://www.anthropic.com/news/expanding-safeguards-ai-research)，我就明白大家为什么生气了。新版 Opus 会拦下与大语言模型预训练相关的研究请求，Anthropic 自家用的研究模型却不受这项限制。Anthropic 的解释是，内部发现了能大幅降低训练成本的算法，还可以先保密、做测试。一旦公开，谁拿去训练什么模型，它就管不了了。

可站在写代码、发论文的人这边，问题恰好倒了过来。你可以拿我公开的成果去训练 Claude，轮到我想用 Claude 训练自己的模型，怎么就不行了？有人[退了订阅](https://verne.sh/goodbye-anthropic/)，有人在 Hacker News 上打听大家都换了什么工具。还有人干脆把 Anthropic 排除在授权名单之外，给这份新许可取名 MIT + NO CLAUDE，简称 MITNC。

## 🚀 产品与模型动态

### 🧰 Harness 工具更新

**Claude Code**：这周从 2.1.352 更新到 2.1.358。最重要的变化跟着 Opus 5.6 一起来的：多数套餐上新会话默认用 5.6，企业版默认关闭、需管理员开启；默认的 Opus 换成了一个要求数据留存的版本，想继续用 5.5 需要设置 `ANTHROPIC_DEFAULT_OPUS_MODEL`。

`/code-review --stack` 可以一次审查整个分支栈，结果按分支分组。设置文件支持对 MCP 工具的单个参数写 deny/ask 规则，来自 MCP server 的 skills 转为正式可用。Opus 4.1 在 Amazon Bedrock 上将于 2027 年 1 月 8 日退役，还在用的团队可以提前规划迁移。Windows 上自动模式对 Git Bash 里目标未写明的删除命令（先进入目录再删除全部内容）改为检查而不是直接放行。

Hacker News 上，有位连续订了一年 Max 的开发者问大家，离开 Claude Code 后都换了什么工具。有人连模型带客户端一起换，也有人想把自己用顺手的那套 skills 带过去。

**Codex**：0.180.0 带来了几项对脚本友好的改动：`codex exec` 和 `codex review` 支持 `--effort` 直接设置推理强度，本地运行还可用 `--verbosity` 和 `--reasoning-summary`；service tier、审批、联网搜索和记忆读取都能在 exec 命令里控制。符合条件的 `workspace-write` 会话默认启用自动审批审查。MCP 长任务可以跟踪到完成并在 TUI 显示实时进度，会话运行中也能新开会话或按名称恢复线程。自动上下文压缩现在会先算上输入文本，减少溢出。

**OpenCode**：桌面版 2.6.0 把底座从 Electron 换成 Rust 加 Rune，官方称启动快至 100 倍、安装包缩小最多 40%，同一套代码也能跑在浏览器里。插件系统改为零构建的纯 JavaScript，`.js` 文件加一份 `plugin.toml` 清单即可，支持热重载。长会话会在变慢变贵之前自动压缩，1M 上下文的 Claude 模型约在 367k token 处触发；子代理默认可以再派生子代理，嵌套从 1 层提到 2 层。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/model-opencode-260.png)

### 🧠 模型动态

**[Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)（Anthropic）**：两个模型的每 token 定价与上一代相同，上下文 100 万。Opus 5.6 按 Claude Code 更新日志为每百万 token 输入 4 美元、输出 20 美元，Sonnet 5.6 为 2 美元和 10 美元，后者成为 claude.ai 免费版默认模型。官方称因为 Opus 5.6 的能力而推迟了发布，以便先加强防护。基准成绩均为厂商口径：HN 评论摘录的系统卡汇总显示 AA Intelligence 为 65 分，高于 GPT-6.3 Astra 的 61 和 Gemini 4 Neon 的 59。直观演示里，限定十分钟在浏览器标签页搭一台能运行 Linux 桌面的虚拟机，Opus 5.6 五次成功三次，5.5 认为时间不够没有完成。

数据留存是这次发布最需要确认的一条：个人套餐（Free/Pro/Max/Ultra，含 Claude Code 里的使用）政策不变；企业可以拿到零数据留存，但仅限走 Claude Platform 或有客户团队的云平台，自助客户默认留存 30 天，可先经 Verification Portal 申请。

结构化输出的行为也变了：5.5 之后的模型不再保证输出符合 schema，可能编造缺失值、在数组第一项之后就截断、以 `schema_enforcement_failed` 的停止原因结束；带 schema 的请求只有在 `model` 或 `fallbacks` 里明确写了模型名才会在新模型上运行，用别名不会自动切换。升级前值得逐条对照自己的解析代码。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/model-opus-56.jpg)

**[Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash)（月之暗面）**：Kimi 第一个主打速度和成本的 Flash 型号，100 万 token 上下文，原生支持图片和视频输入。官方定位很克制：高并发的日常任务和对延迟敏感的场景，建议由 K3.1 Pro 负责编排拆解、Flash 作为子代理并行执行，并承认与前沿模型仍有差距。API 定价为每百万 token 输入 0.30 美元、输出 1.20 美元，缓存输入便宜 98%。它已适配华为昇腾 950DT 和平头哥 Zhenwu M890。API 和开放权重会在随后几周开放。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/model-kimi-k32.png)

**[Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)（Google）**：面向速度和高并发的新模型，官方称默认思考档位下与 Hydrogen 的智能持平、输出 token 少 40% 以上，内部实时代码测试中等档位成本降低 20% 到 30%。HN 讨论几乎被命名占满：元素名传达不出模型大小和档位，多人表示搞不清它在产品线里的位置。对大量并行子代理调用的团队，它是「够用且便宜」一档的候选，建议先用自己的任务对比。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/model-helium.png)

**[GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2)（OpenAI）**：把全双工架构扩展到了视频，模型能同时听、说、看，已成为 ChatGPT 付费用户的默认语音模型，API 同步开放。目前只有官方演示，未见独立评测。

## 📌 本周精选

### [2027 年，AI 将提速十倍](https://zhangferry.com/ai-10x-in-2027/)

**假如写代码快了十倍，一个需求从提出到上线，能快多少？**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/pick-elad-gil-2027.jpg)

这周翻译 Elad Gil 这篇文章时，我想到一个挺常见的场景。周一提的需求，原来得写三天代码，现在让 agent 来写，午饭前就能写完。可团队还是周三评审、周五发版。用户照样得等到周五。

Gil 讲了个工厂通电的例子。电线接进厂房，生产线还得重新排。今天用 AI 也有两段时差。模型有了新本事，得过一阵子大家才知道。等大家都知道了，团队真愿意为此重新分工，又得过一阵子。

他猜，到了 2027 年，科技公司可以临时叫来一整个由智能体组成的虚拟部门，活干完就解散。说到给这群智能体起名字，他倒有点着急了。明明想让大家放心把活交出去，怎么偏偏管它们叫「蜂群」？他一听，脑子里就是一窝谁也管不住的马蜂。

### [创建 Claude Code 的人：我们正在进入软件奇点](https://borischerny.com/ai/2026/12/21/software-singularity.html)

**Anthropic 合入的代码里 AI 占比已接近 100%，作者自己一年多没手写过一行代码。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/pick-boris-dots.png)

Boris Cherny 创建了 Claude Code 团队，这篇长文用「摩擦」串起软件史：从机器码与汇编，到高级语言，再到提示 AI，每降一个数量级，带来的不只是敲更少的字，还有更低的门槛和更广的用途。这一轮他给了几个数字：模型能独立完成的任务长度，按熟练工程师的工作时间计，从 2025 年 3 月的约五十分钟涨到现在的三十到四十小时；Claude Code 上线时，Anthropic 合入的代码里只有很低一位数百分比出自 Claude，如今接近百分之百。

文中的失败案例同样值得读：今年 3 月他发布了一个让 Claude 变得健忘的 bug，通过了所有人工和自动检查，事后把全部代码摆在一起复盘，Opus 4.6 仍然没发现，十周后发布的 4.7 才抓到。团队管理上他们放弃了长期路线图，第一份六个月路线图用了四到六个月完成，之后每份都定得更短，现在只定目标和共同的方法。

他没有回避限制：大型基础设施项目和需要跨团队协调的改动仍然很慢，很多时候卡在与非工程职能的协调上，引导模型产出正确、连贯、可用的系统也仍然费劲。当软件构建得比规划还快，软件奇点就到了。

### [谎言、该死的谎言与 AI 基准：用公开榜单做决策前，先读几条轨迹](https://hamel.dev/blog/posts/benchmarks/)

**给 Terminal-Bench 4 补上未写明的要求后，同一个模型的得分从 63% 涨到 89%。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/pick-hamel-cover.png)

Hamel Husain 把近期的基准审计结果汇成了一篇长文。Eugene Yan 在 NeurIPS 2026 的评测主题演讲里提到，给 Terminal-Bench 4 补上未写明的要求，同一个模型的得分从 63% 升到 89%；用同样的 agent 和评委把 LiveMCPBench 跑 23 次，得分在 58% 到 77% 之间摆动。

其他人发现了更实质的问题：Sankalp Shubham 把 SWE-bench Multimodal v2 里的图片全部去掉，分数几乎不变，说明这个基准没在测多模态；Vik Paruchuri 检查了几个人气 OCR 基准，找到评分器把正确答案判错、按格式而非内容打分等情况。

作者反对的只是一种用法：拿公开榜单替代自家评测做业务决策。建议很具体：公开榜单只用来粗筛和缩小试用范围；用之前读一小批 agent 轨迹，看每个任务是否被公平评分，很多基准作者公开了轨迹，不必自己重跑；为常用基准做一个简单的轨迹查看器就够了。文中列出了他们为 DeepSWE、OSWorld、GDPx 等做的查看器。

### [Gemini 4 Neon 写的代码不更好，但用户更少受挫、交付更多](https://devin.ai/blog/neon-vs-opus)

**两个模型基准打平，用户体验却差出一截。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/pick-devin-cover.jpg)

Gemini 4 Neon 和 Opus 5.5 在编码基准上得分相近，不少用户却说用 Neon 体验更好。Devin 团队做了线上对照：把一部分本该路由给 Opus 的会话随机分给 Neon。结果，换到 Neon 的用户明确受挫的会话少 9.4%，纠正 Devin 的次数少 7.5%，任务完成率也高 4.8%。

有意思的地方在于：Neon 并没有写出更好的代码。更多 Neon 会话走到了开 PR 这一步，但 PR 一旦提交，两个模型的合并率一样，彻底失败的占比也一样。差别在工作方式。重放「reviewer 已批准」的瞬间，Opus 十次里十次直接把 PR 放进合并队列，Neon 十次里八次先问一句；CI 日志过期时，Neon 十二次里十二次自己在本地复现那个检查，Opus 有九次停下来要授权。

Opus 仍有明显占优的地方：自发多跑 28% 的本地测试，前端视觉细节也更容易一遍过。基准量的是独自解题，生产还要量它是不是个好队友，Devin 已据此把许多原先交给 Opus 的任务改由 Neon 承担。

### [在手机上审查 Mac mini 里 coding agent 的工作](https://www.avanderlee.com/ai-development/review-coding-agent-work-mac-mini-phone/)

**审查 agent 的 UI 成果，不用再在聊天记录里翻截图、自己找哪里变了。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/pick-avanderlee.png)

iOS 开发者 Antoine van der Lee 的痛点很具体：agent 把截图贴进聊天，他得记住每条意见、自己去应用里点出变更，还被拴在桌前。他的做法是让 agent 在 Mac mini 上做完 UI 后发布一个可视化审查页，他在手机上打开，只看变更、点选元素写意见，一键批量发回，agent 收到后接着改，下一版落在同一个审查里。

他把这套流程做成了工具 AgentSnaps。agent 标记自己改了哪些元素，审查页只圈出这些元素、压暗其余，一个开关在前后版本间切换。点元素写意见时，agent 拿到的是屏幕、元素名和坐标框，不用猜「顶部那个按钮」是哪个；视频也能逐帧评论，agent 附带收到时间点和抽帧命令，可以自己去看那一帧。npm 装一次、装好配套 skill，之后只需在提示词末尾加一句「做完后用 AgentSnaps 给我一个审查」。

一行小改动不值得走审查页，聊天里贴张图就够；后端逻辑变更没有可见输出，也用不上这套流程。他明说没测过速度，收益在注意力：不用在脑子里攒意见，也不用自己去找哪里变了。

### [淘天 SRE Agent 实践：75% 的应用全托管，是怎么做到的？](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547548&idx=1&sn=5abd18a15a2e4a0998bef08a2794c37d)

**一个日均二三十万条告警的团队，把 75% 的应用全托管给了 SRE agent，双 11 盯盘事件的诊断正确率约 93%。**

淘天的背景是日均 25 到 30 万条告警，存量系统老化，人工值班难以为继。他们的 SRE Agent 按三层组织诊断能力：故障域技能、实例级诊断器、跨源取证，MCP 统一接入并保证每次调用留痕、可回放，避免工具职责不清导致过早收尾。模型侧对 Qwen 做了 SFT、DPO、GRPO 三阶段后训练，核心目标是让它学会找证据而不是编答案。

执行环节的保守做法值得借鉴：回滚、扩容这类操作交给一个 12 态的显式状态机，一步一态，模型插不上手，最终以业务指标确认恢复效果。实战数据是淘宝全链路压测累计的 1,411 个盯盘事件，2026 双 11 盯盘事件的诊断正确率约 93%。

这套做法有前提：它建立在大量内部监控和变更数据之上，多数团队没有这样的数据底座；但「证据链诊断加状态机执行」的拆法，任何想把 agent 放进值班流程的团队都可以参考。

## 💬 社区热议

### [Rattle 的第 27 号 PR，新增 0 行，删除 13,271,239 行](https://github.com/anthropics/rattle/pull/27/commits)

bond15 给这次提交起了个名字，叫 `fixed`（修好了）。PR 的说明起初也只有一句「祝你今天愉快」。最先来审代码的 [Claude Approvals](https://api.github.com/repos/anthropics/rattle/issues/comments/7848950818) 犯了难，改动涉及的文件超过了它能列出的上限，连清单都拿不全，没法审。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/comm-rattle-pr-27.png)

截至周四晚，这条 PR 收到了 超过 1.9 万个表情，在 [GitHub 公开 PR 的表情数排行](https://api.github.com/search/issues?q=is%3Apr%20sort%3Areactions-desc&per_page=5)里排第一。[bond15 后来补充说](https://api.github.com/repos/anthropics/rattle/pulls/27)，他研究形式化验证有十多年了。Rattle 用到的类型理论出自几位他认识的研究者，发布前却没人找他们聊过。这才是他介意的地方。至于 Anthropic 这几天惹的其他麻烦，他自己都不太清楚，评论区倒成了大家抗议、吐槽、玩梗的地方。

那份叫 [MITNC-1.0](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE) 的许可又是怎么回事？按照这份许可，别人可以复制、修改你的代码，拿去卖也行。唯独 Anthropic 和它的关联方被明确排除在外。你自己照样可以用 Claude Code 改代码，这并不授权 Anthropic 把代码留下来训练或评测模型。

接着，bakapiano 给 Rattle 提了[第 343 号 PR](https://github.com/anthropics/rattle/pull/343)，建议把 Anthropic 自己写的那部分代码换成 MITNC，还特意保留了「版权所有，Anthropic」那一行。他管这叫「对等的安全措施」。两条 PR 最后都关了，没有合并。Rattle 的代码还在，许可也没换。

周四晚，MITNC 又出了 [1.1 版](https://github.com/the-shop/mitnc/tree/v1.1)，名字里的 NC 从 No Claude 改成了 No Capture。新版按行为划线。比如，一家实验室用公开作品训练模型，限制公众用它做研究，却给内部模型放行，即使它不叫 Anthropic，也可能拿不到授权。

### [Claude 不肯写分词器，连整理家谱也会被拦？](https://news.ycombinator.com/item?id=50999227)

一位开发者让 Opus 5.6 写个分词器，得到的回答是「我没法给你那个分词器」。Anthropic 的公告里确实点名了大语言模型预训练用的分词器。可另一位用户只是照着现成的脚本[整理自家家谱](https://news.ycombinator.com/item?id=51000903)，也看到了同样的拦截提示。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/comm-tokenizer-hn.png)

评论里还有人说，查看 3D 渲染器的崩溃记录、照抄一张发票改个税号，也碰到过拒答。另一个人想给[自己的网站做安全审计](https://news.ycombinator.com/item?id=51002442)，Claude 让他先申请 Defense Access。[另一位用户](https://news.ycombinator.com/item?id=51027707)开通了 OpenAI 的 Daybreak 权限，做圣诞主题的 CTF 练习时，GPT-6.1 Sol 也拒绝了请求。这些都是用户自述，各自碰到的限制可能不同。

[大家从 Claude Code 迁到哪里去了？](https://news.ycombinator.com/item?id=51002896) 提问的人已经付了一年 Max 的订阅费，过去一直用得挺满意。最近几次规则调整后，他开始担心 Claude 写出来的代码是否安全。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/comm-migrate-hn.png)

有人换成了 Google Antigravity 搭配 Gemini Neon，有人把一半工作交给 Codex 和 GPT-6.3 Astra，看中的是语音模式。也有人在 OpenCode 里按任务切换模型，或是按用量付费，用 DeepSeek Flash 做日常开发。好几个人提到同一个打算，下次再想换模型，最好能把自己用顺手的工具和 skills 都留下来。

### [skills.sh 上超过 8,000 个恶意 agent skill，瞄准的是排行榜前排](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)

JFrog 安全团队发现超过 8,000 个 skill 借安装之机投放一个 Windows 窃密木马，更关键的是这场行动瞄准的是人们找 skill 的地方：攻击者从大量刚注册的 GitHub 账号发布 skill，让它们挤进 skills.sh 目录站的榜单前排，到报告发布时攻击仍在继续。

机制上有几个要点：skill 托管在免费的 surge.sh 子域上，名字是一串热门工具关键词用来钓搜索；skills 命令行工具可以从任何发布了目录索引的网站安装，不需要经过审核；压缩包里还夹带了没有任何声明的 node_modules 目录。这是对上一波「AI Hulud」攻击的升级：那次靠污染已有仓库的 agent 配置，这次直接经营分发渠道。装过第三方 skill 的团队建议按供应链事件处理：清点来源、检查压缩包内容、优先移除来源不明的 skill。

### [打开一个来路不明的文件夹，就可能在你确认前运行代码](https://pluto.security/blog/ai-ides-zero-click-rce/)

Pluto Security 的研究结论对日常开发很直接：在 Cursor、Google Antigravity 等 VS Code 系 AI IDE 里，打开一个不可信文件夹，就足以在编辑器询问「是否信任」之前运行攻击者的代码。漏洞出在 VS Code 的受限模式：内置的 JavaScript 调试器允许仓库指定一个程序，在文件夹打开时由编辑器启动，而没有检查这个文件夹是否可信。微软已修复（CVE-2026-70094），问题在于分支产品要自己合并上游修复，最新版 Antigravity 所基于的 VS Code 版本大约落后 40 个发行版。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/comm-pluto-rce.png)

研究点名的受影响产品包括 Cursor、Antigravity 和 Positron。在厂商跟进之前，文章的建议是：查清你的编辑器基于哪个 VS Code 版本（应用的 product.json 里有），把「我只是打开看看」当成「运行它」，不熟悉的仓库放到浏览器或一次性虚拟机里读。

## 🧩 开源社区

### [anthropics/rattle](https://github.com/anthropics/rattle)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/repo-card-rattle-v2.png)

Rattle 是 Anthropic 放上 GitHub 的研究预览：一门类 Rust 的依值类型语言，目标是把验证范围一直覆盖到处理器上运行的可执行文件字节。仓库三件套包括沿用 Rust MIR 与 Polonius 借用检查器的自举编译器、证明助手 AnTT（已批量重检 Lean Mathlib 超过 23 万条定理），以及用 Lean 和 AnTT 写的 x86 处理器与 Linux 进程形式模型，后者能从复位启动 4 核 Linux 并运行 GCC、nginx 甚至 Doom。动机写得很直白：当大部分代码由 LLM 来写时，形式化验证是保证正确与安全的关键技术。上线一周收到 32,700 多颗星。

限制同样写在明处：README 声明不维护、不接受贡献、未经安全审计，不能用于部署或验证不可信代码；自举需要 4 到 6 小时，仅支持无 glibc 的 x86-64 Linux；形式语义只定义在中间表示 MIR 上，源码到 MIR 这一段是被信任的。上线不到一天就有人找出「经验证的解析器」的三个 bug，恰好说明了证明只保证实现符合规格，不保证规格符合意图。

### [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/repo-card-best-practice-v2.png)

这个仓库把 Claude Code 的每个概念（subagents、commands、skills、hooks、MCP、插件、设置、记忆）整理成两份对照：一份最佳实践，一份仓库里实际生效的实现。还收录了 Boris Cherny 公开过的 tips，README 显示它持续用 Claude Code 自动更新。7.5 万颗星，本周新增 4,733 颗。

适合当 checklist 用：接手一个新项目或想系统梳理 `.claude` 目录配置时，照着它的概念表逐项过一遍，能快速发现漏配的权限规则和没利用上的 hooks。注意它面向英文读者，部分内容与官方文档的同步有先后，冲突时以 code.claude.com 的文档为准。

### [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/repo-card-reverse-api-v2.png)

给它一个网站和一个目标（比如「抓取 Apple 的全部职位」），浏览器访问并把网络流量录成 HAR，模型读流量后生成一份能用的 API 客户端，支持 Python、TypeScript、Go 等 9 种语言。浏览器可以自己开，也可以交给 Claude Code、Codex 这类 agent 驱动，省去手动开 DevTools 抄 cURL 再拼客户端的过程。

接入没有公开 API 的数据源时，这是个能当天上手的起点：`pip install reverse-api-engineer` 即装，agent 模式走浏览器 MCP。注意两点：加密依赖不再支持 Intel macOS 和 32 位 Windows；对目标站点使用前先确认其使用条款允许这类访问。9,301 颗星，本周新增 2,748 颗。

### [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/repo-card-cinetic-v2.png)

交给 coding agent 的动效设计 skill：给它一个发布影片、功能演示或产品讲解的 brief，Cinetic Studio 帮它写脚本、做动画、对着音乐剪辑、检查导出，交付物是影片加上可修改的代码，改一个词重渲一帧就能看效果。`npx skills add` 即装，也有 Codex 和 Claude Code 插件；本地渲染依赖 Python 3.10+ 和 FFmpeg，全量工具链还要装几个图像与字体库。给自己的项目做发布物料、想让 agent 全程代劳的开发者可以直接上手。周榜第一，本周新增 9,219 颗星。

### [openai/plugins](https://github.com/openai/plugins)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-24/repo-card-openai-plugins-v2.png)

OpenAI 官方的 Codex 插件示例合集：每个插件一份 `.codex-plugin/plugin.json` 清单，可选配 skills、MCP、agents、commands、hooks 等面。示例包括 Figma 的 Code to Canvas、Notion 的规划与知识捕获、build-ios-apps 和 build-macos-apps 的完整构建工作流，以及 Expo、Netlify 等。仓库里也放着默认 marketplace 的结构定义。

给 Codex 写插件，从这些示例改起最快；想理解一个插件能把 skills、MCP 服务器和 hooks 组合到什么程度，也在这些示例里。1.3 万颗星，本周新增 3,459 颗。

## ✉️ 关于周报

本周报的内容来自一套我自己打磨出的自动化采集工具。它维护着一份精选的活跃博主清单（覆盖 AI 工程、Agent 实战、产品动态等方向，主要集中在 X / Twitter），并定期抓取 HackerNews、Reddit 等社区以及 Anthropic、OpenAI、Cursor 等官方博客的更新。

每天采集一次，每条内容会按「洞见性、独特性、深挖价值」三个维度打分排序，算法筛出高分候选内容。周报会汇总近 7 天内容，再经过人工去重、剔除和把关，最终汇编成你看到的这期周报。整套流程是机器采集加人工筛选的结果。

完整归档与历史期数见 [GitHub 仓库](https://github.com/zhangferry/AGI-Weekly)

欢迎关注公众号「**AGI成长之路**」，后台点击进群交流，一起学习更多 AI 知识。

## 📜 往期推荐

- [AGI 摸鱼周报 #28：Skydive 来了，又要代替一批工作](http://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247492095&idx=1&sn=95482599a4978c00c292c20c68a37ca1&chksm=fc0ab468cb7d3d7e103bc7f4fb29e388579a09e0463deeb32c82f2e78130f7067b48c4ca74e5#rd)
- [AGI 摸鱼周报 #27：用模型最多的已经不是人，是 AI 自己](http://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247492069&idx=1&sn=14ebf7eac85b0de85741b406f0be23cf&chksm=fc0ab472cb7d3d643de1cf59e4425163fa0a96ea4e6d85c5e26a5be8db542c7d03116c914efc#rd)
- [AGI 摸鱼周报 #26：给 agent 的目标，可以再大 100 倍](http://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247492006&idx=1&sn=4963b76fc21ef23676fd44528d4988fd&chksm=fc0ab431cb7d3d27d4c6e067c6b76297fe315639e75f055b663b761f94ba4665760278b9cabe#rd)
