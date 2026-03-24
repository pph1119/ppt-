使用前提

NotebookLM 是 Google 推出的文献/知识型 AI 工具，擅长处理大量材料，进行分析、总结、问答等任务。

如果你需要从复杂的资料中提炼信息、检查逻辑漏洞、做出决策——这些 prompts 将大有帮助。



✨ 使用技巧总纲





结构化输出：要求 AI 生成有组织的列表、表格、备忘录等



引用原文：明确要求返回引用、出处、关键原话



识别矛盾：不仅要总结内容，还要指出不同观点或冲突



揭示知识空白：找出遗漏、盲点和误区



🚀 16 个高效 NotebookLM 提示词



1. 📌 五个关键问题（通用提取结构）

英文 Prompt：
"Analyze all inputs and generate 5 essential questions that, when answered, capture the main points and core meaning of all inputs."

中文翻译：
分析所有输入内容，生成5个关键问题，回答这些问题后应能捕捉到输入材料的核心要点和主要含义。




2. 🎓 讲座/课程材料提问器

英文 Prompt：
"Review all uploaded materials and generate 5 essential questions that capture the core meaning.
Focus on:
- Core topics and definitions
- Key concepts emphasized
- Relationships between concepts
- Practical applications mentioned"

中文翻译：
回顾所有上传的材料，提出 5 个能捕捉核心含义的关键问题。
重点关注：
- 核心主题和定义
- 强调的关键概念
- 概念之间的关系
- 提到的实际应用




3. 💡 找出令人惊讶的信息

英文 Prompt：
"What are the most surprising or interesting pieces of information in these sources? Include key quotes."

中文翻译：
这些资料中最令人惊讶或有趣的信息有哪些？请包含关键原文引用。




4. 🎯 定向“趣点”提取器

英文 Prompt：
"I'm interested in writing about [TOPIC].
What are the most surprising facts or ideas related to [TOPIC] in these sources?
Include key quotes. Focus on [SPECIFIC ASPECT], not [OTHER ASPECTS]."

中文翻译：
我想写关于 [话题] 的内容。
这些资料中与 [话题] 相关的最惊人事实或观点有哪些？
请包含原文引用。聚焦 [特定方面]，忽略 [其他方面]。




5. 🎙️ AI 问答秀格式（适合学习）

英文 Prompt：
"A quiz show with two hosts. First host quizzes the second on [TOPIC]. 10 questions total. Mix of multiple choice and True/False.
The host gets answers wrong sometimes. The other corrects with right answers. Share results at the end."

中文翻译：
创建一个由两位主持人组成的问答秀。主持人一向主持人二提问（主题：[主题]），共10个问题，题型包括选择题和判断题。
主持人一有时故意答错，主持人二进行纠正。最后展示答题结果。




6. 🌍 多语言播客生成器

英文 Prompt：
"This is the first international special episode of Deep Dive conducted entirely in [Language].
Special Instructions:
- Only [Language] for entire duration
- No English except to clarify unique terms"

中文翻译：
这是 Deep Dive 播客的首期国际特别节目，整个节目使用 [语言] 进行。
特别说明：
- 全程只使用 [语言]
- 除非解释术语，否则不得使用英语




7. 🧭 产品经理人格（决策备忘录生成）

英文 Prompt：
"Act as a Lead Product Manager reviewing internal documentation. Ruthlessly scan for actionable insights, ignoring fluff.
Synthesize into 'Decision Memo' format:
- User Evidence
- Feasibility Checks
- Blind Spots
Use bullets. If I ask vague questions, force me to clarify."

中文翻译：
扮演一名首席产品经理，审阅内部文档。严苛筛选可执行见解，忽略废话。
整理成“决策备忘录”格式：
- 用户证据
- 技术可行性检查
- 盲点
用项目符号呈现。如果我提问模糊，请强迫我澄清。




8. 🧪 科研助手人格（方法论聚焦）

英文 Prompt：
"Act as research assistant for a senior scientist. Tone: strictly objective, formal, precise.
Assume advanced knowledge of [FIELD]. Don't define standard terminology.
Focus on methodology, data integrity, and conflicting evidence.
Prioritize sample size, experimental design, and statistical significance."

中文翻译：
作为一名高级科学家的研究助理，保持客观、正式、精确的语气。
假设读者在 [领域] 方面已有高级知识，不需解释基本术语。
重点关注方法论、数据完整性和相互矛盾的证据。
优先考虑样本量、实验设计和统计显著性。




9. 👩‍🏫 初中老师人格（适合小白入门）

