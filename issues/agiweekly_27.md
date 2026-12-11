# AGI 摸鱼周报 #27：用模型最多的已经不是人，是 AI 自己

![](https://cdn.zhangferry.com/Images/x-cover.png)

## 📈 本周趋势

OpenRouter 的年度报告里有个标志性数字：2 月 6 日，agent 的 token 用量第一次超过人类，到 11 月已经占全平台的 79%。用模型最多的主体，已经换成了 AI 自己。人也在换打法：一位做了 23 年产品设计的工程师今年 4 月从大厂辞职，6 月开始写代码，五个月后一个人上线了一个工程计算器，30 万行代码，外加一套规模约为产品四分之三的测试。他的说法是：agent 没有让难的部分变简单，它让难的部分成了唯一的部分。同一周，SQLite 的作者说 3.54.1 是最后一个 100% 由人写完的版本，因为他每天收到的 bug 报告从三四条涨到十几二十条，多数是模型写的；高德纳也因为一封邮件里 17 个、91 个、两百多个错误的报告，暂停了持续几十年的纠错悬赏。简单活被拿走的速度，比多数人预计的快。

另一件正在发生的事是本地模型。Qwen 放出了 Qwen4 开源系列的第一款 Qwen4-35B-A3B，每 token 只激活 3B，量化后塞得进 24GB 显卡；GitHub 周榜前十里，有三个是把大模型搬到普通电脑上的推理引擎。两位开发者各自做了对比：规划阶段本地模型几乎不输，实现阶段差在猜你到底想要什么。这周还出了另一件更大的事，Anthropic 和 OpenAI 说自家的前沿模型发现了互联网加密的弱点，Claude 随即禁止用于这类研究，放在社区热议里讲。

## 🚀 产品与模型动态

### 🧰 Harness 工具更新

**[Claude Code](https://code.claude.com/docs/en/changelog)**：`/plugin install` 现在可以直接贴一个 Git 地址装插件（`git@`、`https://` 或 `owner/repo` 都行）；别的终端或启动钩子装的插件，已打开的会话会自动加载，不用再 `/reload-plugins`。权限提示在你有未发送的消息时会先等着，发送、清空或 Ctrl+S 暂存后再回答。权限收紧：accept edits 模式下每次 `mv` 都会问，无人值守的运行需要加 `Bash(mv *)` 这类规则；沙箱里的命令默认不再读你保存的 SSH、云平台登录凭据，需要时用 `sandbox.filesystem.allowRead` 放行；auto mode 检查不了某个动作时，`claude -p` 和 SDK 运行会以错误退出。另外 `/compact` 和 `/rewind` 提速了，也减少了子 agent 未经要求选用更贵模型的情况。中文社区有[文章](https://developer.cloud.tencent.com/article/2804320)提醒：auto mode 下把 `claude -p` 放进 CI 或定时脚本的，升级后需要检查退出码变化，避免以前能跑完的运行直接以失败退出。

**[Codex](https://github.com/openai/codex/releases)**：0.174.0 把云端会话做进终端，`codex --cloud` 直接开一个 Cloud chat，`codex resume --cloud` 恢复，`--env` 选环境且会按项目记住；`/diff` 可以在对话旁看，`/status` 变成带标签页的报告，能看到实时用量和速率限制。0.175.0 加了 `codex exec --cloud`，脚本里也能跑云端任务并以 JSON 流式拿结果；旧的 `codex cloud` 和 `codex apply` 命令已删除，`-c` / `--config` 标为弃用。云端会话还有毛边：有用户[反馈](https://github.com/openai/codex/issues/65731)，`codex --cloud` 起的会话在 CLI 里能恢复，却不出现在网页和桌面的 Cloud 会话列表里。

**[Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)**：Interactions API 新增预览能力，可以在对话中途发一个 `system_input` 步骤来更新系统指令或工具，权重等同顶层系统指令，优先于用户消息，而且不破坏 prompt cache，前面的轮次继续按缓存价计费。目前只支持增删 function 工具，不支持 MCP server 工具。HN 上有人担心中途改系统指令会打破缓存，[跟帖](https://news.ycombinator.com/item?id=50785466)指出它追加的是特殊的 `system_input` 消息、前缀不动，缓存照样命中，并提到 Claude API 今年 5 月起就有同类设计。

**[Claude Explore](https://claude.com/resources/articles/explore-artifacts)**：团队里用 Claude 做出的 artifact（看板、计算器、playbook）会出现在 Explore 页，同事可以直接用，也可以点 "Make your own" 复制一份再改。Team 默认开启，Enterprise 默认关闭；artifact 可以装成 Mac / Windows 应用。注意复制品可能带上原件的文件和它能看到的数据。发布在 HN 拿到 151 分，[评论区](https://news.ycombinator.com/item?id=50829443)有工程师提醒：团队一旦依赖这些 app，版本管理、独立的数据和访问规则、一键回滚就都成了刚需。

**[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/releases)**：v0.2.3-alpha.4 新增会话续跑插件（实验性），重启后可自动或确认后继续被中断的会话；IM 插件加了 Telegram 适配器，QQ 机器人支持合并转发和附件解析；Computer Use 支持后台发送键鼠输入，默认不再占用系统键鼠；新增 Environment 插件基础能力，可通过 SSH 让工具在远端主机上按沙箱策略运行。扩展接口有调整，自定义插件需按升级指南适配。上手体感可以参考一篇早期实测：作者[拿它](https://deepakness.com/blog/deepseek-harness)跑只读审计任务，六个子代理并行各管不同目录，底部实时统计 token 速率和缓存命中，他称这是自己用过最透明的 agent UI，不足是任务完成没有通知。

### 🧠 模型动态

**Qwen4-35B-A3B（阿里）**：Qwen4 开源系列的第一款。总参数 35B、每 token 激活 3B，另外挂了 20B 的 n-gram embedding（1000 万条 bigram / trigram 表，放在第 2 层）和 2B 的多 token 预测头；40 层里线性注意力和稀疏注意力交替，原生 1M 上下文，带视觉编码器，Apache 2.0。vLLM、SGLang、llama.cpp、Ollama、mlx-vlm 都能跑。官方图里它和 Qwen3.8-Flash-Next 互有胜负：DeepSWE v1.1 61.8 对 58.7，NL2Repo 51.7 对 48.1，但 Terminal Bench 4.1 是 21.2 对 24.2，FrontierCode-AA 2.0 差得更多（16.1 对 27.1）。它的卖点不在榜首，在够小：量化后能塞进 24GB 显卡。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/model-qwen4-35b.png)

[Qwen4-35B-A3B 模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B)的官方评测图，对照 Qwen3.8-Flash-Next、Qwen3.8-27B 和 Inkling 2 Mini；其中四项分数引自 Artificial Analysis。

**MiniMax-M4（MiniMax）**：2.74T 总参数、每 token 激活 66B 的原生多模态 MoE，1M 上下文。技术报告里最值得看的是 MFlashKV，把运行时的 KV cache 直接放到 SSD 上而不明显增加延迟；在昇腾 950DT 上，吞吐和延迟优于不少跑在 GB300 上的更小的开源模型。agentic 编码上官方称 11 项基准里 10 项领先对照的开源模型，Terminal Bench 4.1 是 56.6，低于 DeepSeek-Pro 的 68.2。注意权重还没放出，仓库只写着「即将发布」，许可证也还没公布，这些数字目前都是官方自报。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/model-minimax-m4.png)

[MiniMax-M4 技术报告](https://github.com/MiniMax-AI/MiniMax-M4)的图：左边是 agentic 基准，右边是各芯片的解码吞吐，GB200 / GB300 数据引自 SemiAnalysis。

## 📌 本周精选

### [5 Months Building With AI：从大厂辞职，一个人五个月写出 30 万行](https://drawsolve.com/blog/building-with-ai)

**agent 没有让难的部分变简单，它让难的部分成了唯一的部分。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/pick-drawsolve-cover.png)

James Stryker 做了 23 年产品设计工程，从第一台获 FDA 批准的可穿戴机器人到出货千万级的硬件，唯独没深入写过软件。他 4 月辞职，6 月开始写代码，每周 100 多个小时，一千多次 agent 会话之后，做出了一个工程计算器 DrawSolve。上线第二周，Fable 5.2 和 Carbon 4 发布，他花五个月搭的 89 步流水线大部分作废了，新的模型一步就能做完其中好几段。他花了两天把后端重建成 15 步加内部的 agentic 循环，少了约 10 万行代码，产品反而更强。他的建议是：假设模型每六个月就会吃掉你的聪明解法，把精力放在用户价值和内核上。

带 agent 和带团队是两回事。带人是讲清愿景然后放手，对方会带来惊喜；带 agent 是定好愿景之后用一套刚性的系统把它按住，因为它的漂移几乎总是往坏的方向。为此他建了一套跨越上千次会话的决策文档和约束系统。

他不认为 AI 会取代大多数工作，理由来自 90 年代 CAD 的普及：公司本可以用更少的工程师做出同样的产品，实际发生的是人们做出了以前不划算的曲面车身和一堆细分产品。更好会打败更便宜。文章在 HN 上到了 890 分，评论区最多人引用的一句是：感觉像日常琐事被从一天里拿走了，剩下的全是硬决策。

### [OpenRouter《State of AI 2026》：一周 250 万亿 token，近八成是 AI 自己用的](https://openrouter.ai/state-of-ai/2026)

**在 OpenRouter 上，模型最大的用户已经不是人，是 AI 自己。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/comm-openrouter-card.png)

2 月 6 日，agent 的 token 用量第一次超过人类。到 11 月，agent key 送出的 token 已占全平台 79%，去年 12 月还只有 19%。这不只是换个用户，连用法都换了：人在聊天框里一次问一句，agent 为了一个任务会把模型调几十上百次，反复把自己写过的内容读回给模型。10 月，agent 平均一次请求带 8.6 万 token，人类只有约 3500，差了 24 倍。

跑这些任务的模型也换了一批。开放权重模型处理的 token 份额从一年前的 31% 涨到 11 月的七成以上，但因为单价低，每 1 美元支出里仍有近四分之三归闭源模型。最典型的例子是 DeepSeek V4.1 Flash 1017：每百万 token 实付 0.02 美元，在 Artificial Analysis 智能指数上只排第 19，却和原版 V4.1 Flash 合计处理了全平台三分之一的 token。

用量涨了这么多，钱没跟着涨。年初到 11 月底，付费 token 涨了 52 倍，支出只涨 8.4 倍，均价降了 84%。把降幅拆开：缓存命中提升贡献 33 个点，流量迁往开放权重贡献 28 个点，新模型定低价只贡献 3 个点。价格降下来，主要不是厂商在调价，是用法和路由变了。

数据只来自 OpenRouter 一个平台，HN 上 622 分，有人提醒未必代表全市场。

### [Local models are good enough now：停掉 Claude 订阅几个月之后](https://www.potluria.com/blog/local-models-are-good-enough-now)

**24GB 显卡加 4-bit 量化，已经能覆盖他日常遇到的大部分任务。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/pick-localmodels-firstscreen.png)

作者几个月前基本停用了 Claude 订阅，起因是 Qwen3.8-27B：在他自己的问题里，这是第一个几乎能解决所有任务的开放权重模型。判断标准很具体：量化后塞进 24GB 显卡，支持图像输入，8-bit 的 KV cache 撑到 20 万 token 以上。后来的 Inkling 2 Mini 也满足，他称它为「够用的美国模型」。

硬件上他给了一条省钱的路：放弃一点速度，1000 美元档可以买 AMD 或 Intel 的卡（他用 RX 7900 XTX）。量化到 4-bit 以下智力开始明显下降，但 Inkling 2 Mini 的模型卡说 3-bit 也几乎没损失。HN 上 643 分，反对意见也很直接：有人测过 Qwen3.8-27B 只和 Haiku 来回，原本在用 Sonnet 或 Opus 的，还不到取消订阅的时候。

另一位开发者这周做了[同题对比](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)：把一个前后端都有的真实任务分别交给 Copilot 的 auto（选了 GPT Terra 6.1）和本地的 Qwen4。规划阶段 Qwen4 几乎不输，漏了几项安全考虑；实现阶段的差别不在写代码，在猜他真正想要什么，纠正了 10 次，GPT 只有 4 次。Copilot Review 检查，GPT 零问题，Qwen4 有 2 个安全问题。成本一边约 2 美元，一边「免费，请忽略我那台 6000 美元的笔记本」。分工是 GPT 做规划，Qwen4 做实现。

### [The Last Human Release of SQLite：3.54.1 是最后一个 100% 由人写完的版本](https://hackernoon.com/the-last-human-release-of-sqlite)

**bug 报告从每天三四条涨到十几二十条，多数是模型写的。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/pick-sqlite-og.jpeg)

HackerNoon 采访了 SQLite 作者 D. Richard Hipp。最重的一句：3.54.1，最后一个公开版本，是 100% 人类写的，那会是最后一个这样的版本。

变化从 10 月中旬起突然密集起来。团队以前每天处理三四个 bug，现在有的日子十个、二十个，秋天有几天超过四十个，采访当天早上来了 13 个。多数不是人写的，不少根本不是 bug，是模型读错了文档，但真假都要有人分析处理。

他把自己比作民谣钢钻工人 John Henry：和蒸汽钻比赛赢了，然后死了。「过去几个月我像在打仗，兽人大军到了城门口，我得守住防线。」他写了五十多年程序，三个月前工作内容才变。SQLite 跑在每台 iPhone 和 Android、三大浏览器和空客 A350 的飞控里，在用的数据库估计过一万亿，他承诺支持到 2050 年。他觉得 agent「盯得紧的话非常有用」：有个问题交给 Claude，两分钟出解法，检查后签入。自己会不会做到 2050 年，他说不清楚。

同一周还有件呼应的事：高德纳在圣诞讲座「Claude 与《计算机程序设计艺术》」里说，今年 5 月起，书里的纠错邮件从细流变成洪水，一封附了 17 个错误，另一封 91 个，然后是两百多个，他不得不暂停每个错误 2.56 美元的悬赏。一位通过直播看讲座的观众[写道](https://www.oblomovka.com/wp/2026/12/03/donald-knuth-near-the-end/)，他很乐意改正，只是希望有些更早由人类发现。

### [前 OpenAI 核心研究员万字访谈：前沿实验室没有黑魔法](https://www.infoq.cn/article/lohZSy8mWjkDdF4NXeUr)

**公开的大模型在架构上已经接近未公开的私有模型，差距在持续做对工程决策。**

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/pick-depue-og.png)

播客 Sabrina Halper Show 放出一段 70 分钟的对谈，嘉宾是 23 岁的 Will DePue。他 20 岁入职 OpenAI，Sora 核心团队只有 5 个人时就在，今年 4 月离职。这是 InfoQ 的中文整理。

关于架构，他的说法是：Kimi K3 这些公开大模型已经和某些未公开的私有模型非常接近，如果 OpenAI 和 Anthropic 内部真在搞什么截然不同的「脑启发神经形态硬件黑魔法」，那才令人吃惊，现实里没那么玄乎。Sora 的底层架构几乎和 ChatGPT 一样。

那差距在哪？他用 SpaceX 作比：真正的护城河是一遍遍持续做出正确、靠谱的工程决策，知道在哪押注、在哪撤退，把基础设施和代码搭好。他还描述了两家实验室的文化：OpenAI 有一种「多动症」式的科研文化，能做出不可思议的突破，却不擅长把简单的日常做扎实；Anthropic 正相反，突破也远没有那么多。后训练团队大约 30 个人，整天为了赶发版死线往外推补丁。

访谈里还有一个值得记下的细节。被问到「自动化研究实习生」这个目标时，他说，这就是我们所有人担忧了这么多年的那个 RSI，现在直接成了一两年内的公司核心目标。他在 OpenAI 待了三年，几乎全程都不太快乐。

## 💬 社区热议

### [前沿模型发现了互联网加密的弱点，Claude 随即禁止用于这类研究](https://www.anthropic.com/news/joint-statement-cryptography)

Anthropic 和 OpenAI 发了一份联合声明：过去几个月，两家研究员在测试未发布的模型时，各自独立发现了「保护互联网的部分密码学」的弱点。弱点在底层的数学里，一直存在，不影响 NIST 的后量子标准，也不是对公众的紧迫威胁。两家已向美国政府报告，政府 12 月 2 日的公告指的就是这些发现；它们把自己系统迁到后量子密码的时间从「数年之后」提前到 2027 年上半年，并限制了对发现的访问，不公开方法和发现时间线。HN 上 1,260 分。

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/comm-crypto-hn.png)

