![Research Helm · 拿来吧你｜主控定向、多源取证、反向审查、用户拍板、实施复测](assets/flow.svg)

# Research Helm · 拿来吧你

**主控式智能调研与持续迭代系统**　·　Agent Skill　·　v3.0.0

搜到一百个好案例，哪一个值得用在你的项目里？

Research Helm 先读你的项目，找到真正影响决定的问题。能自己查的自己查，只有答案会改变方向时才问你。最后交一张**带出处、反例、改法和验收标准的编号审查单**。你选哪项，就改哪项。

[单文件版](research-helm.txt) · [标准 Skill](skills/research-helm/SKILL.md) · [调研手册](skills/research-helm/references/search.md) · [方法来源](#十套方法如何落地)

## 现在就用

**聊天助手**　把 [research-helm.txt](research-helm.txt) 和你的项目一起发给 AI。也可以复制文件全文。

**支持 Agent Skills 的工具**　将 [research-helm](skills/research-helm) 整个目录放入工具的技能目录，保留 references 子目录。用 `research-helm` 调用，中文口令仍可说“先学再做”。

> 先学再做。读一下这个项目，查查同行怎么做、用户怎么说、哪些方法有反例。逐项告诉我哪里值得改，先给我审。

## 先问对，再去找

假设你说“想给图书馆加个积分榜”。主控先问：**希望更多人第一次借书，还是希望老读者持续回来？** 两个目标需要查不同的案例。如果现有材料已经回答，就跳过提问。

以“让老读者回来”为例，下面是模拟审查片段。真实任务还会附原始证据。

| 编号 | 取舍 | 如何验证 |
|---|---|---|
| 01 | 先核对读者从首次借阅到再次借阅的间隔 | 固定观察窗口，区分仍在借阅期与流失 |
| 02 | 小范围试验自愿订阅的书单提醒 | 比较复借与退订情况，保留无提醒组 |
| 03 | 暂缓公开排名 | 先验证参与意愿，排查只刷借阅次数的风险 |

> 采用 01，02 只做样稿，03 暂缓。下次刷新保留编号。

**四种深度**　快速处理小事，专业完成常规交付，深度比较选择，全面探索跨平台机会。明确说“直接做成品”可进入执行。需要先看方案时说“先审”。

## 十套方法如何落地

| 方法来源 | Research Helm 的做法 |
|---|---|
| [LangChain Open Deep Research](https://github.com/langchain-ai/open_deep_research) | 澄清目标后写研究任务书，让每条检索服务于一个决定 |
| [字节跳动 DeerFlow](https://github.com/bytedance/deer-flow/blob/main/backend/docs/RUN_INTERACTION_POLICY.md) | 由主控判断何时提问，识别空转和重复工作 |
| [GitHub Spec Kit](https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md) | 优先问影响大、又不确定的事 |
| [Superpowers](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) | 先读项目，再比较不同方案及代价 |
| [斯坦福 STORM](https://github.com/stanford-oval/storm) | 从不同使用者和相邻行业提出被遗漏的问题 |
| [Anthropic 多智能体研究](https://www.anthropic.com/research/multi-agent-research-system) | 分配互不重叠的任务，主控负责证据和取舍 |
| [中文 Requirement Clarify](https://github.com/mistprismlabs/claude-dev-skills/blob/main/requirement-clarify/SKILL.md) | 诊断需求成熟度，分开用户目标和最初想到的工具 |
| [ChatGPT Deep Research](https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt) | 可先审计划、限制来源、中途纠偏 |
| [字节跳动 BytedDeepsearch](https://github.com/bytedance/agentkit-samples/blob/main/skills/byted-deepsearch/SKILL.md) | 每轮根据新证据调整搜索，信息重复就收束 |
| [Deep Research Skill](https://github.com/lovensky1992-wk/deep-research) | 保留可复查的证据，让反方挑战推荐，再按同一标准复测 |

本项目独立编写，借鉴上述公开方法。无需安装这些项目，不代表官方合作、授权背书或性能等同。

<details>
<summary><strong>能力边界与复测办法</strong></summary>

- 搜索、视频、评论、并行研究和持久记录取决于宿主工具与授权。无对应工具时按可用材料分析。看到标题、评论数或搜索摘要都不算读过评论。
- 只读审查不修改原件。只有授权留档时才写入项目记录。分享项目前请自行清除私密材料。
- 换模型后试三次：只给模糊目标，看它是否问关键问题；给足材料，看它是否跳过重复追问；只批准一个编号，看它是否保持其余内容不动。
- 检查新版时用同一组输入比较旧版，再换一个新场景找副作用。查看具体失败，不用单次通过推断所有任务的效果。

</details>
