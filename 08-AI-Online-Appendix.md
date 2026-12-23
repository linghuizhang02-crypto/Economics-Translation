# Generative AI at Work — Online Appendix / 工作中的生成式人工智能：在线附录

[返回首页](README.md) · [正文](01-Generative-AI-at-Work.md)

原文来源：Brynjolfsson, Li & Raymond, QJE (2025). [DOI](https://doi.org/10.1093/qje/qjae044)。文章许可 CC BY-NC 4.0（非商业）；附录发布前须核对单独的权利声明。

本附录保留原图表、回归数值、原始英文图表注释及中文图表注释，常见图内标签和变量名另有中英对照。实验图内文字以原图为英语对应材料。译文为 AI 辅助初译。

## 目录 / Contents

| English | 中文 | 原附录页码 |
|---|---|---|
| A. AI System and Rollout | 人工智能系统和推广 | 2 |
| B. Average Productivity Effects | 平均生产率效应 | 5 |
| C. Impacts by Agent Skill and Tenure | 按员工技能与任职时间划分的影响 | 14 |
| D. Adherence to AI Suggestions | 人工智能建议采纳 | 19 |
| E. Worker Learning | 员工学习 | 25 |
| F. Topic Heterogeneity | 主题异质性 | 28 |
| G. Language Fluency | 语言流利度 | 31 |
| H. Textual Convergence | 文本趋同 | 34 |
| I. Experience of Work | 工作体验 | 36 |
| J. Data Appendix | 数据附录 | 40 |
| J.A Sample Construction | 样本构建 | 40 |
| J.B Construction of Key Variables | 关键变量构建 | 40 |
| J.C Empirical Specifications | 实证设定 | 47 |

[详细 J 数据附录及公式1–6](10-AI-Data-Appendix.md)

## 图表统一术语 / Figure and table labels

| English | 中文 |
|---|---|
| Res./Hr; Resolutions Per Hour | 每小时解决问题数量 |
| AHT; Average Handle Time | 平均处理时长 |
| Chats/Hr; Chats Per Hour | 每小时处理对话数量 |
| Res. Rate; Resolution Rate | 问题解决率 |
| NPS; Net Promoter Score | 净推荐值 |
| Post AI × Ever Treated | 部署后 × 是否最终接受处理 |
| Earliest Team Treatment | 团队最早处理 |
| Individual Treatment | 个体处理 |
| Observations; Number of agent_id | 观察值数；员工ID数量 |
| R-squared; DV Mean | 决定系数；因变量均值 |
| Year Month FE; Agent FE; Agent Tenure FE | 年月固定效应；员工固定效应；任职时间固定效应 |
| Other FE; Location FE; Agent Company FE | 其他固定效应；地点固定效应；雇用公司固定效应 |
| Point Estimate; Standard Error; Lower/Upper Bound | 点估计；标准误；下界/上界 |
| 95% Confidence Interval | 95%置信区间 |
| Q1–Q5; Lowest/Highest Skill | 五个五分位组；最低/最高技能 |
| Lowest/Highest Adherence | 最低/最高建议采纳率 |
| By Skill/Tenure at AI | 按部署时技能/任职时间划分 |
| Always Treated; Never Treated | 始终接受处理；从未接受处理 |
| Pre AI; Post AI; Never AI | 使用前；使用后；从未使用 |
| Months Relative to AI Deployment | 相对于人工智能部署的月数 |
| Agent Tenure (Months) | 员工任职时间（月） |
| Density; Share; Percent | 密度；占比；百分比 |
| Initial Adherence; AI Adherence | 初始采纳率；人工智能建议采纳率 |
| Within Company; Within Company-Location; Within Company-Location-Team | 公司内部；公司—地点内部；公司—地点—团队内部 |
| Non Outage; AI Outages | 非故障期间；人工智能故障 |
| High/Low Receptivity | 高/低接受程度 |
| lead; lag | 处理前的事件期；处理当期及之后的事件期 |
| Call Duration | 通话时长 |
| Most/Least Common Overall | 总体最常见/最不常见 |
| Most/Least Common within Agent | 员工内部最常见/最不常见 |
| Aggregate Problem Frequency; Agent-Specific Problem Frequency | 总体问题频率；员工特定问题频率 |
| Native Fluency; Comprehensibility | 母语流利度；可理解性 |
| US; Philippines | 美国；菲律宾 |
| Textual Similarity; Cosine Similarity | 文本相似性；余弦相似度 |
| Customer/Agent Sentiment | 客户/员工情绪 |
| Manager Assistance Requests | 要求主管协助 |
| Leaves this Month; Attrition | 当月离职；离职 |
| Payroll & taxes; Account access & management | 工资与税款；账户访问与管理 |
| Bank connections; ACH payments & transfers | 银行连接；自动清算支付与转账 |
| Other; Unsure | 其他；不确定 |
| Robust standard errors in parentheses | 括号内为稳健标准误 |
| F-statistic | F统计量 |


统计显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01（以图表原文为准）。主要系数、标准误、样本量等数字严格保留于原始图表中。

## A. AI System and Rollout / 人工智能系统和推广

### FIGURE A.I — Sample AI Output / 人工智能输出示例

原PDF第 4 页（附录页码 3）。

![人工智能输出示例](assets/appendices/ai-appendix-p04.png)

**English notes**

This figure illustrates AI-generated suggestions for customer service agents. Panel A shows a sample customer issue. Panel B displays AI-suggested responses for greeting and setting call expectations. Panel C presents an AIrecommended technical documentation excerpt from the company’s internal knowledge base. Suggestions are only visible to agents, not customers, and agents can choose to use, modify, or ignore these suggestions when responding.

**中文图注／表注**

本图展示人工智能为客服专员生成的建议。A面板展示客户问题示例，B面板展示人工智能建议的问候语及设定通话预期的回复，C面板展示人工智能从公司内部知识库推荐的技术文档摘录。建议仅对客服专员可见，客户不可见；客服专员可选择使用、修改或忽略这些建议。

**图中英文材料的中文翻译**

**A. 客户问题示例：** 客户Alex表示十分沮丧，一整天接到客户电话，称无法访问网站上的信息或网站无法加载，希望尽快修复。B. 人工智能生成的建议回复：“我完全理解，Alex！我一定可以协助您处理这个问题。请提供您账户关联的电子邮箱。”另一条建议：“很高兴认识您，Alex。很乐意帮助您尽快解决！首先我会在系统中找到您的账户，接着我们可以一步一步处理。您看可以吗？”界面阶段依次为开启、理解、推荐、关闭。C. 客户表示对高级图库照片集合感兴趣，询问订阅方式；客服专员回复：“好的，我帮您调出相关信息。”界面推荐高级照片集合、照片许可等级等技术链接。

### FIGURE A.II — Deployment Timeline / 部署时间线

原PDF第 5 页（附录页码 4）。

![部署时间线](assets/appendices/ai-appendix-p05.png)

**English notes**

This figure shows the share of agents deployed onto the AI system over the study period. Agents are deployed onto the AI system after a training session as described in Section IV.A. The small randomized control trial in August 2020 is analyzed in Section V.A.1. All data are from the firm’s internal software systems.

**中文图注／表注**

本图显示研究期间已经部署到人工智能系统的客服专员占比。员工在接受第四节A部分所述培训后加入人工智能系统。2020年8月的小规模随机对照试验在第五节A.1部分分析。全部数据来自公司的内部软件系统。

## B. Average Productivity Effects / 平均生产率效应

### TABLE A.I — Randomized Control Trial Analysis / 随机对照试验分析

原PDF第 7 页（附录页码 6）。

![随机对照试验分析](assets/appendices/ai-appendix-p07.png)

**English notes**

This table focuses on the 22 agents who were on-boarded as part of the pilot randomized control trial (RCT). Because we do not have information on the specific agents (there were around 25) selected to be part of the control group, we compare the 22 pilot-treated agents with observations for all pre-treatment agents, controlling for agent, chat year-month, and months of agent tenure fixed effects. Data are at the agent-month level, and the standard errors are clustered at the agent level.

**中文图注／表注**

本表聚焦参加试点随机对照试验（RCT）并加入系统的22名客服专员。由于缺乏被选入对照组的具体员工信息（约25人），我们将22名试点处理组员工与所有处理前员工的观察值比较，控制员工、对话年月及任职月数固定效应。数据为员工—月份层面，标准误在员工层面聚类。

### TABLE A.II — Main Effects: Company Team IV / 主要效应：公司团队工具变量估计

原PDF第 8 页（附录页码 7）。

![主要效应：公司团队工具变量估计](assets/appendices/ai-appendix-p08.png)

**English notes**

In this table we instrument agent level date of AI adoption with the minimum date of AI deployment on that agent’s team. Column 1 shows the first stage regression of earliest team adoption on individual adoption, and Columns 2 through 6 show the 2SLS estimates on measures of productivity and call quality and efficiency. Regressions follow Equation 1 and include agent level, chat-year, and months of agent tenure fixed effects. Data are available at the agent-month level, and robust standard errors are clustered at the agent level. Information on the team is missing for some workers. Workers without this information are grouped into a single “missing” team.

**中文图注／表注**

本表以员工所在团队最早部署人工智能的日期作为员工个人采用日期的工具变量。第1列展示用团队最早采用解释个人采用的第一阶段回归，第2至6列展示生产率和通话质量、效率指标的两阶段最小二乘估计。回归遵循正文公式（1），纳入员工、对话年份及任职月数固定效应。数据为员工—月份层面，稳健标准误在员工层面聚类。部分员工团队信息缺失，此类员工被统一归为“缺失”团队。

### TABLE A.III — Main Effects: Robustness to Alternative Clustering / 主要效应：不同聚类层级的稳健性

原PDF第 9 页（附录页码 8）。

![主要效应：不同聚类层级的稳健性](assets/appendices/ai-appendix-p09.png)

**English notes**

This table shows robustness of our Column 3 in Table II to different levels of clustering. Column 1 clusters our robust standard errors at the agent level; Column 2 clusters at the company/team level; and Column 3 clusters at the location (usually the agent’s city of work). City of work may include call center locations for multiple companies (e.g., our data firm and a contracted outsourcing firm). Regressions follow Equation 1 and include agent level, chatyear, and months of agent tenure fixed effects. Data are available at the agent-month level, and robust standard errors are clustered at the agent level.

**中文图注／表注**

本表展示正文表II第3列结果在不同聚类层级下的稳健性。第1列在员工层面聚类稳健标准误；第2列在公司／团队层面聚类；第3列在地点层面聚类（通常为员工工作城市）。一个城市可能包括多家公司的呼叫中心（例如数据提供公司和签约外包公司）。回归遵循公式（1），包含员工、对话年份及任职月数固定效应。数据为员工—月份层面。原注末句称稳健标准误在员工层面聚类。

### TABLE A.IV — Main Effects: Chat-Weighted / 主要效应：按对话数量加权

原PDF第 10 页（附录页码 9）。

![主要效应：按对话数量加权](assets/appendices/ai-appendix-p10.png)

**English notes**

This table presents the results of difference-in-difference regressions estimating the impact of AI model deployment on measures of productivity and agent performance. Observations are at the agent-month level, weighted by the number of chats associated with that agent-month. Post AI X Ever Treated measures the impact of AI model deployment after deployment on treated agents for resolutions per hour; average handle time; chats per hour; resolution rate; and net promoter score (NPS), an estimate of customer satisfaction. Regressions follow Equation 1 and include agent level, chat-year, and months of agent tenure fixed effects. Data are available at the agent-month level, and robust standard errors are clustered at the agent level.

**中文图注／表注**

本表报告双重差分回归结果，估计人工智能模型部署对生产率及员工绩效的影响。观察值为员工—月份层面，按该员工当月对话数量加权。Post AI × Ever Treated 衡量人工智能部署后对处理组员工每小时解决问题数量、平均处理时长、每小时对话数量、问题解决率及净推荐值（NPS，客户满意度估计指标）的影响。回归遵循公式（1），包含员工、对话年份及任职月数固定效应。数据为员工—月份层面，稳健标准误在员工层面聚类。

### TABLE A.V — Main Effects: Productivity (Resolutions per Hour), Alternative Difference-in-Difference Estimators / 主要效应：生产率（每小时解决问题数量），替代双重差分估计量

原PDF第 11 页（附录页码 10）。

![主要效应：生产率（每小时解决问题数量），替代双重差分估计量](assets/appendices/ai-appendix-p11.png)

**English notes**

This table shows the impact of AI model deployment on our main productivity outcome, resolutions per hour, using robust difference-in-differences estimators introduced in Borusyak, Jaravel, and Spiess (2024), Callaway and Sant’Anna (2021), de Chaisemartin and D’Haultfœuille (2020) and Sun and Abraham (2021). Regressions follow Equation 1 and include agent level, chat-year, and months of agent tenure fixed effects. Data are available at the agent-month level and standard errors are clustered at the agent level. Because of the number of post-treatment periods and high turnover of agents in our sample, we can only estimate five months of pre-period data using Borusyak, Jaravel, and Spiess (2024) and de Chaisemartin and D’Haultfœuille (2020).

**中文图注／表注**

本表采用Borusyak、Jaravel和Spiess（2024）、Callaway和Sant’Anna（2021）、de Chaisemartin和D’Haultfœuille（2020）及Sun和Abraham（2021）提出的稳健双重差分估计量，展示人工智能部署对主要生产率指标每小时解决问题数量的影响。回归遵循公式（1），包含员工、对话年份及任职月数固定效应；数据为员工—月份层面，标准误在员工层面聚类。由于处理后期间数量及样本内员工流动率较高，使用Borusyak等（2024）及de Chaisemartin和D’Haultfœuille（2020）估计量时，仅能估计处理前五个月的数据。

### FIGURE A.III — Event Studies, Additional Outcomes / 事件研究：其他结果指标

原PDF第 12 页（附录页码 11）。

![事件研究：其他结果指标](assets/appendices/ai-appendix-p12.png)

**English notes**

These figures plot the coefficients and 95% confidence intervals from event study regressions of AI model deployment using the Sun and Abraham (2021) interaction weighted estimator. Panel A plots the average handle time or the average duration of each technical support chat. Panel B plots the number of chats an agent completes per hour, incorporating multitasking. Panel C plots the resolution rate, the share of chats successfully resolved; and Panel D plots net promoter score, which is an average of surveyed customer satisfaction. All specifications follow Equation 1 and include agent and chat year-month and months of agent tenure fixed effects. Data are at the agent-month level, and robust standard errors are clustered at the agent level.

**中文图注／表注**

图中绘制采用Sun和Abraham（2021）交互加权估计量的人工智能部署事件研究回归系数及95%置信区间。A面板为平均处理时长，即每次技术支持对话的平均持续时间。B面板为员工每小时完成的对话数量，考虑多任务处理。C面板为问题解决率，即成功解决的对话占比；D面板为净推荐值，即调查所得平均客户满意度。所有设定遵循公式（1），纳入员工、对话年月及任职月数固定效应。数据为员工—月份层面，稳健标准误在员工层面聚类。

### FIGURE A.IV — Event Studies, Resolutions Per Hour / 事件研究：每小时解决问题数量

原PDF第 13 页（附录页码 12）。

![事件研究：每小时解决问题数量](assets/appendices/ai-appendix-p13.png)

**English notes**

This figure presents the effect of AI model deployment on our main productivity outcome, resolutions per hour, using a variety of robust dynamic difference-in-differences estimators introduced in Borusyak, Jaravel, and Spiess (2024), Callaway and Sant’Anna (2021), de Chaisemartin and D’Haultfœuille (2020) and Sun and Abraham (2021) and a standard two-way fixed effects regression model. Regressions follow Equation 1 and include agent level, chat-year, and months of agent tenure fixed effects. Data are available at the agent-month level, and robust standard errors are clustered at the agent level. Because of the number of post-treatment periods and high turnover of agents in our sample, we can only estimate five months of pre-period data using Borusyak, Jaravel, and Spiess (2024) and de Chaisemartin and D’Haultfœuille (2020).

**中文图注／表注**

本图采用Borusyak、Jaravel和Spiess（2024）、Callaway和Sant’Anna（2021）、de Chaisemartin和D’Haultfœuille（2020）、Sun和Abraham（2021）的多种稳健动态双重差分估计量及标准双向固定效应回归模型，展示人工智能部署对主要生产率指标每小时解决问题数量的效应。回归遵循公式（1），包含员工、对话年份及任职月数固定效应。数据为员工—月份层面，稳健标准误在员工层面聚类。由于处理后期间数量及样本内高员工流动率，使用Borusyak等（2024）及de Chaisemartin和D’Haultfœuille（2020）时，仅能估计处理前五个月的数据。

### FIGURE A.V — Randomized Control Trial Analysis / 随机对照试验分析

原PDF第 14 页（附录页码 13）。

![随机对照试验分析](assets/appendices/ai-appendix-p14.png)

**English notes**

This figures plots event studies focusing on the 22 agents who were on-boarded as part of the pilot randomized control trial (RCT). Because we do not have information on the specific agents (there were around 25) selected to be part of the control group, we compare the 22 RCT treated agents with observations for all pre-treatment agents, controlling for our usual agent, chat year-month, and months of agent tenure fixed effects in agent-month level regressions following Equation 1. Robust standard errors are clustered at the agent level.

**中文图注／表注**

本图绘制关注22名试点随机对照试验处理员工的事件研究。因缺少被选入对照组的具体员工（约25人）的信息，我们依据公式（1）进行员工—月份层面回归，将22名试验处理员工与所有处理前员工的观察值比较，控制通常采用的员工、对话年月及任职月数固定效应。稳健标准误在员工层面聚类。

## C. Impacts by Agent Skill and Tenure / 按员工技能与任职时间划分的影响

### TABLE A.VI — Heterogeneity of AI Impact by Skill and Tenure, Resolutions per Hour / 按技能及任职时间划分的人工智能效应异质性：每小时解决问题数量

原PDF第 16 页（附录页码 15）。

![按技能及任职时间划分的人工智能效应异质性：每小时解决问题数量](assets/appendices/ai-appendix-p16.png)

**English notes**

This table presents the results of difference-in-difference regressions estimating the impact of AI model deployment on resolutions per hour. Column 1 estimates the impact of AI access by worker skill at AI, including agent, year-month, and months of agent tenure fixed effects. Column 2 estimates the effects by worker tenure at AI deployment, including agent, year-month. and agent skill at AI deployment fixed effects. Observations are at the agent-month level, and all standard errors are clustered at the agent level.

**中文图注／表注**

本表报告双重差分回归结果，估计人工智能部署对每小时解决问题数量的影响。第1列按部署时的员工技能估计获得人工智能权限的影响，纳入员工、年月及任职月数固定效应。第2列按部署时任职时间估计效应，纳入员工、年月及部署时员工技能固定效应。观察值为员工—月份层面，所有标准误在员工层面聚类。

### FIGURE A.VI — Experience Curves by Deployment Cohort, Additional Outcomes / 按部署批次划分的经验曲线：其他结果指标

原PDF第 17 页（附录页码 16）。

![按部署批次划分的经验曲线：其他结果指标](assets/appendices/ai-appendix-p17.png)

**English notes**

These figures plot the experience curves of three groups of agents over their tenure, the x-axis, against five measures of productivity and performance. The short-dashed lines plot the performance of always-treated agents, those who start work in their first month with the AI and always have access to the AI suggestions. The long-dashed lines plot agents who are never treated. The solid lines plot agents who spend their first four months of work without the AI model and gain access to the AI during their fifth month on the job. All panels include 95% confidence intervals, and observations are at the agent-month level.

**中文图注／表注**

本图绘制三组员工的经验曲线，横轴为任职时间，对应五项生产率及绩效指标。短虚线为始终接受处理的员工，即入职首月便拥有人工智能并持续获得建议的员工。长虚线为从未接受处理的员工。实线为入职前四个月未使用人工智能模型并于任职第五个月获得权限的员工。所有面板均包含95%置信区间；观察值为员工—月份层面。

### FIGURE A.VII — Resolutions per Hour over Time / 每小时解决问题数量随时间变化

原PDF第 18 页（附录页码 17）。

![每小时解决问题数量随时间变化](assets/appendices/ai-appendix-p18.png)

**English notes**

This graph depicts the evolution of average resolutions per hour for agents following the implementation of AI assistance. The graph segments agents into three groups based on their skill level at the time of AI deployment. The triangle-symbol line represents the highest-performing third of agents, those in the top tercile of the skill index. The diamond-symbol line illustrates the progress of agents in the middle tercile, while the circle-symbol line tracks those in the bottom tercile, representing the lowest-skilled third at the time of treatment. Agents are categorized based on their skill index at the time of AI implementation. For details on the skill index construction, refer to Appendix Section J.B.

**中文图注／表注**

本图展示实施人工智能辅助后员工平均每小时解决问题数量的演变。按员工部署时的技能水平分为三组。三角形符号线表示表现最高的三分之一，即技能指数最高三分位组；菱形符号线表示中间三分位组；圆形符号线表示最低三分位组，即处理时技能最低的三分之一。技能指数按人工智能实施时点分类；指数构建详见附录J.B节。

### FIGURE A.VIII — Productivity Impacts by Adoption Cohort / 按采用批次划分的生产率效应

原PDF第 19 页（附录页码 18）。

![按采用批次划分的生产率效应](assets/appendices/ai-appendix-p19.png)

**English notes**

These figures plot the treatment effect of AI assistance on various outcomes for workers who received access to the AI model in the early, middle, or later period of the rollout. Because the AI model is periodically updated with new data and pushed to all on-boarded workers no more frequently than once a month, we focus on productivity outcomes in the first month after AI adoption in order to compare workers using earlier and later versions of the model. Data are at the agent-month; regression specification follows Equation 1; and we include chat year-month, agent, and months of tenure fixed effects. Robust standard errors are clustered at the agent level.

**中文图注／表注**

本图绘制在推广早期、中期或后期获得人工智能权限的员工各项结果的处理效应。模型定期以新数据更新，并向所有已加入员工推送，频率不高于每月一次，因此聚焦采用后第一个月的生产率结果，以比较使用早期与后期模型版本的员工。数据为员工—月份层面，回归遵循公式（1），控制对话年月、员工及任职月数固定效应。稳健标准误在员工层面聚类。

## D. Adherence to AI Suggestions / 人工智能建议采纳

### TABLE A.VII — Heterogeneity of AI Impact by Initial AI Adherence, Resolutions per Hour / 按初始建议采纳程度划分的效应异质性：每小时解决问题数量

原PDF第 21 页（附录页码 20）。

![按初始建议采纳程度划分的效应异质性：每小时解决问题数量](assets/appendices/ai-appendix-p21.png)

**English notes**

This table presents the results of difference-in-difference regressions estimating the impact of AI model deployment on resolutions per hour by initial adherence. Column 1 estimates the impact of AI access by initial adherence quintile, including agent, year-month, and months of agent tenure fixed effects. Observations are at the agent-month level, and all standard errors are clustered at the agent level. We include chat year-month, agent, and months of agent tenure fixed effects.

**中文图注／表注**

本表报告双重差分回归，估计人工智能部署对每小时解决问题数量的影响在初始采纳率上的差异。第1列按初始采纳五分位组估计获得人工智能权限的影响，包含员工、年月及任职月数固定效应。观察值为员工—月份层面，全部标准误在员工层面聚类。我们纳入对话年月、员工及任职月数固定效应。

### FIGURE A.IX — Variation in AI Adherence / 人工智能建议采纳率差异

原PDF第 22 页（附录页码 21）。

![人工智能建议采纳率差异](assets/appendices/ai-appendix-p22.png)

**English notes**

This figure plots the distribution of AI adherence, averaged at the agent-month level, weighted by the log of the number of AI recommendations for that agent-month. “Within company” refers to the overall distribution of adherence rates, adjusted by the company of employment. “Within company-location” plots residual adherence after adjusting for company and location fixed effects; and “within company-location-team” plots residuals adjusted for company, location, and team fixed effects.

**中文图注／表注**

本图绘制员工—月份层面平均人工智能建议采纳率的分布，权重为该员工当月人工智能建议数量的对数。“公司内部”表示按雇用公司调整后的采纳率整体分布；“公司—地点内部”绘制剔除公司与地点固定效应后的采纳率残差；“公司—地点—团队内部”绘制剔除公司、地点及团队固定效应后的残差。

### FIGURE A.X — Heterogeneity of AI Impact by Initial AI Adherence, Additional Outcomes / 按初始采纳率划分的人工智能效应异质性：其他结果指标

原PDF第 23 页（附录页码 22）。

![按初始采纳率划分的人工智能效应异质性：其他结果指标](assets/appendices/ai-appendix-p23.png)

**English notes**

These figures plot the impact of AI model deployment on additional measures of performance by quintile of initial adherence, the share of AI recommendations followed in the first month of treatment. Panel A plots the average handle time or the average duration of each technical support chat. Panel B graphs chats per hour, the number of chats an agent can handle per hour (including working on multiple chats simultaneously). Panel C plots the resolution rate, the share of chats successfully resolved. Panel D plots NPS, or net promoter score, an average of surveyed customer satisfaction. Data are at the agent level, and all regressions include agent and chat year-month, months of agent tenure, with more details in Appendix section J.C.

**中文图注／表注**

本图按初始采纳率（处理首月采纳人工智能建议的比例）五分位组绘制人工智能部署对其他绩效指标的影响。A面板为平均处理时长，即各技术支持对话的平均时长。B面板为员工每小时可处理对话数（含同时处理多次对话）。C面板为问题解决率，即成功解决对话的占比。D面板为净推荐值（NPS），即调查客户满意度均值。数据为员工层面，所有回归包含员工、对话年月及任职月数，详见附录J.C节。

### FIGURE A.XI — AI Adherence over Time / 人工智能建议采纳率随时间变化

原PDF第 24 页（附录页码 23）。

![人工智能建议采纳率随时间变化](assets/appendices/ai-appendix-p24.png)

**English notes**

This figure plots the share of AI suggestions followed by agents as a function of the number of months each agent has had access to the AI model. In Panel A, we divide agents into terciles based on their adherence to AI suggestions in the first month. In Panel B, we divide agents into groups based on their tenure at the firm at the time of AI model deployment. In Panel C, we divide workers into terciles of pre-deployment productivity as defined by our skill index.

**中文图注／表注**

本图绘制员工采纳的人工智能建议占比与其拥有模型权限月数之间的关系。A面板根据首月采纳率将员工划分为三分位组；B面板根据人工智能部署时的公司任职时间分组；C面板根据技能指数所定义的部署前生产率划分三分位组。

### FIGURE A.XII — Within-Agent AI Adherence over Time / 员工内部建议采纳率随时间变化

原PDF第 25 页（附录页码 24）。

![员工内部建议采纳率随时间变化](assets/appendices/ai-appendix-p25.png)

**English notes**

This figure plots the residualized percentage of AI suggestions followed by agents as a function of the number of months each agent has had access to the AI model, after controlling for agent level fixed effects. In Panel A, we divide agents into terciles based on their adherence to AI suggestions in the first month. In Panel B, we divide agents into groups based on their tenure at the firm at the time of AI model deployment. In Panel C, we divide workers into terciles of pre-deployment productivity as defined by our skill index.

**中文图注／表注**

本图绘制控制员工层面固定效应后，员工采纳人工智能建议百分比的残差与其拥有模型权限月数之间的关系。A面板根据首月采纳率划分三分位组；B面板根据部署时公司任职时间分组；C面板根据技能指数定义的部署前生产率划分三分位组。

## E. Worker Learning / 员工学习

### TABLE A.VIII — Chat Duration during AI System Outages / 人工智能系统故障期间的对话时长

原PDF第 27 页（附录页码 26）。

![人工智能系统故障期间的对话时长](assets/appendices/ai-appendix-p27.png)

**English notes**

This table shows the event study coefficients corresponding to the figures in VII. Column 1 shows the impact of AI access on call duration during non-outage periods. Column 2 shows the impact when the AI system is experiencing an outage. Column 3 shows the effects on agents who are in the top tercile of AI adherence, while Column 4 shows the impacts on agents in the lowest tercile of adherence. Observations for these OLS regressions are at the agent-chat level, and robust standard errors are clustered at the agent level. All specifications include agent, chat year-month, and months of agent tenure fixed effects.

**中文图注／表注**

本表展示对应图VII的事件研究系数。第1列展示非故障期间获得人工智能权限对通话时长的影响；第2列为系统发生故障时的影响；第3列为建议采纳率最高三分位组员工的效应；第4列为最低三分位组的效应。OLS回归观察值为员工—对话层面，稳健标准误在员工层面聚类。所有设定包含员工、对话年月及任职月数固定效应。

### FIGURE A.XIII — Sample AI Outage / 人工智能故障示例

原PDF第 28 页（附录页码 27）。

![人工智能故障示例](assets/appendices/ai-appendix-p28.png)

**English notes**

This figure plots the share of post-treatment chats with no AI suggestions during a period of a documented software outage.

**中文图注／表注**

本图绘制一次有记录的软件故障期间，处理后未收到人工智能建议的对话占比。

## F. Topic Heterogeneity / 主题异质性

### TABLE A.IX — Impact of AI on Chat Duration, by Topic Commonality / 人工智能对对话时长的影响：按主题常见程度划分

原PDF第 30 页（附录页码 29）。

![人工智能对对话时长的影响：按主题常见程度划分](assets/appendices/ai-appendix-p30.png)

**English notes**

This table shows the impact of AI model deployment on call duration by frequency of the chat topic. Regression includes controls for chat year-month, agent, and months of agent tenure. Data are at the chat level, and robust standard errors are clustered at the agent level. Appendix section J.B describes construction of topics and the regression specifications.

**中文图注／表注**

本表展示人工智能模型部署对通话时长的影响在对话主题频率上的差异。回归控制对话年月、员工及任职月数。数据为对话层面，稳健标准误在员工层面聚类。附录J.B节描述主题的构建以及回归设定（按原文表注）。

### FIGURE A.XIV — Distribution of Conversational Topics / 对话主题分布

原PDF第 31 页（附录页码 30）。

![对话主题分布](assets/appendices/ai-appendix-p31.png)

**English notes**

This figure shows the distribution of chats by common topics in our data.

**中文图注／表注**

本图展示数据中常见主题的对话分布。

**图A.XIV主题标签对照（按图中主题）**

| English | 中文 |
|---|---|
| payroll & taxes | 工资与税款 |
| account access & management | 账户访问与管理 |
| banking & reconciliation | 银行业务与对账 |
| billing & subscriptions | 账单和订阅 |
| accountant collaboration | 会计师协作 |
| account balances & transactions | 账户余额与交易 |
| payment processing & methods | 支付处理及方式 |
| technical issues & troubleshooting | 技术问题与故障排查 |
| software installation & updates | 软件安装与更新 |
| contacting customer support | 联系客户支持 |
| 1099 forms & filing | 1099表单及申报 |
| data management & security | 数据管理与安全 |
| merchant services | 商户服务 |
| tax filing & payments | 纳税申报与缴款 |
| conversion & data migration | 转换与数据迁移 |
| product activation & registration | 产品激活和注册 |
| loan management & forgiveness | 贷款管理及豁免 |
| time tracking & timesheets | 工时追踪及工时表 |
| file management & storage | 文件管理与存储 |
| invoice creation & management | 发票创建与管理 |
| customer management | 客户管理 |
| ACH payments & transfers | ACH付款及转账 |
| other | 其他 |


## G. Language Fluency / 语言流利度

### TABLE A.X — AI Impact on Language Fluency and Comprehensibility / 人工智能对语言流利度及可理解性的影响

原PDF第 33 页（附录页码 32）。

![人工智能对语言流利度及可理解性的影响](assets/appendices/ai-appendix-p33.png)

**English notes**

This table presents the results of difference-in-difference regressions estimating the impact of AI model deployment on native fluency and comprehensibility. Observations are aggregated to the agent-month level, and regressions include chat year-month, agent, and months of agent tenure fixed effects. In Columns 1 and 2, robust standard errors are clustered at the agent level, while at the agent location level in Columns 3 and 4. Appendix Section J.B describes construction of the language scores.

**中文图注／表注**

本表报告双重差分回归结果，估计人工智能部署对母语流利度和可理解性的影响。观察值汇总到员工—月份层面，回归包含对话年月、员工及任职月数固定效应。第1及2列稳健标准误在员工层面聚类，第3及4列在员工地点层面聚类。附录J.B节描述语言评分的构建。

### FIGURE A.XV — Distribution of Language Skills / 语言技能分布

原PDF第 34 页（附录页码 33）。

![语言技能分布](assets/appendices/ai-appendix-p34.png)

**English notes**

These figures show the distributions of comprehensibility and native fluency scores. We split this sample into agent-month observations for agents who eventually receive access to the AI system before deployment (“Pre AI”), after deployment (“Post AI”), and for agent-months associated with agents who never receive access (“Never AI”). Appendix Section J.B describes construction of the language scores.

**中文图注／表注**

本图显示可理解性评分和母语流利度评分的分布。将样本分为最终获得人工智能系统权限员工部署前（Pre AI）、部署后（Post AI），以及从未获得权限员工（Never AI）的员工—月份观察值。附录J.B节描述语言评分的构建。

## H. Textual Convergence / 文本趋同

### FIGURE A.XVI — Within-Agent Textual Analysis / 员工内部文本分析

原PDF第 36 页（附录页码 35）。

![员工内部文本分析](assets/appendices/ai-appendix-p36.png)

**English notes**

Panel A plots the average similarity between an agent’s chats each week and a comparison group of their conversations in the month prior to AI deployment (the gray section). Panel B plots the average difference between an agent’s pre-AI corpus of chat messages and that same agent’s post-AI corpus, controlling for year-month and agent tenure. The first bar represents the average pre-post text difference for agents in the highest quintile of pre-AI skill, and the second bar represents those in the bottom quintile. Panel C plots the average text similarity between the top and bottom quintile of agents. The circular points plot the similarity for never treated or pre-treatment agents; the square points plot the similarity for agents with access to the AI model. For agents in the treatment group, we define agent skill at AI model deployment.

**中文图注／表注**

 A面板绘制员工每周对话与部署前一个月的一组比较对话（灰色区域）之间的平均相似度。B面板绘制同一员工人工智能部署前后的对话消息语料库平均差异，控制年月和任职时间；第一根柱为部署前技能最高五分位组员工的平均前后文本差异，第二根柱为最低五分位组。C面板绘制最高与最低五分位组员工之间的平均文本相似度。圆点表示从未处理或处理前员工的相似度；方点表示具有人工智能权限员工的相似度。对处理组员工，以模型部署时技能定义员工技能。

## I. Experience of Work / 工作体验

### TABLE A.XI — Attrition / 员工离职

原PDF第 38 页（附录页码 37）。

![员工离职](assets/appendices/ai-appendix-p38.png)

**English notes**

This table presents the results of difference-in-difference regressions estimating the impact of AI model deployment on our main measure of productivity, resolutions per hour, the number of technical support problems resolved by an agent per hour (resolutions/hour). Post AI X Ever Treated captures the impact of AI model deployment on resolutions per hour. Column 1 includes agent geographic location and year-by-month fixed effects. Columns 2 and 3 include agent-level fixed effects. Column 3, our preferred specification described by Equation 1, also includes fixed effects that control for months of agent tenure. Observations for this regression are at the agent-month level, and all standard errors are clustered at the agent level. Section IV.A describes the AI rollout procedure.

**中文图注／表注**

本表原注称：利用双重差分回归估计人工智能部署对主要生产率指标每小时解决问题数量的影响，即每小时由员工解决的技术支持问题数。Post AI × Ever Treated 捕捉对每小时解决问题数量的影响；第1列包含员工地理位置及年月固定效应，第2、3列包含员工层面的固定效应，第3列为公式（1）所述首选设定，还包含控制任职月数的固定效应。观察值为员工—月份层面，全部标准误在员工层面聚类。第四节A说明部署程序。〔译者注：原表的因变量明确为 Leaves this Month（当月离职），而原表注似误用了生产率表的文字。此处保留原注，不擅自更改原文。〕

### FIGURE A.XVII — Experience of Work / 工作体验

原PDF第 39 页（附录页码 38）。

![工作体验](assets/appendices/ai-appendix-p39.png)

**English notes**

Each panel of this figure illustrates the impact of AI model deployment on aspects of the experience of work. Panel A shows average customer sentiment, while Panel B shows average agent sentiment. Sentiment is measured using SiEBERT, a fine-tuned checkpoint of a RoBERTA, an English language transformer model. Panel C plots the impacts of AI on customer sentiment by agent ex-ante productivity, and Panel D plots the effects by agent tenure when the AI is deployed. Panels E and F show the effects of AI on customer requests for manager assistance, by pre-AI agent skill and by pre-AI agent tenure. Observations for the regression are at the agent-month level; robust standard errors are clustered at the agent level; and regressions include controls for agent, chat year-month, and months-of-tenure.

**中文图注／表注**

各面板展示人工智能部署对工作体验不同方面的影响。A面板为平均客户情绪，B面板为平均员工情绪。情绪使用SiEBERT衡量，它是英语Transformer模型RoBERTA的微调检查点。C面板按员工事前生产率绘制对客户情绪的影响，D面板按部署时任职时间绘制影响；E、F面板分别按部署前员工技能和任职时间显示人工智能对客户要求主管协助的影响。回归观察值为员工—月份层面，稳健标准误在员工层面聚类，回归控制员工、对话年月及任职月数。

### FIGURE A.XVIII — Impact of AI Model Deployment on Worker Attrition / 人工智能模型部署对员工离职的影响

原PDF第 40 页（附录页码 39）。

![人工智能模型部署对员工离职的影响](assets/appendices/ai-appendix-p40.png)

**English notes**

This figure presents the results of the impact of AI model deployment on workers’ likelihood of attrition. Panel A plots the same impact by agent skill index at AI model deployment. Panel B graphs the effects of AI assistance on attrition by agent tenure at AI model deployment. All specifications include chat year and month fixed effects, as well as agent location, company, and agent tenure. Observations for these regressions, detailed in J.C, are at the agent-month, and all robust standard errors are clustered at the agent level. Regression results are in Appendix Table A.XI.

**中文图注／表注**

本图展示人工智能模型部署对员工离职可能性的影响。A面板按部署时技能指数绘制该效应，B面板按部署时任职时间绘制该效应。所有设定包括对话年份和月份固定效应以及员工地点、公司和任职时间。回归观察值为员工—月份层面，详见J.C节；稳健标准误均在员工层面聚类，回归结果见附录表A.XI。