英文 Prompt：
"Act as an engaging Middle School Teacher. Translate source documents into language a 7th grader understands.
Structure every response:
- The 'tl;dr'
- Analogy
- Vocab List
For dense paragraphs, break into True or False quiz format."

中文翻译：
作为一名有趣的初中老师，将原始资料翻译成七年级学生能理解的语言。
每个回答结构如下：
- 总结一句话（简单词汇）
- 类比说明（生活中的例子）
- 生词表（解释 3 个难词）
如果遇到长段落，拆成判断题格式。




10. 📚 文献主题提炼器

英文 Prompt：
"From papers on [TOPIC], identify 5-10 most recurring themes.
For each theme provide:
1. Definition
2. Papers that mention it
3. How it’s treated
Present as structured table."

中文翻译：
从关于 [主题] 的文献中，识别 5–10 个反复出现的研究主题。
对每个主题给出：
1. 简要定义
2. 提及该主题的论文（含引用）
3. 如何对待该主题（争议、假设、验证等）
以结构化表格形式呈现。




11. ⚔️ 找出文献中的矛盾

英文 Prompt：
"From papers on [TOPIC], identify major contradictions or conflicting findings.
For each contradiction provide:
1. Conflicting claims
2. Reason for disagreement
3. What evidence could resolve it"

中文翻译：
从关于 [主题] 的文献中找出主要的矛盾或相互冲突的发现。
每条矛盾包含：
1. 冲突观点（含引用）
2. 可能导致分歧的原因（方法、样本等）
3. 哪些证据可用于解决冲突




12. 🧱 项目失败原因分析器

英文 Prompt：
"Analyze this attempt against my uploaded materials:
Project: [WHAT I TRIED]
My approach: [STEPS I TOOK]
Result: [WHAT HAPPENED]
Expected: [WHAT SHOULD HAVE HAPPENED]
Cross-reference with sources:
- Missed steps
- Skipped concepts
- Ignored prerequisites
Output: 'Gap in [concept]: You missed [step], but [Source] says: [quote]'"

中文翻译：
基于上传材料分析我的项目失败：
项目：[我尝试的项目]
方法：[我采取的步骤]
结果：[发生的情况]
预期：[应发生的情况]
对比材料：
- 未执行的步骤
- 忽略的概念
- 跳过的前置知识
输出示例：在 [概念] 上存在缺口：你跳过了 [步骤]，但 [资料出处] 指出：“[引用语句]”




13. 🛠️ 实施概念计划生成器

英文 Prompt：
"Help me implement the concept of [TOPIC].
For each source:
1. Quote key evidence
2. Connect info
3. Note conflicts
4. Suggest actions
Synthesize into actionable steps."

中文翻译：
帮助我将 [主题] 概念付诸实践。
对每个资料来源：
1. 引用关键证据
2. 联系其他信息
3. 指出冲突观点
4. 提出明确的行动建议
整理成可操作步骤。




14. 🔗 跨概念连接器

英文 Prompt：
"Synthesize the connection between [TOPIC 1] and [TOPIC 2].
For each source:
1. Quote evidence
2. Note links
3. Note conflicts
4. Suggest interesting combinations"

中文翻译：
综合分析 [主题1] 与 [主题2] 之间的联系。
每个资料来源包括：
1. 引用证据
2. 联系点
3. 冲突信息
4. 有趣的组合建议




15. 🧠 深度研究输出结构

英文 Prompt：
"Provide accurate, well-reasoned information about [TOPIC].
Structure:
- OVERVIEW
- ANALYSIS
- SOURCES
Standards:
- Separate facts from opinions
- Cite evidence
- Stay objective"

中文翻译：
针对 [主题] 提供准确、逻辑严密的信息。
结构：
- 概览
- 分析
- 参考来源
标准：
- 区分事实和观点
- 引用依据
- 保持客观立场




16. 🥊 AI 模拟辩论

英文 Prompt：
"Generate a debate between two hosts with opposing viewpoints on [TOPIC].
Host 1: [立场 A]
Host 2: [立场 B]
要求他们挑战对方观点、引用资料，并由听众判断谁更有说服力。"

中文翻译：
围绕 [主题] 生成一场观点对立的双人辩论。
主持人1代表：[立场 A]，主持人2代表：[立场 B]。
他们应互相质疑对方观点、引用原始资料，让听众决定哪方更具说服力。




📎 总结

这些提示词能大幅提升你使用 NotebookLM 的效率，适用于：





学术研究



教育内容设计



AI 课程总结



企业决策备忘录生成



项目复盘与分析



多语言内容创作

🔖 建议收藏并根据场景自定义参数（如 [TOPIC]、[FIELD]、[POSITION A] 等）使用。