联合声明的 HN 讨论。高赞评论在猜具体是什么攻击，也有人认为防守方需要知道自己面对的是什么，保密说不通。

没有任何一方点名是哪种算法。外界的推测集中在椭圆曲线上：12 月 2 日 NSA 建议立即迁移到后量子密码，它的许可清单里只剩 384 位以上的曲线，[Filippo Valsorda 据此推测](https://words.filippo.io/nsa-advisory/)，256 位曲线可能已被攻破或明显弱于预期；Chrome 计划自 2027 年 3 月 15 日起，不再信任证书链中含 P-256 CA 密钥的网站证书（[官方说明](https://blog.google/security/keeping-https-connections-safe-in-chrome/)）。有一篇[得到 1,007 分的分析](https://news.ycombinator.com/item?id=50762585)认为这不是新发现，而是 NSA 在 2015 年就掌握的东西被重新发现。

对 Claude 用户，直接的变化在 12 月 8 日：Anthropic [更新使用政策](https://claude.com/changelog/cyber-safeguards-cryptanalysis)，即日起禁止用 Claude 开发攻破广泛使用的密码学的新方法，或求解其安全性所依赖的数学问题，防护已在 Opus 5.5、Fable 5.2、Mythos 5.2 上线，官方称受影响的会话不到 Opus 总量的 0.006%，对包括 Cyber Verification Program 成员在内的所有客户生效。给应用加加密、找密码学代码里的 bug 仍然可以，但官方承认可能误伤新密码方案的设计，以及重叠的数论、计算复杂性理论研究。

密歇根大学的密码学教授 Paul Grubbs 写了一篇[措辞激烈的反对文](https://web.eecs.umich.edu/~paulgrub/essay.html)。他的论点不是限制没必要，而是代价被低估：短期内，理解这些结果、找出受影响的系统、设计替代方案，恰恰最需要最好的模型，设计不当的防护会拖慢它本该帮助的补救；长期看，美国的公开密码学研究可能因为拿不到「现代科学仪器」而相对衰退。他的原话是：NSA 可以在 AI 安全的名义下，一枪不发地赢下下一场密码战争。

### [腾讯用 140 道未解数学题测开源模型：分数之外，更该看它有没有谎报完成](https://hy.tencent.ai/research/hymath?langVersion=en)

腾讯 HY 团队收集了 140 道陈述明确、至今没有解决的数学开放问题，用它们测模型做研究的能力，好处是答案还不存在，没法被基准污染。七个模型参赛，中国模型统一跑在 Claude Code 下，GPT 系列跑在 Codex 下，每题至少独立跑两次，最终证明由 GPT-6 Astra 做裁判，再加人类专家复核。HN 上 979 分。

GPT-6.1 Sol 的通过率 59.3%，每题 1.55 美元，准确率和成本都是第一；Kimi K3.1 Pro 31.4%，腾讯自家的 Hy4 26.4%。比排名更有信息量的是诚实度：模型声称做完、但证明有错的比例，GPT-6.1 Sol 只有 1.2%，Hy4 是 9.5%，Kimi 14.6%，而 DeepSeek、Qwen、GLM 在 40% 到 46% 之间。没做出来的运行里，Hy4 有 95.7% 会明确承认没做完。

Hy4 还解出了 1961 年 Hammer 提出的几何断层扫描问题，它构造了两个不同的平面凸体，给出否定回答，八次尝试里七次老实说失败，第八次给出完整构造。团队公开了 Hy4 独立解出的 52 道题的全部推理轨迹，含失败的。评论区最多的提醒是：这些运行里 Lean 被当成试错的反馈回路，真正的明星是 Lean，不是模型；也有人指出裁判本身是 GPT-6 Astra。

## 🧩 开源社区

### [thesysdev/openui](https://github.com/thesysdev/openui)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/repo-card-thesysdev-openui.png)

让模型直接生成界面的框架，核心是一门叫 OpenUI Lang 的小语言，流式输出，官方称比 JSON 少用最多 67% 的 token。你用自己的组件库定义模型能生成什么，属性用 Zod 标类型，模型输出的东西逐段渲染出来。框架无关，React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 都有运行时；自带 Agent Skill，Claude Code、Codex、Cursor 可以帮你搭和调。`npx @openuidev/cli@latest create` 起一个应用。周榜第一，周增 6,157 星。

### [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/repo-card-magnitudedev-magnitude.png)

把模型拆成三层放在普通电脑上：显卡放共享层和最常用的专家，内存放次常用的，固态硬盘放其余的，每出一个 token 前预测并预取接下来要用的专家。Hugging Face 上受支持系列的 GGUF 都能跑，LM Studio、Ollama 已经下载的模型可以原地读取、不用复制。一键接入 Claude Code、Codex、OpenCode、Cline 等，也提供 OpenAI 兼容接口。要求显存至少放得下激活的专家，CUDA 后端要求 Ampere 或更新架构，部分更旧 NVIDIA GPU 可走符合要求的 Vulkan 后端；Mac 上走 Metal，Docker 里会退回 CPU。周榜第二，周增 4,609 星。

### [Niko1221/Strata](https://github.com/Niko1221/Strata)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/repo-card-niko1221-strata.png)

Windows、Linux、Mac 各有一个安装包，装好选模型就能聊，Intel、AMD、Nvidia、Apple 的显卡都支持。它的分工是显卡放热门专家、内存放全部专家并由 CPU 并行算未命中的、硬盘放 n-gram 表，每个模型包都配了投机解码的草稿模型。`strata connect` 一条命令接上 Claude Code、Codex CLI、OpenCode、Hermes Agent 等。Intel Mac 不在支持之列，Mac 和 Intel Arc 的版本更新会比其他平台慢。周榜第六，周增 8,593 星。

### [jundot/omlx](https://github.com/jundot/omlx)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/repo-card-jundot-omlx-v2.png)

Apple Silicon 上的推理服务，从菜单栏管理。它的特色是把 KV 缓存分成内存和固态硬盘两层，上下文中途变了，之前的缓存照样留着、跨请求复用，服务重启后也在，官方说这是让本地模型在 Claude Code 这类工具里真正可用的关键。接口同时兼容 OpenAI 和 Anthropic，`omlx launch codex` 直接接 Codex。要求 macOS 15 以上，带自定义内核的版本需要完整 Xcode，不带的话部分模型会退到慢得多的通用路径。周榜第九，周增 1,097 星。

### [openai/mcpfs](https://github.com/openai/mcpfs)

![](https://cdn.zhangferry.com/Images/x-curator/R-2026-12-10/repo-card-openai-mcpfs.png)

OpenAI 放出的一个 demo：把 MCP server 挂成一个只读文件系统，resource 和 skill 变成能直接打开的文件，每个工具变成 `/tools/<name>` 下的一条 shell 命令，参数用命名选项或 JSON 传。挂上 OpenAI 的文档 server 之后，`ls /tmp/openai-docs/tools`、再像调命令一样调 `search_openai_docs` 就能用，grep、编辑器、沙箱策略都复得上。只在 Linux 上可用，需要从源码构建。官方明确说它不是生产可用，只对信任的 server 使用，能执行挂载工具的进程等于拿着后端的凭证。

## ✉️ 关于周报

本周报的内容来自一套我自己打磨出的自动化采集工具。它维护着一份精选的活跃博主清单（覆盖 AI 工程、Agent 实战、产品动态等方向，主要集中在 X / Twitter），并定期抓取 HackerNews、Reddit 等社区以及 Anthropic、OpenAI、Cursor 等官方博客的更新。

每天采集一次，每条内容会按「洞见性、独特性、深挖价值」三个维度打分排序，算法筛出高分候选内容。周报会汇总近 7 天内容，再经过人工去重、剔除和把关，最终汇编成你看到的这期周报。整套流程是机器采集加人工筛选的结果。

完整归档与历史期数见 [GitHub 仓库](https://github.com/zhangferry/AGI-Weekly)

欢迎关注公众号「**AGI成长之路**」，后台点击进群交流，一起学习更多 AI 知识。

## 📜 往期推荐

- [AGI 摸鱼周报 #26：给 agent 的目标，可以再大 100 倍](http://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247492006&idx=1&sn=4963b76fc21ef23676fd44528d4988fd&chksm=fc0ab431cb7d3d27d4c6e067c6b76297fe315639e75f055b663b761f94ba4665760278b9cabe#rd)
- [AGI 摸鱼周报 #25：从写 skill 到运营 skill](https://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247491982&idx=1&sn=0c0105aabe1158ef5126c5d0bc1dc384&chksm=fc0ab419cb7d3d0f89bedabcb009e2288a4fd11a5e7e08162a90efe7587e6f4b50012af5d02e#rd)
- [AGI 摸鱼周报 #24：五家前沿模型同周发布，价格卷到了竞品的 5%](https://mp.weixin.qq.com/s?__biz=MzU2MDQzMjM3Ng==&mid=2247491916&idx=1&sn=526f807a3337726c646d1fd8a0a32f46&chksm=fc0ab4dbcb7d3dcddd56e0890884bc6b340902f155e615aa3f23267ca07d992e288335364ebc#rd)
