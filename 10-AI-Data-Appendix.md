# Generative AI at Work — J. Data Appendix / 数据附录与实证设定

[返回在线附录](08-AI-Online-Appendix.md) · [返回首页](README.md)

原文：Brynjolfsson, Li & Raymond (2025), QJE [DOI](https://doi.org/10.1093/qje/qjae044)。非商业课堂翻译，人工智能辅助初译。逐页对照以防跨页断句、公式符号及原文笔误造成误解。公式采用 LaTeX 排版，原件截图供核对。

## 附录第 40 页 / Appendix page 40

**English**

~~~text
J. DATA APPENDIX
J.A. SAMPLE CONSTRUCTION
We begin with 3,006,395 chat conversations conducted by agents employed at our data firm over
the period between September 2019 and June 2021. Each chat includes the number of messages
in the conversation, the start and end times, and identifiers associated with the conversation and
agent. We drop chats with only one agent or one customer message to avoid capturing interactions
without meaningful content.
We merge the chat data with a set of internal company datasets and datasets from our AI firm
that allow us to track agent information, conversation outcomes, and AI model output. To do
this, we use the system-generated chat identifier to merge chat-level information across database
systems. We also merge our conversation-level data into a message-level dataset that includes the
text of each message and message-level AI output. At the conversation level, the difference between
the chat start and end times gives us the chat duration, which is available for each call. We drop the
small number of chats that are missing start or end times, not associated with an agent identifier,
or missing a chat identifier. For the small number of chats that remain “open” for days because the
customer and agents forget to close the chat, we winsorize call duration at the 99th percentile.
We aggregate our chat-level dataset to the agent-month level and merge it with agent data.
This information includes the agents’ employer, their location, their manager/team, their tenure at
the firm, and the date treated agents are on-boarded onto the AI assistant (defined as the date the
agent’s account on the AI system is created). Some employees work flexible schedules, including
part-time or seasonal roles. As a result, we measure performance metrics only for active periods,
and agents’ tenure increases solely during months when they are actively handling customer chats.
J.B. CONSTRUCTION OF KEY VARIABLES
J.B.1. CALL DURATION, RESOLUTION, AND CUSTOMER SATISFACTION
Our firm and associated subcontractors track call resolution, average call duration, and customer
satisfaction at the agent-month level. Customer satisfaction is collected by randomly sending surveys
to customers who have interacted with contact center agents. From the survey results, our firm
calculates a monthly average agent customer satisfaction score. Not all customers complete these
surveys, so customer satisfaction is calculated monthly rather than at the chat level. Call resolution
is also calculated at the agent-month level. To calculate call resolution, our data firm also uses
an algorithm that incorporates elements of chat text and future interactions between the customer
~~~

**中文译文**

## J 数据附录

### J.A 样本构建

我们从数据提供公司的客服专员在2019年9月至2021年6月期间完成的3,006,395次聊天对话开始。每条对话记录包括消息数量、开始和结束时间，以及与对话和客服专员关联的标识符。为了避免纳入缺乏实质内容的互动，我们剔除仅包含一条客服专员消息或一条客户消息的聊天。

我们将聊天数据与公司内部若干数据集及人工智能公司提供的数据集合并，以追踪员工信息、对话结果和人工智能模型输出。具体而言，我们使用系统生成的聊天标识符，在不同数据库系统之间合并对话层面的信息。我们还将对话层面数据并入包含每条消息文本和消息级人工智能输出的消息层面数据集。在对话层面，聊天开始与结束时间之差即为每次对话均可获得的聊天时长。我们删除少量缺少开始或结束时间、缺少员工标识或缺少聊天标识的对话。对于客户和客服专员忘记结束对话而导致数日仍处于“打开”状态的少量对话，在第99百分位对通话时长进行缩尾处理。

我们将对话层面数据汇总至员工—月份层面，并与员工数据合并。这些信息包括员工雇主、工作地点、经理或团队、企业任职时间，以及处理组员工加入人工智能助手的日期（定义为员工在人工智能系统中的账户创建日期）。部分员工采用灵活工作安排，包括兼职或季节性岗位。因此，仅在实际工作期间衡量绩效指标，员工任职时长也只在实际处理客户对话的月份增加。

### J.B 关键变量构建

#### J.B.1 通话时长、问题解决与客户满意度

我们的公司及相关分包商在员工—月份层面追踪问题解决、平均通话时长和客户满意度。通过向曾与联络中心客服人员互动的客户随机发放问卷调查来收集客户满意度。利用问卷结果，公司计算员工月度平均客户满意度得分。并非所有客户都填写问卷，因此在月度而非对话层面计算客户满意度。问题解决情况也在员工—月份层面计算。为计算问题解决情况，数据提供公司还采用一种算法，将对话文本要素以及客户与数据提供公司未来的互动相结合（续下页）。

## 附录第 41 页 / Appendix page 41

**English**

~~~text
and data firms to calculate a monthly average call resolution score. Although our firm calculates
an agent-month average monthly call duration when tracking agent performance, our chat-level
dataset allows us to calculate call duration data for each chat in our sample. However, because call
resolution is only available on a monthly basis, we report our omnibus productivity measure at the
agent-month level.
J.B.2. MEASURING AGENT SKILL, FIRM, AND TENURE
We measure the tenure of the agent in months of work experience. The turnover of the contact
center is extremely high. Our firm considers agents with over 6 months of experience to be “very
experienced” while agents during their first two months are considered to be “in training.” In our
regression specifications, we control for agent tenure using a set of fixed effects for each month of
agent tenure. We do not count weeks when agents are not actively working due to vacation or
management practices like staggered scheduling intended to reduce worker burnout.
Our regressions also include controls for each agent’s firm, which is the company or subcontractor
employing each agent. Agents are employed directly by our data firm as well as by four other business
process outsourcing firms. For instance, the firm name for an outsourced worker is “Convergys,” one
of our outsourcing firms, while the company of a directly employed call center agent is “data firm.”
We also include controls for agent location—the physical location where the agent is employed.
For example, several of our subcontractors have locations in Cebu City, so many agents are located
in Cebu. While many of the US-based call center agents are employed directly by our data firm, the
outsourcing firms also employ US-based workers. Contact center agents based in the US tend to be
clustered in cities with a low cost of living, such as Hazard, Kentucky, and Reno, Nevada. Outside of
the United States, most workers are based in the Philippines. As a result of high turnover, contact
center firms frequently open and close locations.
We construct an agent skill index that incorporates call handling speed, issue resolution rates,
and customer satisfaction. For each firm, we rank agents based on three monthly performance
indicators: average handle time (lower times receive higher ranks), call resolution rate, and customer
satisfaction (higher rates receive higher ranks). The agent’s rank is calculated within firm. Data
firm agents are ranked against their peers, while the Convergys agents are compared with other
Convergys employees. These rankings are then averaged into a single skill index at the agent-month
level. We then categorize agents into quintiles based on their average skill index from the previous
quarter. The skill index incorporates call speed and quality, while comparing individuals within the
same organization.
~~~

**中文译文**

（接上页）计算月度平均问题解决得分。尽管公司在追踪员工绩效时计算员工—月份层面的月均通话时长，但对话层面的数据集使我们能够计算样本中每次聊天的通话时长。然而，由于问题解决数据仅能按月获得，因此我们在员工—月份层面报告综合生产率指标。

#### J.B.2 衡量员工技能、雇用公司与任职时间

我们用工作经验月数衡量客服专员任职时间。联络中心员工流动率极高。公司将经验超过六个月的员工视为“非常有经验”，而任职前两个月的员工视为“培训中”。在回归设定中，我们通过一组对应各任职月数的固定效应控制员工任职时间。我们不计入员工由于休假或为减少职业倦怠而实行的错峰排班等管理措施而没有实际工作的周数。

回归还控制每位员工的雇用公司，即雇用员工的公司或分包商。员工既由数据提供公司直接雇用，也由另外四家业务流程外包公司雇用。例如，外包员工的公司名称为Convergys（外包公司之一），而直接雇用的呼叫中心员工的公司为“数据提供公司”。

我们也控制员工地点，即员工实际受雇工作的地点。例如，几家分包商在宿务市设有办公地点，因此许多员工位于宿务。尽管美国呼叫中心员工多由数据提供公司直接雇用，外包公司也雇用美国员工。美国联络中心员工往往集中在生活成本较低的城市，例如肯塔基州哈泽德和内华达州里诺。在美国以外，大多数员工位于菲律宾。由于流动率很高，联络中心企业经常开设及关闭办公地点。

我们构建了员工技能指数，纳入通话处理速度、问题解决率和客户满意度。对每家公司，我们按三个每月绩效指标为员工排名：平均处理时长（用时越短排名越高）、问题解决率以及客户满意度（比率越高排名越高）。员工排名在企业内计算。数据提供公司的员工与其同事比较，而Convergys员工则与其他Convergys员工比较。然后将这些排名平均，形成员工—月份层面的单一技能指数。接下来，根据员工前一季度平均技能指数将其划分为五分位组。技能指数同时涵盖通话速度和质量，并在同一组织内部比较个体。

## 附录第 42 页 / Appendix page 42

**English**

~~~text
J.B.3. PRODUCTIVITY
Our omnibus productivity measure is monthly resolutions per hour. To calculate this, we divide
the share of calls resolved (the monthly call resolution score) by the number of calls handled per
hour. Although call duration is available for each chat, resolution data is only available at the
agent-month level. Consequently, we report our productivity results at the agent-month level.
J.B.4. CUSTOMER SENTIMENT
The text-based nature of customer support sheds light on the job experience of contact center
agents. Although a call may ultimately be resolved or receive a high customer satisfaction score,
customers often start conversations feeling stressed, frustrated, or angry. Regularly dealing with
complaints and dissatisfied customers is emotionally taxing and contributes to high worker turnover.
Conversations also tend to be fairly long, close to 40 minutes, and often involve complex topics such
as managing payroll for employees, issues connecting with banks, and calculating taxes.
To capture the experience of customer-agent interactions, we use natural language processing
to analyze the language, context, and emotional content of chat transcripts. We employ SiEBERT,
an LLM fine-tuned for sentiment analysis on numerous datasets, including product reviews and
tweets, with similar syntax and content to that of chat-based customer support. This model has
demonstrated robustness to noisy, real-world data, such as social media posts or customer reviews.
SiEBERT uses surrounding text to capture word meaning, which has been shown to outperform
other methods of sentiment analysis (Hartmann et al., 2023).
For each piece of text, the model produces a sentiment score measured on a scale from ´1
to 1, where ´1 indicates negative sentiment and 1 indicates positive. We separately calculate
sentiment scores for agents’ text (agent sentiment) and customers’ text (customer sentiment). We
then aggregate these chat-level variables into measures of average agent sentiment and average
customer sentiment for each agent-month.
J.B.5. LANGUAGE COMPREHENSIBILITY AND FLUENCY
We use Gemini Pro, a large language model (LLM), to measure comprehensibility and native fluency
(Gemini Team, 2024). Our criteria for native-like fluency are based on the Interagency Language
Roundtable (ILR) “functionally native” language proficiency standard, adapted for written text.
The ILR is an organization comprising federal government agencies that coordinate and share in-
formation on foreign language activities. Functionally Native Proficiency, the highest level on the
ILR scale, describes language ability at which an individual communicates with complete fluency
~~~

**中文译文**

#### J.B.3 生产率

我们的综合生产率指标为月度每小时解决问题数量。为了计算这一指标，原文称我们用已解决通话的比例（月度问题解决得分）除以每小时处理的通话数量。尽管每次对话的通话时长均可获得，但问题解决数据仅在员工—月份层面可获得。因此，我们在员工—月份层面报告生产率结果。

〔译者注：原文此处使用 divide（相除），与正文关于每小时解决问题数量的经济含义存在疑似不一致；原文如此，未擅自改动。〕

#### J.B.4 客户情绪

客服的文本性质使我们可以深入了解联络中心客服人员的工作体验。尽管一通电话最终可能解决问题或获得较高客户满意度，客户在开始对话时通常感到紧张、沮丧或愤怒。经常处理投诉和不满意客户需要付出情绪劳动，并导致较高的员工流动率。对话往往也相当长，接近40分钟，并常常涉及复杂主题，如管理员工工资、与银行连接的问题以及计算税款。

为捕捉客户与客服专员的互动体验，我们采用自然语言处理来分析对话记录的语言、上下文和情绪内容。我们使用SiEBERT，这是一种针对情绪分析在多个数据集上进行微调的大语言模型，包括与聊天式客服具有相似句法及内容的商品评价及推文。该模型在社交媒体帖子或客户评价等带有噪声的现实数据上具有稳健性。SiEBERT利用上下文识别词义，其表现已被证明优于其他情绪分析方法（Hartmann等，2023）。

对于每段文本，模型生成取值范围为−1至1的情绪得分，其中−1表示负面，1表示正面。我们分别计算员工文本（员工情绪）和客户文本（客户情绪）的情绪评分，然后将对话层面变量汇总为每位员工每个月的平均员工情绪和平均客户情绪指标。

#### J.B.5 语言可理解性和流利度

我们采用大语言模型Gemini Pro来衡量可理解性和母语流利度（Gemini Team，2024）。类母语流利度标准基于美国跨机构语言圆桌会议（ILR）的“功能性母语”语言熟练程度标准，并针对书面文字进行调整。ILR是由协调和共享外语活动信息的联邦政府机构组成的组织。功能性母语熟练程度为ILR量表最高等级，描述一种个人可在各方面完全流利地沟通（续下页）。

## 附录第 43 页 / Appendix page 43

**English**

~~~text
and precision on all levels normally pertinent to professional needs; displays cultural understanding
equivalent to a native speaker; and demonstrates the ability to counsel, persuade, and negotiate in
the language as effectively as a well-educated native speaker.
Using the prompt below, we ask the LLM to score each agent’s text from a scale of 1 to 5, where
1 = Definitely not a native American English speaker; 2 = Probably not a native American English
speaker; 3 = Uncertain if native American English speaker; 4 = Probably a native American English
speaker; and 5 = Definitely a native American English speaker. The full prompt is:
You are given a conversation transcript from a customer service agent helping a customer
that only includes what the customer service agent writes to the customer. Based on
the transcript of agents’ conversations, provide a score that determines if the customer
service agent is likely a native speaker of American English. For the native speaker
assessment, look for traits such as correct grammar based on standard American English
conventions; use of American English vocabulary, idioms, and phrasing rather than
that of other dialects; natural, fluent-sounding language that does not appear stilted or
translated; adherence to American cultural norms and reference points in word choice
and examples; whether the writer can produce written material with the proficiency of a
highly educated native speaker, demonstrating a superior command of the language. For
each excerpt, provide a score from 1 to 5 for the native speaker assessment, where 1 =
Definitely not a native American English speaker; 2 = Probably not a native American
English speaker; 3 = Uncertain if native American English speaker; 4 = Probably a
native American English speaker; and 5 = Definitely a native American English speaker.
Only return your score of native speaker assessment. Do not include an explanation.
To validate the LLM’s scores, we had two independent human reviewers evaluate 100 randomly
selected agent conversations. The reviewers did not have access to each other’s scores or the LLM
results. The mean score given by the LLM was 4.29, while the average score from the human
evaluators was 4.22. The difference between these scores was not statistically significant, with a
p-value of 0.22.
The comprehensibility score captures the general fluency and ease of understanding in the re-
sponses of the customer service agents, ranging from very difficult to comprehend (1) to very fluent
and easily understandable (5). The score assesses the clarity of communication, frequency and im-
pact of errors, and general language proficiency demonstrated in the writing, regardless of whether
the writer is a native speaker. A Philippines-based agent may have a very high level of fluency,
but not speak like a native speaker. For instance, a common sign-off is to tell customers to “have a
~~~

**中文译文**

（接上页）并在职业需要通常涉及的各个层面保持精准的语言能力，具有与母语者同等的文化理解，并能用该语言像受过良好教育的母语者一样有效地提供建议、说服和谈判。

使用以下提示词，我们要求大语言模型给每位客服专员的文本打1至5分，其中1＝肯定不是美式英语母语者；2＝很可能不是美式英语母语者；3＝无法确定是否为美式英语母语者；4＝很可能是美式英语母语者；5＝肯定是美式英语母语者。完整提示词如下：

> 给定一份客服专员帮助客户的对话记录，仅包括该客服专员向客户书写的内容。根据员工对话记录给出一个评分，以确定该客服专员是否可能为美式英语母语者。评估母语特征时，请关注以下方面：语法是否符合标准美式英语惯例；是否采用美式英语而非其他方言的词汇、习语和措辞；语言是否自然流畅，没有生硬或翻译腔；用词和举例是否符合美国文化规范及参照框架；写作者是否能够以高学历母语者的熟练水平创作书面材料，表现出高超的语言掌握能力。对每一摘录给出1至5分的母语者评估评分，其中1＝肯定不是美式英语母语者；2＝很可能不是美式英语母语者；3＝无法确定是否为美式英语母语者；4＝很可能是美式英语母语者；5＝肯定是美式英语母语者。只返回母语者评估得分，不要解释。

为验证大语言模型评分，我们请两名独立人工评估者评估100份随机选取的员工对话。评估者无法查看彼此评分或大语言模型结果。大语言模型平均评分为4.29，人工评估者平均评分为4.22。两者差异在统计上不显著，p值为0.22。

可理解性评分衡量客服专员回复的总体流利度及理解难易程度，从极难理解（1）到非常流畅且易理解（5）。该评分评估沟通清晰度、错误频率及影响，以及书面表达体现的总体语言熟练度，而不论作者是否为母语者。位于菲律宾的客服专员可能非常流利，但表达方式不像母语者。例如，一种常见的结束语是告诉客户（续下页）：

## 附录第 44 页 / Appendix page 44

**English**

~~~text
blessed day.” While that phrase is not a colloquial English phrase, it is grammatically correct and
fully comprehensible. The full prompt is:
You are given a conversation transcript from a customer service agent helping a customer
that only includes what the customer service agent writes to the customer. Based on
the transcript of agents’ conversations, score the overall fluency of each excerpt from
1 to 5, regardless of whether it seems to be written by a native speaker, where 1 =
Very difficult to comprehend, multiple errors impeding comprehension; 2 = Somewhat
difficult to understand, some errors impeding comprehension; 3 = Mostly understandable
but with some errors; 4 = Fluent and understandable with only minor errors that do
not impact meaning; and 5 = Very fluent and easily understandable with no significant
errors. Only return your score of fluency. Do not include an explanation.
We conducted a similar validation exercise with a random sample of 100 agent conversations,
asking human evaluators to assess the comprehensibility of the agents’ speech. The mean compre-
hensibility score assigned by the LLM was 4.31, while the average score given by human evaluators
was 4.40. The difference between these scores was not statistically significant, with a p-value of
0.12.
J.B.6. CONVERSATION TOPIC
Conversations between agents and customers are fairly complex interactions, often discussing details
of tax filings, setting up sick leave, firing an employee, or correcting login issues. We use Gemini
Pro to capture the topic of each conversation (Gemini Team, 2024).
First, we select a random sample of 5,000 conversations. Using the prompt below, we first ask
the LLM to extract the topic of the conversation in one to three words, following a procedure similar
to Choi et al. (2024). We then use the LLM to cluster these extracted topics into 50 distinct topic
groups, each with a concise single-sentence definition, and validate these categories with contact
center personnel. Then, we classify each of the chat conversations into a topic category, “other” or
“unsure” using an LLM. Appendix Figure A.XIV displays a breakdown of the most common chat
topics encountered by agents. Conversation topics in our data are highly skewed, with the two
most common topics—payroll and taxes and account access and management issues—making up 50
percent of all chat topics. The next five topics account for the next 25 percent of conversations. In
total, the top 16 topics account for over 90 percent of chats in the data. This pattern is consistent
across customer support; generally a small number of fairly common issues make up the bulk of
customer inquiries. The full prompt is:
~~~

**中文译文**

（接上页）“have a blessed day”（祝您度过蒙福的一天）。尽管该短语不是英语常用口语表达，但语法正确且完全可以理解。完整提示词如下：

> 给定一份客服专员帮助客户的对话记录，仅包括客服专员向客户书写的内容。根据员工对话记录为每段摘录的总体流利度打1至5分，不考虑其是否似乎由母语者撰写。其中1＝极难理解，多处错误妨碍理解；2＝略难理解，部分错误妨碍理解；3＝总体可理解但存在一些错误；4＝流畅且易理解，只有不影响含义的小错误；5＝非常流畅且易理解，没有重大错误。只返回流利度评分，不要解释。

我们对100份随机员工对话样本开展类似验证，请人工评估者评价其表达可理解性。大语言模型平均可理解性评分为4.31，人工评估者平均评分为4.40。两者差异在统计上不显著，p值为0.12。

#### J.B.6 对话主题

员工与客户的对话是颇为复杂的互动，常常讨论报税细节、设置病假、解雇员工或修正登录问题。我们利用Gemini Pro捕捉各次对话的主题（Gemini Team，2024）。

首先随机抽取5,000次对话。使用下方提示词，我们先要求大语言模型用一至三个词提取对话主题，方法类似Choi等（2024）。随后利用大语言模型将提取的主题聚类至50个不同主题组，每组具有简洁的单句定义，并由联络中心工作人员验证这些类别。接下来，使用大语言模型将每次对话分类至某个主题类别、“其他”或“不确定”。附录图A.XIV展示了员工遇到的最常见对话主题细分。数据中的对话主题分布高度偏斜，最常见的两个主题——工资与税款，以及账户访问与管理问题——占全部主题的50%。其后五个主题占接下来的25%。总计前16个主题占数据中90%以上的对话。这种模式在客服服务领域普遍存在；通常少量较常见问题构成大部分客户咨询。完整提示词见下页。

## 附录第 45 页 / Appendix page 45

**English**

~~~text
The following is the text of a chat between a customer service agent and a customer
who has reached out to the Intuit customer support team. The customer is usually a
small business owner based in the US. Based on the transcript, categorize the topic of
the conversation into a one-to-three-word topic. If the topic is about a customer not
being able to log into their account, categorize the chat as “Login.” If the conversation
is about paying employees, the correct topic is “Payroll.” If the conversation is about
paying suppliers, the correct topic is “Supplier Payments”. If the topic is about tax-
related issues, the correct topic is “Taxes.” If the topic is about ensuring that two
sets of records (usually the balances of two accounts) are in agreement, the right topic is
“Reconciliation.” When analyzing the transcript, do not focus on details like the identity
of the customer, filler greeting text, metadata around the agent joining the conversation,
or variables that obscure sensitive details like $SSN, $EMAIL, $NAME-1, $ADDRESS,
hyperlink metadata like <br>, or case numbers. The output format should be: topic,
problem type, issue resolution, probability resolved, skill required, covid-19 related.
Once we have a list of 50 categories and a clear definition, we then ask the LLM to classify
the topic of each conversation into one of the 50 categories. The LLM could also classify a chat as
“other” if the conversation does not fit any of the designated categories, or “unsure” if the LLM is
unable to classify the conversation into any specific category.
All together, we are able to classify 85 percent of all conversations into a topic category. The
subjects follow a highly skewed distribution—almost 50 percent of contact center questions fall into
payroll & taxes or account access & management.
We validate the LLM-generated topic categorizations by employing three independent human
evaluators to classify a random sample of 100 conversations into our predefined topic categories.
In 30 percent of the sample, the three human evaluators unanimously agree on the same topic
(“unanimous topic”). In 75 percent of the sample (which includes the unanimous subset), at least
two evaluators agree on a topic (“modal topic”). The remaining 25 percent of the sample consists
of discordant conversations in which each evaluator selects a different topic. When comparing the
LLM’s topic selections to these human-evaluated subsets, we find that for unanimous-consensus
conversations, the LLM selects the same topic as the human evaluators 87 percent of the time. For
modal-consensus conversations, the LLM selects the modal topic 66 percent of the time. In the
case of discordant conversations, where there is no agreement between human reviewers, the LLM’s
selected topic matches one of the three distinct human-selected topics 74 percent of the time.
We use these topic categories to rank topics by overall topic frequency across all conversations.
We also categorize topics according to their overall frequency with respect to an individual agent.
~~~

**中文译文**

> 以下是某位联系客服团队Intuit的客户与客服专员之间的对话文本。客户通常是位于美国的小企业主。依据对话记录，将对话主题归纳为一至三个词。若主题是客户无法登录账户，将其分类为“Login（登录）”；若对话涉及向员工支付工资，正确主题为“Payroll（工资）”；若涉及向供应商付款，正确主题为“Supplier Payments（供应商付款）”；若涉及税务问题，正确主题为“Taxes（税款）”；若涉及确保两套记录（通常是两个账户余额）一致，正确主题为“Reconciliation（对账）”。分析对话时，请勿关注客户身份、填充式问候文本、员工加入对话的元数据、遮蔽敏感信息的变量（如 $SSN、$EMAIL、$NAME-1、$ADDRESS）、超链接元数据（如 HTML 换行标签），或工单编号。输出格式应为：主题、问题类型、问题解决、解决概率、所需技能、是否与新冠疫情相关。

获得50个类别的列表及清晰定义后，我们要求大语言模型将各对话主题分类为50个类别之一。若对话不符合任何指定类别，可分类为“其他”；如果无法划入任何具体类别，可标为“不确定”。

总计我们能够将85%的对话归入某个主题类别。主题分布高度偏斜——近50%的联络中心问题属于工资和税款，或账户访问与管理。

我们请三名独立人工评估者将随机抽取的100次对话分类至预定义主题类别，以验证大语言模型生成的主题分类。30%的样本中三名人工评估者一致同意同一主题（“一致主题”）。75%的样本（包括一致子集）中至少有两位评估者同意某一主题（“众数主题”）。余下25%的样本为不一致对话，各评估者选择不同主题。比较大语言模型的主题选择与各人工评估子集时发现：对全体一致的对话，大语言模型87%的情况下选择与人工评估者相同的主题；对众数一致的对话，大语言模型66%的情况下选择众数主题；对人工评估者不存在一致意见的对话，大语言模型74%的情况下选择的主题与三个人工选择之一相符。

我们使用主题类别按全部对话的总体主题频率对各主题排名，同时也按照某位员工个人接触的总体频率对主题进行分类。

## 附录第 46 页 / Appendix page 46

**English**

~~~text
J.B.7. CONVERSATION SENTIMENT
Sentiment analysis involves determining the emotions or attitudes expressed in a piece of text.
The valence of unstructured text data is widely used in consumer marketing, predicting stock
market returns, measuring consumer sentiment, monitoring social media, and understanding voting
behavior.
Machine learning-based methods, particularly those utilizing transfer learning models, generally
outperform other sentiment classification approaches. Hartmann et al. (2023) performs a meta-
analysis of more than1,100 experimental results, demonstrating that transfer-learning models are
superior for sentiment classification. They also provide an open-sourced, fine-tuned language model,
SiEBERT, incorporating transfer-learning best practices, which we use for our sentiment analysis.
The model generates a sentiment measure on a scale from -1 to 1, with -1 indicating negative
sentiment and 1 indicating positive sentiment.
In our analysis, we classify sentiment separately for agents’ speech and customers’ text in each
conversation. Customer sentiment reflects the emotional experience of the 40-minute or so chat-
based interaction, while agent sentiment captures the tone of the agents’ responses.
J.B.8. CONVERSATION SIMILARITY
We create textual embeddings of agent-customer conversations and compare similarity of these
embeddings across workers and over time. Textual embeddings take a given body of text and
transform it into a high-dimensional vector that represents its “coordinates” in linguistic space.
Two pieces of text will have more similar coordinates if they share a common meaning or style. The
specific embedding given to a body of text will depend on the embedding model used. We form
our text embeddings using all-MiniLM-L6-v2, an LLM that is specifically intended to capture and
cluster semantic information to assess similarity across text (Hugging Face, 2023). Once we create
an embedding for each conversation, we can compare the similarity of conversations by looking at
the cosine similarities of their associated vectors; this common approach yields a score of 0 if two
pieces of text are semantically orthogonal and a score of 1 if they have the same meaning (Koroteev,
2021). For context, the sentences “Can you help me with logging in?” and “Why is my login not
working?” have a cosine similarity of 0.68 in our model.
~~~

**中文译文**

#### J.B.7 对话情绪

情绪分析是识别一段文本所表达的情绪或态度。非结构化文本数据的情绪效价被广泛应用于消费者营销、预测股票市场收益、衡量消费者情绪、监测社交媒体，以及理解投票行为。

基于机器学习的方法，特别是使用迁移学习模型的方法，通常比其他情绪分类方法表现更好。Hartmann等（2023）对超过1,100项实验结果开展元分析，证明迁移学习模型在情绪分类上具有优势。他们还提供开源、微调的语言模型SiEBERT，融合了迁移学习的最佳实践；我们采用该模型开展情绪分析。模型生成−1至1之间的情绪指标，−1表示负面情绪，1表示正面情绪。

在分析中，我们分别对各次对话中客服专员的表达和客户的文本进行情绪分类。客户情绪反映约40分钟聊天互动过程中的情绪体验，而员工情绪捕捉员工回复的语气。

#### J.B.8 对话相似性

我们构建客服专员与客户之间对话的文本嵌入，并比较不同员工之间及不同时间的嵌入相似性。文本嵌入将特定文本转换为高维向量，表示该文本在语言空间中的“坐标”。若两段文字具有共同含义或风格，其坐标将更为相似。给定文本的具体嵌入取决于所采用的嵌入模型。我们使用all-MiniLM-L6-v2构建文本嵌入，该大语言模型专门用于捕捉和聚类语义信息，以评估文本间的相似性（Hugging Face，2023）。为每次对话构建嵌入之后，通过计算相关向量的余弦相似度来比较对话的相似性；这一常见方法在两段文本语义正交时得分为0、含义相同时得分为1（Koroteev，2021）。作为参考，“您能帮我登录吗？”和“为什么我无法登录？”两句在模型中的余弦相似度为0.68。

## 附录第 47 页 / Appendix page 47

**English**

~~~text
J.C. EMPIRICAL SPECIFICATIONS
J.C.1. PRE-TREATMENT WORKER SKILL SPECIFICATION
yit “ δt ` αi `
5
ÿ
q“1
βqpAIit ˆ Qiqq ` γXit ` ϵit (1)
Our worker skill specification allows us to estimate how the impact of assistance varies by agent
skill when they receive access to AI assistance. The regression is conducted at the agent-month
level, where:
– yit is the resolutions per hour of agent i in year-month t.
– δt represents year-month fixed effects.
– αi denotes agent-level fixed effects.
– AIit is an indicator equal to 1 if agent i has access to AI assistance at time t, 0 otherwise.
– Qiq is an indicator function that equals 1 if agent i belonged to skill quintile q at the time of
treatment, where q ranges from 1 (lowest skill) to 5 (highest skill).
– Xit is a set of time-varying controls, specifically fixed effects for agent tenure in months.
– βq represents the average treatment effect of AI assistance for agents in skill quintile q
We estimate this equation separately for each of our outcome variables, which include our main
measure of productivity for agent i in year-month t (resolutions per hour), as well as call resolution
rate, customer satisfaction score, average call duration, calls handled per hour, and requests to
speak to the manager. We cluster standard errors at the agent level to account for within-agent
correlations in the error terms. In our main analysis, we find very similar results across estimators
and similar main effects across adoption cohorts, so we estimate this regression specification using
OLS.
J.C.2. PRE-TREATMENT WORKER TENURE SPECIFICATION
yit “ δt ` αi `
5
ÿ
e“1
βepAIit ˆ Expieq ` ϵit (2)
Our tenure specification allows us to estimate how the impact of assistance varies by agent
experience when they receive access to AI assistance. The regression is conducted at the agent-
month level, where:
~~~

![原公式及变量定义，第47页](assets/appendices/ai-appendix-p48.png)

**中文译文**

### J.C 实证设定

#### J.C.1 处理前员工技能设定

$$
y_{it}=\delta_t+\alpha_i+\sum_{q=1}^{5}\beta_q(AI_{it}\times Q_{iq})+\gamma X_{it}+\epsilon_{it}\tag{1}
$$

员工技能设定允许我们估计获得人工智能辅助权限时，辅助效果如何随员工技能变化。回归在员工—月份层面进行，其中：

- $y_{it}$：员工$i$在年月$t$的每小时解决问题数量。
- $\delta_t$：年月固定效应。
- $\alpha_i$：员工层面固定效应。
- $AI_{it}$：员工$i$在时期$t$拥有人工智能辅助权限时取1，否则取0。
- $Q_{iq}$：员工$i$在处理时属于技能五分位组$q$时取1，否则取0；$q$从1（最低技能）至5（最高技能）。
- $X_{it}$：一组随时间变化的控制变量，具体为任职月数固定效应。
- $\beta_q$：人工智能辅助对技能五分位组$q$员工的平均处理效应。

我们针对各个结果变量分别估计本方程，包括员工$i$在年月$t$的主要生产率指标（每小时解决问题数量），以及问题解决率、客户满意度评分、平均通话时长、每小时处理通话数和要求与经理交谈。标准误在员工层面聚类，以考虑误差项在员工内部的相关性。在主要分析中，不同估计量得到十分相似的结果，采用批次间主要效应也相似，所以采用OLS估计该回归设定。

#### J.C.2 处理前员工任职时间设定

$$
y_{it}=\delta_t+\alpha_i+\sum_{e=1}^{5}\beta_e(AI_{it}\times Exp_{ie})+\epsilon_{it}\tag{2}
$$

任职时间设定允许我们估计获得人工智能辅助权限时，辅助影响如何随员工经验变化。回归在员工—月份层面进行，其中（续下页）：

## 附录第 48 页 / Appendix page 48

**English**

~~~text
– yit is the resolutions per hour of agent i in year-month t.
– δt represents year-month fixed effects.
– αi denotes agent-level fixed effects.
– AIit is an indicator equal to 1 if agent i has access to AI assistance at time t, 0 otherwise.
– Expie is an indicator that equals 1 if agent i has e months of experience at the time of
treatment, and 0 otherwise. We divide months of experience into five categories: agents in
their first month on the job (“0 months”), 1-2 months of experience, 3-6 months of experience,
7-12 months, and more than 12 months of experience.
– Xi includes a set of fixed effects for agent i’s skill quintile at the time of treatment. This is
only available for treated agents and is time-invariant.
– βe is the average treatment effect of AI assistance for agents with e months of experience when
treated.
We estimate this equation separately for each of our outcome variables, which include our main
measure of productivity for agent i in year-month t (resolutions per hour), as well as call resolution
rate, customer satisfaction score, average call duration, and calls handled per hour. The skill quintile
at AI treatment is time invariant and is not defined for control group workers. Standard errors are
clustered at the agent level, and we estimate this regression using OLS.
J.C.3. ADHERENCE TO AI RECOMMENDATIONS
yit “ δt ` αi `
5
ÿ
a“1
βapAIit ˆ Adhiaq ` γXit ` ϵit (3)
This specification allows us to estimate how the impact of AI assistance varies by treated agents’
adherence in their first month of AI access. The regression is conducted at the agent-month level,
where:
– yit is the resolutions per hour of agent i in year-month t.
– δt represents year-month fixed effects.
– αi denotes agent-level fixed effects.
– AIit is an indicator equal to 1 if agent i has access to AI assistance at time t, 0 otherwise.
~~~

![原公式及变量定义，第48页](assets/appendices/ai-appendix-p49.png)

**中文译文**

（接上页）

- $y_{it}$：员工$i$在年月$t$的每小时解决问题数量。
- $\delta_t$：年月固定效应。
- $\alpha_i$：员工层面固定效应。
- $AI_{it}$：员工$i$在时期$t$获得人工智能辅助权限时取1，否则取0。
- $Exp_{ie}$：若员工$i$在处理时具有第$e$类任职经验则取1，否则取0。我们将经验月数分为五个类别：入职首月（“0个月”）、1–2个月、3–6个月、7–12个月以及超过12个月。
- $X_i$：员工$i$处理时技能五分位组的一组固定效应。该变量仅适用于处理组员工，且不随时间变化（原式（2）未显式列出该项）。
- $\beta_e$：人工智能辅助对处理时属于经验组$e$员工的平均处理效应。

针对各项结果变量分别估计本方程，其中包含员工$i$在年月$t$的主要生产率指标（每小时解决问题数量）、问题解决率、客户满意度评分、平均通话时长及每小时处理通话数。人工智能处理时的技能五分位组不随时间变化，且对对照组员工没有定义。标准误在员工层面聚类，采用OLS估计本回归。

#### J.C.3 人工智能建议采纳

$$
y_{it}=\delta_t+\alpha_i+\sum_{a=1}^{5}\beta_a(AI_{it}\times Adh_{ia})+\gamma X_{it}+\epsilon_{it}\tag{3}
$$

该设定允许我们估计人工智能辅助影响如何随处理组员工获得权限首月的建议采纳率变化。回归在员工—月份层面进行，其中：

- $y_{it}$：员工$i$在年月$t$的每小时解决问题数量。
- $\delta_t$：年月固定效应。
- $\alpha_i$：员工层面固定效应。
- $AI_{it}$：员工$i$在时期$t$获得人工智能辅助权限时取1，否则取0。

（续下页）

## 附录第 49 页 / Appendix page 49

**English**

~~~text
– Adhia is an indicator equal to 1 if agent i is in the ath quintile of adherence in their first
month of access, 0 otherwise.
– Xit includes time-varying controls, specifically fixed effects for agent tenure.
– βa is the average impact of AI assistance for agents in the ath quintile of initial adherence.
Standard errors are clustered at the agent level. We estimate this regression with OLS.
J.C.4. HETEROGENEITY BY CHAT TOPIC
yitc “ δt ` αi `
4
ÿ
r“1
βrpAIit ˆ Topiccrq ` γXitc ` ϵitc (4)
This topic-based specification allows us to estimate how the impact of AI assistance varies by
the routine nature of customers’ problems. The regression is conducted at the chat level, where:
– yitc is the duration of chat c assigned to agent i in year-month t.
– δt represents year-month fixed effects.
– αi denotes agent-level fixed effects.
– AIit is an indicator equal to 1 if agent i has access to AI assistance at time t, 0 otherwise.
– Topiccr is an indicator equal to 1 if chat c belongs to topic frequency category r (where r
ranges from 1 to 4), 0 otherwise. The frequency of the topic is defined using frequency across
all chats and agents.
– Xit includes fixed effects for agent tenure and the overall category of topic frequency (Topiccr).
– βr estimates the impact of AI assistance on chat duration for chats in the topic frequency
category r.
Standard errors are clustered at the agent level. We estimate this regression with OLS. We drop
the small number of topics that are classified as unsure or “other.” We also estimate a separate
specification on the agent-specific frequency of the technical support issue.
yitc “ δt ` αi `
4
ÿ
r“1
βrpAIit ˆ AgentTopicicrq ` γXcit ` ϵitc (5)
– AgentTopicicr is an indicator equal to 1 if chat c belongs to agent-specific topic frequency
category r (where r ranges from 1 to 4), 0 otherwise. Topic frequency is defined relative to
conversations conducted by agent i.
~~~

![原公式及变量定义，第49页](assets/appendices/ai-appendix-p50.png)

**中文译文**

（接上页）

- $Adh_{ia}$：若员工$i$在获得权限首月属于采纳率第$a$个五分位组则取1，否则取0。
- $X_{it}$：包含时变控制变量，具体为员工任职时间固定效应。
- $\beta_a$：人工智能辅助对初始采纳率第$a$个五分位组员工的平均影响。

标准误在员工层面聚类；采用OLS估计。

#### J.C.4 对话主题异质性

$$
y_{itc}=\delta_t+\alpha_i+\sum_{r=1}^{4}\beta_r(AI_{it}\times Topic_{cr})+\gamma X_{itc}+\epsilon_{itc}\tag{4}
$$

这一基于主题的设定允许我们估计，人工智能辅助的影响如何随客户问题的常规程度而变化。回归在对话层面进行，其中：

- $y_{itc}$：年月$t$分配给员工$i$的对话$c$的时长。
- $\delta_t$：年月固定效应。
- $\alpha_i$：员工层面固定效应。
- $AI_{it}$：员工$i$在时期$t$拥有人工智能辅助权限时取1，否则取0。
- $Topic_{cr}$：当对话$c$属于主题频率类别$r$（$r$从1至4）时取1，否则取0。主题频率以全部员工及对话的频率定义。
- $X_{it}$：包含任职时间固定效应及总体主题频率类别（$Topic_{cr}$）固定效应。
- $\beta_r$：估计人工智能辅助对主题频率类别$r$中对话时长的影响。

标准误在员工层面聚类，采用OLS估计。我们剔除被分类为“不确定”或“其他”的少量主题。同时针对员工特定的技术支持问题出现频率估计单独的设定。

$$
y_{itc}=\delta_t+\alpha_i+\sum_{r=1}^{4}\beta_r(AI_{it}\times AgentTopic_{icr})+\gamma X_{cit}+\epsilon_{itc}\tag{5}
$$

- $AgentTopic_{icr}$：当对话$c$属于员工特定的主题频率类别$r$（$r$从1至4）时取1，否则取0；该主题频率相对于员工$i$进行的对话定义。（续下页）

## 附录第 50 页 / Appendix page 50

**English**

~~~text
– Xcit includes time-varying controls, specifically fixed effects for agent tenure, aggregate topic
category defined over all conversations (Topiccr), and agent-specific topic frequency category
(AgentTopicicrq.
– βr estimates the impact of AI assistance on chat duration for chats in agent-specific topic
frequency category r.
J.C.5. ATTRITION
attritit “ δt ` βAIit ` γXit ` ϵit (6)
This specification allows us to look at how AI assistance impacts agent attrition. The regression
is conducted at the agent-month level, where:
– attritit is equal to 1 if agent i leaves in year-month t.
– δt represents year-month fixed effects.
– AIit is an indicator equal to 1 if agent i has access to AI assistance at time t, 0 otherwise.
– Xit includes time-varying controls, specifically fixed effects for agent tenure, agent location,
country and company employing the agent (data firm or subcontractor).
– βa is the average impact of AI assistance on attrition.
Attrition captures both voluntary or involuntary separations, which are undistinguishable in our
data. Standard errors are clustered at the agent level, and we estimate this regression with OLS.
We cannot include for agent-fixed effects, because agents only leave once, so agent-fixed effects are
collinear with attrition. We drop all observations for treated agents before treatment because, by
construction, agents must survive through treatment to receive AI assistance. We also estimate
specifications where we estimate the attrition effects by agent tenure and skill at AI deployment.
~~~

![原公式及变量定义，第50页](assets/appendices/ai-appendix-p51.png)

**中文译文**

（接上页）

- $X_{cit}$：包括时变控制变量，具体为任职时间、以全部对话定义的总体主题类别（$Topic_{cr}$）以及员工特定主题频率类别（$AgentTopic_{icr}$）固定效应。
- $\beta_r$：估计人工智能辅助对员工特定主题频率类别$r$中对话时长的影响。

#### J.C.5 员工离职

$$
attrit_{it}=\delta_t+\beta AI_{it}+\gamma X_{it}+\epsilon_{it}\tag{6}
$$

该设定允许考察人工智能辅助如何影响员工离职。回归在员工—月份层面进行，其中：

- $attrit_{it}$：若员工$i$在年月$t$离职则取1。
- $\delta_t$：年月固定效应。
- $AI_{it}$：员工$i$在时期$t$拥有人工智能辅助权限时取1，否则取0。
- $X_{it}$：时变控制变量，具体为员工任职时间、工作地点、所在国家以及员工雇用公司（数据提供公司或分包商）固定效应。
- $\beta_a$：人工智能辅助对离职的平均影响（原文变量说明采用此下标，而公式（6）使用$\beta$）。

离职涵盖自愿或非自愿离职，在数据中无法区分。标准误在员工层面聚类，采用OLS估计。因为员工仅离职一次，员工固定效应与离职变量共线，因此无法纳入员工固定效应。我们剔除所有处理组员工处理之前的观察值，因为按照构造，员工必须留任至处理时点才能获得人工智能辅助。我们还估计按人工智能部署时员工任职时间及技能划分的离职效应。

### 参考文献

附录参考文献保留原英文题录，便于学术检索和准确引用。

## References / 附录参考文献

题录依原英文保留，避免变更原始检索信息。

~~~text
Borusyak, Kirill, Xavier Jaravel, and Jann Spiess, “Revisiting Event-Study Designs: Robust and
Efficient Estimation,” The Review of Economic Studies, 91 (2024), 3253–3285.
Callaway, Brantly and Pedro H. C. Sant’Anna, “Difference-in-Differences with multiple time peri-
ods,” Journal of Econometrics, 225 (2021), 200–230.
de Chaisemartin, Clément and Xavier D’Haultfœuille, “Two-Way Fixed Effects Estimators with
Heterogeneous Treatment Effects,” American Economic Review, 110 (2020), 2964–96.
Choi, Jun Ho, Oliver Garrod, Paul Atherton, Andrew Joyce-Gibbons, Miriam Mason-Sesay, and
Daniel Björkegren, “Are LLMs Useful in the Poorest Schools? TheTeacher.AI in Sierra Leone,”
2024, https://arxiv.org/abs/2310.02982.
Gemini Team, “Gemini: A Family of Highly Capable Multimodal Models,” Google, Technical
Report, 2024, https://storage.googleapis.com/deepmind-media/gemini/gemini_1_report.
pdf.
Hartmann, Jochen, Mark Heitmann, Christian Siebert, and Christina Schamp, “More than a Feeling:
Accuracy and Application of Sentiment Analysis,” International Journal of Research in Marketing,
40 (2023), 75–87.
Hugging Face, “sentence-transformers/all-MiniLM-L6-v2,” 2023, https://huggingface.co/
sentence-transformers/all-MiniLM-L6-v2.
Koroteev, M. V., “BERT: A Review of Applications in Natural Language Processing and Under-
standing,” 2021.
Sun, Liyang and Sarah Abraham, “Estimating Dynamic Treatment Effects in Event Studies with
Heterogeneous Treatment Effects,” Journal of Econometrics, 225 (2021), 175–199.
~~~
