# Generative AI at Work｜工作中的生成式人工智能

> **翻译进度：期刊正文全章节初译（待终审）**  
> 本版补齐期刊正文各节，保留逐段英中对照。全部编号图表原始数值及图像、中文图注表注见[图表汇编](03-AI-Figures-Tables.md)，致谢、资料获取与参考文献见[文末资料](06-References-and-Supplements.md)。[在线附录A–I](08-AI-Online-Appendix.md)及[数据附录J](10-AI-Data-Appendix.md)已补齐初译与公式、图表整理；全文仍需人工校对。

## 文献与版权 / Citation & License

- 原文：Brynjolfsson, E., Li, D., & Raymond, L. (2025). Generative AI at Work. The Quarterly Journal of Economics, 140(2), 889–942.
- DOI：[10.1093/qje/qjae044](https://doi.org/10.1093/qje/qjae044)
- 原文版权归原作者及出版方相应权利人所有。
- 原文许可：[CC BY-NC 4.0（非商业用途）](https://creativecommons.org/licenses/by-nc/4.0/)
- 中文译稿：AI 辅助初译，课程使用者需人工核校；未获原作者或期刊审定，不代表其观点。
- 本文件是原文章的翻译改编稿；中文译文按原文许可发布。另有权利声明的第三方材料不因原文开放许可而自动授权。
- 已译范围：正式期刊摘要、第一至第八节正文初译（pp. 889–936）；编号图表见独立汇编。正文方程（1）已整理；在线附录已另行整理（52页原件）。

[返回项目首页](README.md)

## Abstract / 摘要

**English**  
We study the staggered introduction of a generative AI–based conversational assistant using data from 5,172 customer-support agents. Access to AI assistance increases worker productivity, as measured by issues resolved per hour, by 15% on average, with substantial heterogeneity across workers. The effects vary significantly across different agents. Less experienced and lower-skilled workers improve both the speed and quality of their output, while the most experienced and highest-skilled workers see small gains in speed and small declines in quality. We also find evidence that AI assistance facilitates worker learning and improves English fluency, particularly among international agents. While AI systems improve with more training data, we find that the gains from AI adoption are largest for moderately rare problems, where human agents have less baseline experience but the system still has adequate training data. Finally, we provide evidence that AI assistance improves the experience of work along several dimensions: customers are more polite and less likely to ask to speak to a manager. JEL codes: D80, J24, M15, M51, O33.

**中文译文**  
本文使用5,172名客服专员的数据，研究基于生成式人工智能的对话助手分批引入所产生的影响。获得AI辅助后，以每小时解决的问题数量衡量的员工生产率平均提高15%，不同员工之间存在显著的异质性。其影响因员工而异。经验较少、技能较低的员工在产出速度与质量上均有所改善，而经验最丰富、技能最高的员工速度略有提升，质量则略有下降。我们还发现，AI辅助能够促进员工学习，提高英语流利程度，尤其对国际员工而言。虽然更多训练数据能够改善AI系统，但我们发现，AI采用的收益在相对少见的问题上最大：在这些问题上，员工的初始经验较少，而系统仍具有充分的训练数据。最后，我们提供证据表明，AI辅助能够从多个方面改善工作体验：客户更加礼貌，也更少要求与主管交谈。JEL分类代码：D80、J24、M15、M51、O33。

## Introduction / 引言

**English**  
The emergence of generative artificial intelligence (AI) has attracted significant attention for its potential economic impact. Although various generative AI tools have performed well in laboratory settings, questions remain about their effectiveness in the real world, where they may encounter unfamiliar problems, face organizational resistance, or provide misleading information (Peng et al. 2023a; Roose 2023).

**中文译文**  
生成式人工智能（AI）的出现因其潜在的经济影响而引起广泛关注。尽管多种生成式AI工具在实验室环境中表现良好，但它们在现实世界中的有效性仍存在疑问。在现实中，它们可能遇到不熟悉的问题、面临组织内部的阻力，或者提供误导性信息（Peng等，2023a；Roose，2023）。

**English**  
We provide early evidence on the effect of generative AI deployed at scale in the workplace. We study the adoption of a generative AI tool that provides conversational support to customer-service agents. We find that access to AI assistance increases the productivity of agents by 15%, as measured by the number of customer issues they are able to resolve per hour. The gains accrue disproportionately to less experienced and lower-skill customersupport workers indicating that generative AI systems may be capable of capturing and disseminating the behaviors of the most productive agents.

**中文译文**  
本文提供了生成式AI在工作场所大规模部署后产生影响的早期证据。我们研究一种为客服专员提供对话支持的生成式AI工具的采用情况。结果表明，获得AI辅助后，以每小时成功解决的客户问题数量衡量的专员生产率提高15%。生产率提升更多地集中于经验较少、技能较低的客服专员，这说明生成式AI系统可能能够捕捉并传播生产率最高的专员所采用的行为方式。

**English**  
Computers and software have transformed the economy with their ability to perform certain tasks with far more precision, speed, and consistency than humans. To be effective, these systems typically require explicit and detailed instructions for how to transform inputs into outputs: a software engineer must program computers. Despite significant advances in traditional computing, many workplace activities, such as writing emails, analyzing data, or creating presentations, are difficult to codify and have therefore defied computerization.

**中文译文**  
计算机和软件能够以远超人类的精确度、速度和一致性完成某些任务，从而改变了经济。为了有效运行，这些系统通常需要明确且详细的指令，规定如何将输入转化为输出，即软件工程师必须对计算机进行编程。尽管传统计算技术已经取得重大进步，但许多工作场所中的活动，例如撰写电子邮件、分析数据或制作演示文稿，难以编码，因此一直难以实现计算机化。

**English**  
Machine learning (ML) algorithms work differently from traditional computer programs. Instead of requiring explicit instructions, machine learning algorithms infer instructions from examples. Given a training set of images, for instance, ML systems can learn to recognize specific individuals without requiring a list of the physical features that identify a given person. As a result, ML systems can perform tasks even when no instructions exist (Polanyi 1966; Autor 2014; Brynjolfsson and Mitchell 2017). The data to train these ML systems is often generated by human workers, who naturally vary in their abilities. As a result, ML tools may differentially introduce lower-performing workers to new skills and techniques, causing varied productivity shifts even among workers engaged in the same task.

**中文译文**  
机器学习（ML）算法的运行方式不同于传统计算机程序。机器学习算法无须明确指令，而是从示例中推断指令。例如，给定一组用于训练的图像，机器学习系统能够学习识别特定个体，而不必事先列出用于识别某个人的身体特征。因此，即使不存在明确指令，机器学习系统也能执行任务（Polanyi，1966；Autor，2014；Brynjolfsson和Mitchell，2017）。用于训练这些机器学习系统的数据通常由人类员工生成，而员工能力天然存在差异。因此，机器学习工具可能使表现较差的员工以不同程度接触新的技能和方法，即使员工从事相同的任务，也可能产生不同的生产率变化。

**English**  
We study the effect of generative AI on productivity and worker experience in the customer-service sector, an industry with one of the highest surveyed rates of AI adoption (Chui et al. 2021). We examine the staggered deployment of a chat assistant, using data from 5,172 customer-support agents working for a Fortune 500 firm that sells business-process software. The tool we study is built on Generative Pre-trained Transformer 3 (GPT3), a member of the GPT family of large language models developed by OpenAI (OpenAI 2023). The AI system monitors customer chats and provides agents with real-time suggestions for how to respond. The AI system is designed to augment agents, who remain responsible for the conversation and are free to ignore or edit the AI’s suggestions.

**中文译文**  
我们研究生成式AI对客户服务行业的生产率与员工工作体验的影响，该行业在调查中属于AI采用率最高的行业之一（Chui等，2021）。我们使用一家销售业务流程软件的《财富》世界500强企业中5,172名客服专员的数据，考察聊天助手的分批部署。研究的工具基于生成式预训练变换器3（GPT-3），它属于OpenAI开发的GPT系列大语言模型（OpenAI，2023）。AI系统监测客户聊天内容，为专员实时提供如何回复的建议。该系统旨在增强专员的工作能力；专员仍对对话负责，并可以自由忽略或编辑AI建议。

**English**  
We have four sets of findings.

**中文译文**  
本文有四组研究发现。

**English**  
First, AI assistance increases worker productivity, resulting in a 15% increase in the number of chats that an agent successfully resolves per hour. These productivity increases are based on shifts in three components of overall productivity: a decline in the time it takes an agent to handle an individual chat, an increase in the number of chats that an agent handles per hour (agents may handle multiple chats at once), and a small increase in the share of chats that are successfully resolved.

**中文译文**  
第一，AI辅助提高了员工生产率，使专员每小时成功解决的聊天数量增加15%。这种生产率增长源于整体生产率的三个构成因素发生变化：处理单次聊天所需的时间缩短，每小时处理的聊天数量增加（专员可以同时处理多场聊天），以及成功解决的聊天占比小幅上升。

**English**  
Second, the impact of AI assistance varies widely among agents. Less skilled and less experienced workers improve significantly across all productivity measures, including a 30% increase in the number of issues resolved per hour. The AI tool also helps newer agents to move more quickly down the experience curve: treated agents with two months of tenure perform just as well as untreated agents with more than six months of tenure. In contrast, AI has little effect on the productivity of higher-skilled or more experienced workers. Indeed, we find evidence that AI assistance leads to a small decrease in the quality of conversations conducted by the most skilled agents. These results contrast, in spirit, with studies that find evidence of skill-biased technical change for earlier waves of computer technology and robotics (Bresnahan, Brynjolfsson, and Hitt 2002; Bartel, Ichniowski, and Shaw 2007; Dixon, Hong, and Wu 2020).

**中文译文**  
第二，AI辅助的影响在不同专员之间存在较大差异。技能较低、经验较少的员工在所有生产率指标上均有显著改善，包括每小时解决问题的数量增长30%。AI工具还帮助新员工更快地沿经验曲线取得进步：使用AI且任职两个月的员工，与未使用AI且任职超过六个月的员工表现相当。相比之下，AI对技能较高或经验更丰富员工的生产率影响很小。事实上，我们发现AI辅助使技能最高员工的对话质量略有下降。从研究结论的基本含义来看，这与以往关于计算机技术及机器人技术的研究所发现的技能偏向型技术变革有所不同（Bresnahan、Brynjolfsson和Hitt，2002；Bartel、Ichniowski和Shaw，2007；Dixon、Hong和Wu，2020）。

**English**  
Third, we investigate the mechanism underlying our main findings. Agents who follow AI recommendations more closely see larger gains in productivity, and adherence rates increase over time. We also find that experience with AI recommendations can lead to durable learning. Using data on software outages— periods when the AI’s output is unexpectedly interrupted due to technical issues—we find that workers see productivity gains relative to their pre-AI baseline even when AI recommendations are unavailable. The gains are most pronounced among workers who had greater exposure to AI and followed AI suggestions more closely. In addition, we examine the heterogeneous impact of AI access by the technical support conversation topics that agents encounter. While AI systems improve with access to more training data, we find that the gains to AI adoption—when used to complement human workers—are largest for relatively rare problems, perhaps because agents are already capable of addressing the problems they encounter most frequently. When there is insufficient training data for a topic, the system may not provide suggestions at all. We further analyze the text of agents’ chats and provide evidence that access to AI improves their Englishlanguage fluency, especially among international agents. Finally, we compare the text of conversations before and after AI and provide suggestive evidence that AI adoption drives convergence in communication patterns: low-skill agents begin communicating more like high-skill agents.

**中文译文**  
第三，我们考察主要研究结果背后的机制。更严格遵循AI建议的专员获得了更大的生产率提升，且建议采纳率随时间提高。我们还发现，接触AI建议能够带来持久性学习。利用软件中断期间的数据——即由于技术问题导致AI输出意外中断的时期——我们发现，即使AI建议不可用，员工生产率相较于使用AI前的基准水平仍有所提高。对于接触AI更多且更严格遵循AI建议的员工，这种提升最为明显。此外，我们考察AI使用权限对专员遇到的不同技术支持对话主题所产生的异质性影响。虽然AI系统能够随训练数据增加而改善，但我们发现，当AI用于辅助人类员工时，采用AI的收益在相对少见的问题上最大，可能是因为员工已经能够处理最常遇到的问题。如果某一主题的训练数据不足，系统甚至可能不提供建议。我们进一步分析专员的聊天文本，发现获得AI辅助能提高其英语流利程度，尤其是国际员工。最后，我们比较使用AI前后的对话文本，提供了初步证据表明AI采用推动沟通模式趋同：低技能专员开始采用更接近高技能专员的沟通方式。

**English**  
Fourth, we focus on the dynamics between agents and customers. Contact-center (formerly known as call center) work is often challenging, with agents frequently facing hostile interactions from anonymous, frustrated customers. Many agents also work overnight shifts to align with U.S. business hours due to the prevalence of offshoring. While AI assistance can help agents communicate more effectively, it may risk making agents seem mechanical or inauthentic.

**中文译文**  
第四，我们关注专员与客户之间的互动变化。联络中心（以前称为呼叫中心）的工作往往具有挑战性，专员经常遭遇匿名且感到沮丧的客户所表现出的敌意。由于离岸外包普遍存在，许多专员还需要在夜间工作，以配合美国营业时间。虽然AI辅助能够帮助专员更有效地沟通，但也可能使专员显得机械或不够真诚。研究发现，获得AI辅助使客户对专员的态度明显改善，这体现在客户消息的语气中。客户也更少通过要求与主管交谈来质疑专员的能力。值得注意的是，这些变化同时伴随员工离职率下降，主要源于新员工留任率提高。

**English**  
Our findings show that access to AI assistance significantly improves customer treatment of agents, as reflected in the tone of customer messages. Customers are also less likely to question agents’ competence by asking to speak to a supervisor. Notably, these changes come alongside a decrease in worker attrition, which is driven by the retention of newer workers. Our findings show that access to generative AI suggestions can increase the productivity of individual workers and improve their experience of work. We emphasize that these findings capture medium-run effects in a single firm. Our article is not designed to shed light on the aggregate employment or wage effects of generative AI tools. In the longer run, firms may respond to increasing productivity among novice workers by hiring more of them or by seeking to develop more powerful AI systems that replace labor altogether. While the introduction of generative AI may increase demand for lower-skill labor within an occupation, the equilibrium response to AI assistance may lead to acrossoccupation shifts in labor demand that instead benefit higher-skill workers (Autor, Levy, and Murnane 2003; Acemoglu and Restrepo 2018; Acemoglu 2024). Unfortunately, our data do not allow us to observe changes in wages, overall labor demand, or the skill composition of workers hired at the firm.

**中文译文**  
本文研究结果显示，获得生成式AI建议能够提高员工个人生产率，并改善其工作体验。我们强调，本文结果反映的是单一企业的中期影响，并非旨在揭示生成式AI工具对总体就业或工资的影响。从长期来看，企业可能因为新员工生产率提高而雇用更多此类员工，也可能通过开发更强大的AI系统来替代劳动。尽管引入生成式AI可能增加某一职业内部对低技能劳动力的需求，但AI辅助引发的均衡调整可能使劳动力需求在不同职业之间转移，反而使高技能员工受益（Autor、Levy和Murnane，2003；Acemoglu和Restrepo，2018；Acemoglu，2024）。遗憾的是，我们的数据无法观察工资、总体劳动力需求或企业所雇员工技能构成的变化。

**English**  
The results also underscore the longer-term challenges raised by the adoption of AI systems. In our data, top workers increase their adherence to AI recommendations, even though those recommendations marginally decrease the quality of their conversations. Yet with fewer original contributions from the most skilled workers, future iterations of the AI model may be less effective in solving new problems. Our work therefore raises questions about how these dynamics play out over the long run.

**中文译文**  
研究结果还凸显了采用AI系统带来的长期挑战。在我们的数据中，表现最好的员工提高了对AI建议的采纳程度，尽管这些建议使其对话质量略有下降。然而，如果技能最高的员工提供的原创内容减少，未来迭代的AI模型在解决新问题方面可能会变得不那么有效。因此，本文提出了这些动态关系将在长期如何发展的研究问题。

**English**  
This article is related to a large literature on the effect of technological adoption on worker productivity and the organization of work (Rosen 1981; Autor, Katz, and Krueger 1998; Brynjolfsson and Hitt 2000; Athey and Stern 2002; Bartel, Ichniowski, and Shaw 2007; Acemoglu et al. 2007; Bloom et al. 2014; Michaels, Natraj, and Van Reenen 2014; Garicano and Rossi-Hansberg 2015; Hoffman, Kahn, and Li 2018; Acemoglu and Restrepo 2020; Felten, Raj, and Seamans 2023). Many of these studies, particularly those focused on information technologies, find evidence that IT complements higher-skill or more educated workers (Bresnahan, Brynjolfsson, and Hitt 2002; Akerman, Gaarder, and Mogstad 2015; Taniguchi and Yamada 2022). For instance, Bartel, Ichniowski, and Shaw (2007) find that firms that adopt IT tend to use more skilled labor and adoption is associated with increased skill requirements for machine operators in valve manufacturing. Other research investigates how technology affects workers based on their educational attainment and occupation. Acemoglu and Restrepo (2020) find that the negative effects of robots on employment are most pronounced for workers in blue-collar occupations who lack a college education.

**中文译文**  
本文与有关技术采用影响员工生产率及工作组织方式的大量文献相关（Rosen，1981；Autor、Katz和Krueger，1998；Brynjolfsson和Hitt，2000；Athey和Stern，2002；Bartel、Ichniowski和Shaw，2007；Acemoglu等，2007；Bloom等，2014；Michaels、Natraj和Van Reenen，2014；Garicano和Rossi-Hansberg，2015；Hoffman、Kahn和Li，2018；Acemoglu和Restrepo，2020；Felten、Raj和Seamans，2023）。其中许多研究，尤其是关注信息技术的研究，发现信息技术与高技能或高学历员工存在互补关系（Bresnahan、Brynjolfsson和Hitt，2002；Akerman、Gaarder和Mogstad，2015；Taniguchi和Yamada，2022）。例如，Bartel、Ichniowski和Shaw（2007）发现，采用信息技术的企业往往使用更多高技能劳动力，信息技术的采用也与阀门制造业机器操作员技能要求的提高相关。其他研究依据教育程度和职业考察技术如何影响员工。Acemoglu和Restrepo（2020）发现，机器人对就业的负面影响在未接受大学教育的蓝领职业员工中最为显著。

**English**  
Fewer studies focus on AI-based technologies, generative or not. Zolas et al. (2020), Acemoglu et al. (2022), and Calvino and Fontanelli (2023) examine economy-wide data from the United States and the Organisation for Economic Co-operation and Development (OECD), finding that the adoption of AI tools is concentrated among larger and younger firms with relatively high productivity. So far, evidence is mixed on the effects of AI on productivity. Acemoglu et al. (2022) find no detectable relationship between investments in AI-specific tools and firm outcomes, and Babina et al. (2024) find evidence of a positive relationship between firms’ AI investments and their subsequent growth and valuations. All the studies stress that determining the productivity effects of AI technologies is difficult because AI-adopting firms differ substantially from non-adopters.

**中文译文**  
关注AI技术（无论是否为生成式）的研究相对较少。Zolas等（2020）、Acemoglu等（2022）以及Calvino和Fontanelli（2023）考察了美国和经济合作与发展组织（OECD）的全经济范围数据，发现AI工具的采用集中于规模较大、成立时间较短且生产率较高的企业。迄今为止，关于AI对生产率影响的证据并不一致。Acemoglu等（2022）未发现专门AI工具投资与企业经营结果之间存在可检测的关系；Babina等（2024）则发现企业AI投资与随后企业增长及估值之间存在正相关。所有这些研究均强调，确定AI技术的生产率效应十分困难，因为采用AI的企业与未采用AI的企业之间存在显著差异。

**English**  
Other studies present mixed findings on the effects of AI tools on decision making, often revealing challenges in human-AI collaboration. As an example of a positive finding, Kanazawa et al. (2022) find that a non-generative AI tool which suggests customer-rich routes to taxi drivers reduces their search time by 5%, with the least experienced drivers benefiting the most. By contrast, several other studies find that humans assisted by AI make worse decisions than do either humans or AI alone (Hoffman, Kahn, and Li 2018; Poursabzi-Sangdeh et al. 2021; Angelova, Dobbie, and Yang 2023; Agarwal et al. 2023). In fact, a meta-analysis of more than 100 experimental studies concludes that on average, human-AI collaborations underperform both the AI alone and the best human decision makers (Vaccaro, Almaatouq, and Malone 2024). These results underscore the particular challenges introduced when using AI-based tools designed to augment human decision making.

**中文译文**  
其他研究关于AI工具对决策影响的结论并不一致，并且经常揭示人机协作面临的挑战。作为正面结果的例子，Kanazawa等（2022）发现，一种向出租车司机推荐乘客密集路线的非生成式AI工具使司机寻找乘客的时间减少5%，且经验最少的司机获益最多。相比之下，其他多项研究发现，AI辅助下的人类决策质量低于人类单独决策或AI单独决策（Hoffman、Kahn和Li，2018；Poursabzi-Sangdeh等，2021；Angelova、Dobbie和Yang，2023；Agarwal等，2023）。事实上，对100多项实验研究进行的元分析得出结论：平均而言，人机协作的表现低于单独使用AI以及表现最佳的人类决策者（Vaccaro、Almaatouq和Malone，2024）。这些结果凸显了使用旨在增强人类决策能力的AI工具时所面临的特殊挑战。

**English**  
We provide micro-level evidence on the adoption of a generative AI tool across thousands of workers employed by a specific firm and its subcontractors. Our work is closely related to several other studies examining the effects of generative AI in lab-like settings. Peng et al. (2023b) recruited software engineers for a specific coding task (writing an HTTP server in JavaScript) and show that those given access to the AI tool GitHub Copilot complete this task twice as quickly as a control group. Similarly, Noy and Zhang (2023) conduct an online experiment showing that subjects given access to ChatGPT complete professional writing tasks more quickly. In the legal domain, Choi and Schwarcz (2023) show that AI assistance helps law students on a law school exam, whereas in management consulting, Dell’Acqua et al. (2023) find that access to GPT-4 suggestions improves the quality of responses on some management consulting tasks, but can negatively affect performance on tasks outside its capabilities. Consistent with our findings, Noy and Zhang (2023), Choi and Schwarcz (2023), Peng et al. (2023a), and Dell’Acqua et al. (2023) find that generative AI assistance compresses the productivity distribution, with lower-skill workers driving the bulk of improvements.

**中文译文**  
本文提供了一家特定企业及其分包商数千名员工采用生成式AI工具的微观证据。我们的研究与若干在类似实验室环境下考察生成式AI影响的研究密切相关。Peng等（2023b）招募软件工程师完成一项特定编程任务（使用JavaScript编写HTTP服务器），发现获得AI工具GitHub Copilot的参与者完成任务的速度是对照组的两倍。类似地，Noy和Zhang（2023）开展了在线实验，表明获得ChatGPT使用权限的受试者能够更快完成专业写作任务。在法律领域，Choi和Schwarcz（2023）发现AI辅助能帮助法学院学生完成考试；在管理咨询领域，Dell’Acqua等（2023）发现，获得GPT-4建议能够提高某些管理咨询任务的回答质量，但在超出其能力范围的任务上可能对表现产生负面影响。与本文结果一致，Noy和Zhang（2023）、Choi和Schwarcz（2023）、Peng等（2023a）以及Dell’Acqua等（2023）发现生成式AI辅助使生产率分布更加集中，其中绝大部分生产率提升由低技能员工贡献。

**English**  
This article provides new evidence of longer-term effects in a real-world workplace where we also track patterns of learning, customer-side effects, and changes in the experience of work.

**中文译文**  
本文在真实工作场所中提供了有关较长期影响的新证据，并进一步追踪了学习模式、对客户的影响以及工作体验的变化。

## II. Generative AI and Large Language Models / 生成式人工智能与大语言模型

### II.A. Technical Primer / 技术基础

**English**  
The rapid pace of AI development and public release tools such as ChatGPT, GitHub Copilot, and DALL-E have attracted widespread attention, optimism, and alarm (White House 2022). Such tools are examples of “generative AI” a class of machine learning technologies that can generate new content—such as text, images, music, and video—by analyzing patterns in existing data. This paper focuses on an important class of generative AI: large language models (LLMs). LLMs are neural network models designed to process sequential data (Bubeck et al. 2023). An LLM is trained by learning to predict the next word in a sequence, given what has come before, drawing on a large corpus of text, such as Wikipedia, digitized books, and portions of the internet. From its knowledge base of the statistical co-occurrence of words, the LLM generates new text that is grammatically correct and semantically meaningful. Although LLM implies human language, these techniques can also be used to produce other forms of sequential data (text), such as computer code, protein sequences, audio, and chess moves (Eloundou et al. 2023).

**中文译文**  
人工智能的快速发展，以及ChatGPT、GitHub Copilot和DALL-E等工具的公开发布，引起了广泛关注、乐观预期及担忧（White House，2022）。这些工具是“生成式人工智能”的代表。生成式人工智能是一类机器学习技术，可以通过分析现有数据中的模式生成新的内容，例如文本、图像、音乐和视频。本文关注生成式人工智能的一类重要技术，即大语言模型（LLM）。大语言模型是为处理序列数据而设计的神经网络模型（Bubeck等，2023）。大语言模型利用维基百科、数字化书籍及部分互联网内容等大规模文本语料，通过根据前文预测序列中的下一个词进行训练。模型依据关于词语统计共现关系的知识，生成语法正确且语义合理的新文本。尽管大语言模型这一名称意味着人类语言，但这些技术也可用于生成其他形式的序列数据（文本），例如计算机代码、蛋白质序列、音频及国际象棋走法（Eloundou等，2023）。

**English**  
Four factors are driving improvements in generative AI: computing scale, earlier innovations in model architecture, the ability to pretrain using large amounts of unlabeled data, and refinements in training techniques (Radford et al. 2018; Radford et al. 2019; Ouyang et al. 2022; Liu et al. 2023).

**中文译文**  
推动生成式人工智能进步的因素有四个：计算规模、模型架构上的早期创新、利用大量无标签数据进行预训练的能力以及训练技术的完善（Radford等，2018；Radford等，2019；Ouyang等，2022；Liu等，2023）。

**English**  
The quality of LLMs is strongly dependent on scale: the amount of computing power used for training, the number of model parameters, and the data set size (Kaplan et al. 2020). The GPT-3 model included 175 billion parameters, was trained on 300 billion tokens, and incurred approximately $5 million in training costs. The GPT-4 model includes 1.8 trillion parameters and was trained on 13 trillion tokens at an estimated computing-only cost of $65 million (Li 2020; Brown et al. 2020; Patel and Wong 2023).

**中文译文**  
大语言模型的质量在很大程度上取决于规模，即训练所使用的算力、模型参数数量以及数据集大小（Kaplan等，2020）。GPT-3模型包含1,750亿个参数，在3,000亿个词元上训练，训练成本约500万美元。GPT-4模型包含1.8万亿个参数，据估计，在13万亿个词元上训练，仅计算成本便达到6,500万美元（Li，2020；Brown等，2020；Patel和Wong，2023）。

**English**  
Modern LLMs use two earlier key innovations in model architecture: positional encoding and self-attention. Positional encodings keep track of the order in which a word occurs in a given input. Self-attention assigns importance weights to each word in the context of the entire input text. Together, these technological advances enable models to capture long-range semantic relationships in an input text, even when that text is broken up into smaller segments and processed in parallel (Bahdanau, Cho, and Bengio 2015; Vaswani et al. 2017).

**中文译文**  
现代大语言模型使用两项早期的关键架构创新：位置编码和自注意力机制。位置编码记录词语在给定输入中出现的顺序。自注意力机制根据整个输入文本的上下文，为每个词语分配重要性权重。这些技术进步共同使模型能够捕捉输入文本中的远距离语义关系，即使文本被拆分成较小片段并行处理也不例外（Bahdanau、Cho和Bengio，2015；Vaswani等，2017）。

**English**  
These innovations in model architecture enable LLMs to train on large amounts of unlabeled data from sources such as Reddit and Wikipedia. Unlabeled data are far more prevalent than labeled data, allowing LLMs to learn about natural language on a much larger training corpus (Brown et al. 2020). By seeing, for example, that the word “yellow” is more likely to be observed with “banana” or “sun” or “rubber duckie,” the model can learn about semantic and grammatical relationships without explicit guidance (Radford et al. 2018). This approach enables LLMs to learn a foundational understanding of language patterns and relationships that can be adapted or fine-tuned for a specific task.

**中文译文**  
模型架构上的这些创新使大语言模型能够使用来自Reddit和维基百科等来源的大量无标签数据进行训练。无标签数据远比带标签数据普遍，使大语言模型能够利用规模大得多的训练语料学习自然语言（Brown等，2020）。例如，通过观察到“黄色”一词更可能与“香蕉”“太阳”或“橡皮小鸭”同时出现，模型无须明确指导便能学习语义及语法关系（Radford等，2018）。这种方法使大语言模型能够形成对语言模式和关系的基础理解，并可以针对特定任务进行调整或微调。

**English**  
Fine-tuning can refine general-purpose LLMs’s output to match the priorities of a specific setting (Ouyang et al. 2022; Liu et al. 2023). Fine-tuning can help eliminate factually incorrect or inappropriate responses or prioritize a particular tone of response. Such improvements make a general-purpose model better suited to its specific application (Ouyang et al. 2022). For example, a model trained to generate social media content can be further trained on labeled data that contain not just the content of a post but also information on the user engagement it attracts.

**中文译文**  
微调可以优化通用大语言模型的输出，使其符合特定情境中的优先目标（Ouyang等，2022；Liu等，2023）。微调有助于消除事实错误或不适当的回复，或使模型优先使用特定的回复语气。这些改进使通用模型更适合具体应用（Ouyang等，2022）。例如，一个用于生成社交媒体内容的模型可以进一步使用带标签的数据训练，其中不仅包含帖子的内容，还包含帖子所吸引的用户互动信息。

**English**  
Together, these innovations in computing scale, model architecture, and training have generated meaningful improvements in model performance. The Generative Pre-trained Transformer (GPT) family of models, in particular, has attracted considerable attention for outperforming humans on tests such as the U.S. bar exam (Liu et al. 2023; Bubeck et al. 2023; OpenAI 2023).

**中文译文**  
计算规模、模型架构及训练方法上的这些创新共同显著改善了模型性能。尤其是生成式预训练变换器（GPT）系列模型，由于在美国律师资格考试等测试中表现超过人类而获得广泛关注（Liu等，2023；Bubeck等，2023；OpenAI，2023）。

### II.B. The Economic Effects of Generative AI / 生成式人工智能的经济影响

**English**  
Computers have historically excelled at executing preprogrammed instructions, making them particularly effective at tasks that can be described by explicit rules (Autor 2014). Consequently, computerization has disproportionately decreased the demand for workers performing routine and repetitive tasks such as data entry, bookkeeping, and assembly line work, reducing wages in these jobs (Acemoglu and Autor 2011). At the same time, computerization has increased the demand for workers who have complementary skills such as programming, data analysis, and research. As a result, technology-related shifts in the labor market have contributed to increased wage inequality in the United States and have been linked to a variety of organizational changes (Katz and Murphy 1992; Brynjolfsson and Hitt 2000; Bresnahan, Brynjolfsson, and Hitt 2002; Autor, Levy, and Murnane 2003; Baker and Hubbard 2003; Michaels, Natraj, and Van Reenen 2014; OECD 2023).

**中文译文**  
计算机历来擅长执行预先编程的指令，因此在能够用明确规则描述的任务中尤为有效（Autor，2014）。因此，计算机化使从事例行和重复性任务（如数据录入、簿记和流水线作业）的员工需求不成比例地减少，并降低了这些岗位的工资（Acemoglu和Autor，2011）。同时，计算机化增加了对具备编程、数据分析和研究等互补技能的员工的需求。因此，与技术相关的劳动力市场变化加剧了美国工资不平等，并与多种组织变革有关（Katz和Murphy，1992；Brynjolfsson和Hitt，2000；Bresnahan、Brynjolfsson和Hitt，2002；Autor、Levy和Murnane，2003；Baker和Hubbard，2003；Michaels、Natraj和Van Reenen，2014；OECD，2023）。

**English**  
In contrast, generative AI tools do not require explicit instructions to perform tasks. If asked to write an email denying an employee a raise, generative AI tools will likely respond with a professional and conciliatory note. The model will have seen many examples of workplace communication without the need for a programmer to explicitly define what professional writing looks like. These machine learning methods behind AI enable computers to perform nonroutine tasks that rely on tacit knowledge and experience. AI has shown promise on tasks traditionally dominated by highly skilled professionals insulated from prior waves of automation, including complex mathematics, scientific analysis, and financial modeling. For example, Github Copilot, an AI tool that generates code suggestions for programmers, has achieved impressive performance on technical coding questions and, if asked, can provide natural language explanations of how the code it produces works (Nguyen and Nadi 2022; Zhao 2023). In addition, beyond learning to predict good outcomes from human-generated data, ML models can implicitly identify characteristics or patterns of behavior that distinguish high and low performers. Generative AI could replace lower-skill workers with AI-based tools or they may use them to help lower-skill, less experienced workers get up to speed more quickly. Together, the rise of generative AI has the potential to significantly alter the established relationships among technology, labor productivity, and economic inequality (White House 2022).

**中文译文**  
相比之下，生成式人工智能工具执行任务不需要明确指令。如果要求其撰写一封拒绝员工加薪的电子邮件，生成式人工智能工具很可能给出措辞专业且缓和的回复。模型已经接触了许多职场沟通的示例，无须程序员明确定义何为专业写作。人工智能背后的这些机器学习方法使计算机能够执行依赖隐性知识和经验的非例行任务。人工智能在复杂数学、科学分析及金融建模等传统上由高技能专业人士主导、且此前未受到自动化浪潮冲击的任务中展现出潜力。例如，为程序员生成代码建议的人工智能工具GitHub Copilot在技术编程问题上的表现令人印象深刻，而且如果受到询问，它还可用自然语言解释所生成代码的运行原理（Nguyen和Nadi，2022；Zhao，2023）。此外，机器学习模型不仅可以从人类生成的数据中学习预测良好结果，还能够隐式识别区分高绩效和低绩效人员的特征或行为模式。生成式人工智能可能使人工智能工具替代低技能员工，也可能被用于帮助技能较低、经验较少的员工更快胜任工作。总体而言，生成式人工智能的兴起有可能显著改变技术、劳动生产率与经济不平等之间既有的关系（White House，2022）。

**English**  
Despite their potential, generative AI tools face significant challenges in real-world applications. At a technical level, popular LLM-based tools, such as ChatGPT, have been shown to produce false or misleading information unpredictably, raising concerns about their reliability in high-stakes situations. While LLM models often perform well on specific tasks in the lab (OpenAI 2023; Peng et al. 2023b; Noy and Zhang 2023), the types of problems that workers encounter in real-world settings are likely to be broader and less predictable. Furthermore, generative AI tools often require prompts from human operators, but finding ways to effectively combine human and AI expertise is difficult. For instance, earlier research indicates that decision-support systems integrating AI with human judgment often perform worse than those that rely on humans or AI alone (Vaccaro, Almaatouq, and Malone 2024). These challenges raise concerns about the ability of AI systems to provide accurate assistance in every circumstance and—perhaps more important—workers’ capacity to distinguish cases where AI suggestions are effective from those where they are not.

**中文译文**  
尽管具有潜力，生成式人工智能工具在现实应用中仍面临重大挑战。从技术层面看，ChatGPT等流行的大语言模型工具已被发现会以不可预测的方式生成虚假或误导性信息，这引发了有关其在重要情境下可靠性的担忧。虽然大语言模型往往在实验室中的特定任务上表现良好（OpenAI，2023；Peng等，2023b；Noy和Zhang，2023），但员工在现实情境中遇到的问题类型可能更加广泛，且更难预测。此外，生成式人工智能工具通常需要人类操作人员提供提示，而寻求有效结合人类与人工智能专业能力的方式并不容易。例如，早期研究表明，融合人工智能和人类判断的决策支持系统往往比仅依靠人类或人工智能的系统表现更差（Vaccaro、Almaatouq和Malone，2024）。这些挑战使人们担忧人工智能系统能否在所有情境下提供准确辅助，以及——也许更加重要的是——员工能否区分人工智能建议有效和无效的情形。

**English**  
Finally, the efficacy of new technologies is likely to depend on how they interact with existing workplace structures. Promising technologies may have more limited effects in practice due to the need for complementary organizational investments, skill development, or business-process redesign (Brynjolfsson, Rock, and Syverson 2021). Because generative AI technologies are only beginning to be used in the workplace, little is currently known about their effects.

**中文译文**  
最后，新技术的有效性很可能取决于其与现有工作场所结构的相互作用。由于需要互补性的组织投资、技能开发或业务流程重新设计，具有潜力的技术在实践中的影响可能更加有限（Brynjolfsson、Rock和Syverson，2021）。由于生成式人工智能技术才刚开始应用于工作场所，目前人们对其影响知之甚少。

## III. Our Setting: LLMs for Customer Support / 研究情境：用于客户支持的大语言模型

### III.A. Customer Support and Generative AI / 客户支持与生成式人工智能

**English**  
We study the impact of generative AI in the customer-service industry, an industry at the forefront of AI adoption (Chui et al. 2021). Client interactions play a crucial role in building strong customer relationships and company reputation. However, as in many occupations, customer-service workers vary widely in productivity (Berg et al. 2018; Syverson 2011).

**中文译文**  
本文研究生成式人工智能在客户服务行业的影响，该行业处于人工智能采用的前沿（Chui等，2021）。与客户的互动在建立稳固客户关系和企业声誉方面起着关键作用。然而，与许多职业一样，客服专员的生产率存在较大差异（Berg等，2018；Syverson，2011）。

**English**  
Newer workers require significant training and time to become more productive. Turnover is high: industry estimates suggest that 60% of agents in contact centers leave each year, costing firms $10,000 to $20,000 per agent in the United States (Gretz and Jacobson 2018; Buesing et al. 2020). Consequently, the average supervisor spends a large share of their time coaching new agents (Berg et al. 2018).

**中文译文**  
新员工需要接受大量培训并投入较长时间才能提高生产率。人员流动率较高：行业估计显示，联络中心每年有60%的专员离职，美国企业每流失一名专员需要承担1万至2万美元的成本（Gretz和Jacobson，2018；Buesing等，2020）。因此，主管平均需要将很大一部分时间用于指导新员工（Berg等，2018）。

**English**  
Customer service is also a setting where there is high variability in the abilities of individual agents. For example, topperforming customer-support agents are often more effective at diagnosing the underlying technical issue given a customer’s problem description. They ask more questions before offering a solution, spending more time initially to avoid wasting time later solving the wrong problem. Faced with variable productivity, high turnover, and high training costs, firms are increasingly turning to AI tools that might pick up some of these best practices of top performers (Chui et al. 2021).

**中文译文**  
客户服务也是专员个体能力差异很大的业务场景。例如，在给定客户对问题的描述时，表现最佳的客服专员往往更善于诊断潜在技术问题。他们在给出解决方案前会询问更多问题，在初期投入更多时间，以避免之后因解决错误问题而浪费时间。面对生产率差异、高离职率和高培训成本，企业日益转向可能学习到高绩效人员部分最佳实践的人工智能工具（Chui等，2021）。

**English**  
At a technical level, customer support is well suited for current generative AI tools. Customer-agent conversations can be thought of as a series of pattern-matching problems in which one is looking for a superior sequence of actions. When confronted with an issue such as “I can’t log in,” an AI/agent must identify the likely problems and their solutions (“Can you check that caps lock is not on?”). At the same time, the agent must be attuned to the customer’s emotional response, using reassuring rather than patronizing language (“That wasn’t stupid of you at all! I always forget to check that too!”). Because customer-service conversations are widely recorded and digitized, pretrained LLMs can be fine-tuned with examples of successfully and unsuccessfully resolved conversations.

**中文译文**  
从技术层面而言，客户支持非常适合当前的生成式人工智能工具。客户与专员之间的对话可以被视为一系列模式匹配问题，其目标是寻找更优的行动顺序。面对诸如“我无法登录”的问题，人工智能或专员必须识别可能的问题和相应解决方案（例如“您能检查一下大写锁定键是否未开启吗？”）。与此同时，专员必须关注客户的情绪反应，使用使人安心而非居高临下的措辞（例如“您一点也不笨！我也经常忘记检查这一点！”）。由于客服对话被广泛记录并数字化，预训练的大语言模型可以利用成功解决和未成功解决的对话示例进行微调。

### III.B. Data-Firm Background / 数据来源企业背景

**English**  
We work with a company that provides AI-based customer-service support software (hereafter, the AI firm) to study the deployment of its tool at a client firm (hereafter, the data firm). Our data firm is a Fortune 500 company that specializes in businessprocess software for small and medium-sized businesses in the United States. It uses a variety of chat-based technical support agents, directly and through third-party outsourcing firms. The majority of agents in our sample work from offices in the Philippines, with smaller groups working in the United States and other countries. Across locations, agents are engaged in a fairly uniform job: answering technical support questions from U.S.- based small business owners.

**中文译文**  
我们与一家提供基于人工智能的客服支持软件的公司（以下简称AI企业）开展合作，研究其工具在某家客户企业（以下简称数据企业）的部署情况。数据企业是一家《财富》500强公司，专门为美国中小企业提供业务流程软件。该企业通过直接雇用和第三方外包企业两种方式使用多种提供聊天式技术支持的专员。样本中的大多数专员在菲律宾的办事处工作，另有较少一部分在美国及其他国家工作。在各地，专员从事的工作相当一致：回答来自美国小企业主的技术支持问题。

**English**  
Customer chats are assigned on the basis of agent availability, with no additional prescreening. The questions are often complex and support sessions average 40 minutes, with the majority of the chat spent trying to diagnose the underlying technical problem. The agent’s job requires a combination of detailed product knowledge, problem-solving skills, and the ability to handle frustrated customers. While our data firm employed other groups of agents to provide chat-based support for different customer segments—such as self-employed people or larger businesses— there was no additional sorting for queries related to U.S.-based small businesses.

**中文译文**  
客户聊天根据专员是否有空而分配，不进行额外的预先筛选。这些问题通常较为复杂，支持会话平均持续40分钟，对话的大部分时间用于诊断潜在技术问题。专员的工作要求具备详细的产品知识、解决问题的技能，以及应对情绪沮丧的客户的能力。虽然数据企业还雇用了其他组别的专员，面向自雇人员或规模较大的企业等不同客户群体提供聊天式支持，但对于美国小企业的咨询，并没有进一步分类分配。

**English**  
Our firm measures productivity using three metrics that are standard in the customer-service industry: average handle time (AHT), the average time an agent takes to finish a chat; resolution rate (RR), the share of conversations successfully resolved; and net promoter score (NPS), based on a random post-chat survey that measures customer satisfaction by subtracting the percentage of clients who would not recommend an agent from the percentage who would. A productive agent fields customer chats quickly, while maintaining a high RR and NPS.

**中文译文**  
企业采用客服行业通用的三个指标衡量生产率：平均处理时长（AHT），即专员完成一场聊天平均所需时间；问题解决率（RR），即成功解决的对话所占比例；以及净推荐值（NPS），其基于随机开展的聊天后调查，通过愿意推荐专员的客户比例减去不愿推荐专员的客户比例衡量客户满意度。高生产率的专员能够快速处理客户聊天，同时保持较高的问题解决率和净推荐值。

**English**  
Across locations, agents are organized into teams with a manager who provides feedback and training to agents. Once a week, managers hold one-on-one feedback sessions with each agent. For example, a manager might share the solution to a new software bug, explain the implication of a tax change, or suggest how to better manage customer frustration with technical issues. Agents work individually, and the quality of their output does not directly affect others.

**中文译文**  
在各个地点，专员均按照团队组织，由经理向其提供反馈和培训。经理每周与每名专员开展一对一反馈会谈。例如，经理可能分享新的软件缺陷的解决方案，解释税收政策变化的影响，或建议如何更好地安抚因技术问题而感到沮丧的客户。专员独立工作，其产出质量不会直接影响其他员工。

**English**  
Agents employed by the data firm are generally paid a baseline hourly wage and receive bonuses for hitting specific performance targets, such as for chats per hour or RR. Although we lack data on individual pay, the managers we interviewed estimated that performance bonuses accounted for 20% to 40% of a typical agent’s total take-home pay.

**中文译文**  
数据企业雇用的专员通常获得基本小时工资，并因达到特定绩效目标（例如每小时聊天数或问题解决率）而获得奖金。虽然我们没有个人薪酬数据，但受访经理估计，绩效奖金占典型专员实际到手总收入的20%至40%。

### III.C. AI System Design / 人工智能系统设计

**English**  
The AI system we study is designed to identify conversational patterns that predict efficient call resolution. The system builds on GPT-3 and is fine-tuned on a large data set of customer-agent conversations labeled with various outcomes, such as call resolution success and handling time. Our AI firm also up-weights the value of training chats if the chat was conducted by a top performer when training the AI. Many aspects of successful agent behavior are difficult to quantify, including when to ask clarifying questions, being attentive to customer concerns, deescalating tense situations, adapting communication styles, and explaining complex topics in simple terms. Explicitly training the AI model on text from top performers helps the AI system to pick up on these subtleties in behavior and tone. The AI firm further trains its model using a process similar in spirit to Ouyang et al. (2022) to prioritize agent responses that express empathy, provide appropriate technical documentation, and limit unprofessional language. This additional training mitigates the potential for inappropriate responses while helping the LLM to distinguish successful behaviors of the top performers, including those they tacitly apply.

**中文译文**  
本文研究的人工智能系统旨在识别能够预测高效解决客户咨询的对话模式。该系统以GPT-3为基础，并在一个大型客户—专员对话数据集上进行微调，数据集带有多种结果标签，例如是否成功解决咨询以及处理时长。在训练人工智能时，如果聊天是由高绩效员工进行的，AI企业还会提高这类训练聊天的权重。专员成功行为的许多方面难以量化，包括何时提出澄清问题、关注客户关切、缓解紧张情境、调整沟通方式，以及以简单语言解释复杂话题。明确使用高绩效员工的文本训练人工智能模型，有助于系统捕捉行为和语气中的这些细微差别。AI企业还利用在基本思想上类似Ouyang等（2022）的过程进一步训练模型，优先选择表达同理心、提供适当技术文档并限制不专业措辞的专员回复。这种额外训练降低了产生不适当回复的可能性，同时帮助大语言模型识别高绩效员工的成功行为，包括他们以隐性方式采用的行为。

**English**  
Once deployed, the AI system generates two main types of output: (i) real-time suggestions for how agents should respond to customers and (ii) links to the data firm’s internal documentation for relevant technical issues. Online Appendix Figure A.I illustrates an example of AI assistance. In the chat window (Panel A), Alex, the customer, describes his problem to the agent. Here, the AI assistant generates two suggested responses (Panel B). The tool has learned that phrases like “I can definitely assist you with this!” and “Happy to help you get this fixed asap” are associated with positive outcomes. Panel C shows a technical recommendation from the AI system: a link to the data firm’s internal technical documentation.

**中文译文**  
部署之后，该人工智能系统主要产生两类输出：（i）关于专员应如何回复客户的实时建议；（ii）指向数据企业内部相关技术问题文档的链接。在线附录图A.I展示了一个人工智能辅助的示例。在聊天窗口（A面板）中，客户Alex向专员描述其问题。人工智能助手随后生成两条建议回复（B面板）。该工具已学习到“我绝对可以帮您解决这个问题！”以及“很乐意尽快帮您解决问题”等表达与良好结果相关。C面板显示了人工智能系统提供的技术建议：一个指向数据企业内部技术文档的链接。

**English**  
Importantly, the AI system we study is designed to augment (rather than replace) human agents. The output is shown only to the agent, who has full discretion over which, if any, AI suggestions to accept. Giving the agent final authority reduces the likelihood that customers receive off-topic or incorrect responses. The system does not provide suggestions when it has insufficient training data for a topic, leaving agents to respond on their own.

**中文译文**  
重要的是，本文研究的人工智能系统旨在增强而非替代人类专员。输出仅向专员显示，由专员完全自主决定是否接受任何人工智能建议。赋予专员最终决定权能够降低客户收到离题或错误回复的可能性。当系统缺乏某个主题的充分训练数据时，它不会提供建议，而是由专员自行回复。

## IV. Deployment, Data, and Empirical Strategy / 部署、数据与实证策略

### IV.A. AI Rollout / 人工智能推广部署

**English**  
AI assistance was introduced after a randomized control trial (RCT) involving a small number of agents. Online Appendix Figure A.II illustrates the timing of the rollout, which primarily took place during fall 2020 and winter 2021. Implementation varied among sites because of limited training resources and the firm’s overall budget for AI assistance.

**中文译文**  
在对少量专员开展随机对照试验（RCT）后，企业引入人工智能辅助。在线附录图A.II展示了推广部署的时间安排，主要发生在2020年秋季和2021年冬季。由于培训资源有限，且企业用于人工智能辅助的总体预算受到限制，各地点的实施情况有所差异。

**English**  
Agents gained access to the AI tool after completing a threehour online session conducted by the AI firm. To maintain quality and consistency, training sessions were kept small and exclusively led by one of two employees from the AI firm, both of whom had prior contact-center experience and deep knowledge of the AI system. Since they had other full-time responsibilities, the trainers had to limit the number of sessions they could conduct each week. The timing of sessions was adjusted to accommodate the time zones of the data firm’s global workforce.

**中文译文**  
专员在完成AI企业组织的三小时在线培训后获得人工智能工具的使用权限。为保持质量和一致性，培训班规模较小，并且始终由AI企业两名员工中的一名负责，两人均具有联络中心工作经验及对人工智能系统的深入了解。由于他们还承担其他全职工作职责，培训人员必须限制每周能够开展的培训次数。培训时间经过调整，以适应数据企业全球员工所在的时区。

**English**  
In addition, because generative AI was costly and relatively untested at that time, the data firm allocated a limited budget for AI deployment. Once the total number of on-boarded agents reached the predefined contractual limit, on-boarding ceased. However, when AI-enabled agents left, their slots were filled by new agents. The capacity and training session scheduling constraints created the variation in AI adoption that we analyze.

**中文译文**  
此外，由于当时生成式人工智能成本较高且尚未得到充分检验，数据企业为人工智能部署分配的预算有限。当完成培训并获得访问权限的专员总数达到合同预先规定的上限时，新的人员接入便停止。然而，如果已获得人工智能权限的专员离职，其名额将由新专员补充。容量约束和培训时间安排约束产生了本文所分析的人工智能采用差异。

**English**  
Managers at each office oversaw the selection and allocation of agents to training sessions. In interviews, employees of our AI firm reported that managers sought to minimize customer-service disruptions by assigning workers on the same team to different training sessions. After their initial onboarding session, workers received no additional training on using the AI software. At this time, the AI firm’s small product management team did not have the capacity to provide ongoing support to the thousands of agents using the tool.

**中文译文**  
每个办事处的经理负责监督专员的选择及分配至培训班的过程。在访谈中，AI企业员工报告称，经理们希望通过将同一团队中的员工分配到不同培训班，尽量减少对客户服务的干扰。首次接入培训结束后，员工未再接受如何使用人工智能软件的额外培训。当时，AI企业规模较小的产品管理团队无力为使用该工具的数千名专员提供持续支持。

**English**  
As a result of these considerations, our AI rollout effectively occurred at the individual level. In the same team and same office, individuals would be on-boarded to AI assistance at different times. In October 2020, in a team, the average share of active workers with access to AI assistance was only 5%, growing to 70% in January 2021. While our analysis primarily focuses on the individual adoption dates, we also provide results in Online Appendix Table A.II that instrument individual adoption dates with team-level adoption patterns.

**中文译文**  
由于上述考虑，人工智能推广实际上是在个体层面开展的。同一团队和同一办事处内的员工会在不同时间获得人工智能辅助权限。2020年10月，团队中活跃员工获得人工智能辅助权限的平均比例仅为5%，至2021年1月升至70%。虽然本文的分析主要关注个人采用日期，但在线附录表A.II还提供了利用团队层面的采用模式作为个人采用日期工具变量的估计结果。

### IV.B. Summary Statistics / 描述性统计

**English**  
Table I provides details on the sample characteristics, divided into four groups: all agents (All); agents who never have access to the AI tool during our sample period (Never treated); pre-AI observations for those who eventually get access (Treated, pre); and post-AI observations (Treated, post). In total, we observe the conversation text and outcomes associated with 3 million chats by 5,172 agents. Within this, we observe 1.2 million chats by 1,636 agents in the post-AI period. Most of the agents in our sample (89%) are located outside the United States, mainly in the Philippines. For each agent, we observe their assigned manager, tenure, geographic location, and employer (the data firm or a subcontractor).

**中文译文**  
表I详细列示了样本特征，并分为四组：所有专员（All）；样本期间始终未获得人工智能工具使用权限的专员（Never treated）；最终获得使用权限的专员在采用前的观测值（Treated, pre）；以及采用人工智能后的观测值（Treated, post）。总体而言，我们观察到5,172名专员的300万次聊天的对话文本及相关结果。其中，人工智能采用后的样本包括1,636名专员的120万次聊天。样本中的大多数专员（89%）位于美国境外，主要在菲律宾。对于每位专员，我们可以观察到其所属经理、任职时间、地理位置和雇主（数据企业或分包商）。

**English**  
We rely on several key performance indicators, or outcome variables, all aggregated at the agent-month level, the most granular level with complete data. Our primary productivity measure is resolutions per hour (RPH), which reflects the number of chats a worker successfully handles per hour. RPH is influenced by several factors, which we also measure individually: AHT for an individual chat; the number of chats an agent handles per hour, which accounts for multitasking (CPH); and RR, the share of chats that are successfully resolved. We measure customer satisfaction using the NPS from post-call surveys. While our main outcome measures are at the agent-month level, some data, like chat duration, are available at a more granular chat level. We construct additional measures of sentiment, topics, and language fluency from chat text.

**中文译文**  
我们使用若干关键绩效指标作为结果变量，所有指标均汇总至专员—月份层面，这是具有完整数据的最细粒度层级。主要生产率衡量指标为每小时解决问题数量（RPH），反映员工每小时成功处理的聊天数量。RPH受到多个因素影响，我们也分别衡量这些因素：单场聊天的平均处理时长（AHT）；专员每小时处理的聊天数量（CPH），其中考虑多任务并行处理；以及问题解决率（RR），即成功解决的聊天占比。我们利用聊天后调查中的净推荐值（NPS）衡量客户满意度。虽然主要结果指标位于专员—月份层面，但聊天持续时间等部分数据可以细化至单次聊天层面。我们还利用聊天文本构建情绪、主题和语言流利程度等指标。

**English**  
Our data set includes average handle time and CPH for all agents in our sample. However, subcontractors fail to consistently collect call-quality metrics for all agents. As a result, we only observe our omnibus productivity measure—resolutions per hour— for this smaller subset of agents with call-quality outcomes. Workers may work only for a portion of the year or part-time, so we calculate year-month observations based solely on the periods that an agent is assigned to chats. Online Appendix J.B includes a more extensive discussion of our sample construction and key variables.

**中文译文**  
数据集包含样本中所有专员的平均处理时长和每小时聊天数量。然而，分包商并未持续收集所有专员的咨询质量指标。因此，我们仅能在具有咨询质量结果的较小专员子样本中观察综合生产率指标，即每小时解决问题数量。员工可能仅在一年中的某些时段工作，或从事兼职工作，因此我们仅依据专员被分配聊天任务的时期计算年月观测值。在线附录J.B对样本构建和关键变量进行了更详细的讨论。

**English**  
Figure I plots the raw distributions of our outcomes for each of the never-, pre-, and posttreatment subgroups. Several of our main results are readily visible in these raw data. In Panels A–D, we see that posttreatment agents do better along a range of outcomes, relative to both never-treated agents and pretreatment agents. In Panel E, we see no significant differences in surveyed customer satisfaction among treated and non-treated groups.

**中文译文**  
图I绘制了始终未接受处理、接受处理前和接受处理后三个子组中各结果变量的原始分布。原始数据已经直观显示出本文的若干主要结果。在A至D面板中，我们发现，接受处理后的专员相对于从未接受处理的专员以及接受处理前的专员，在一系列结果指标上表现更佳。E面板中，处理组与非处理组的调查客户满意度不存在显著差异。

**English**  
Focusing on our main productivity measure, Figure I, Panel A and Table I show never-treated agents resolve an average of 1.7 CPH, whereas posttreatment agents resolve 2.5 CPH. Some of this difference may be due to initial selection: treated agents already had higher resolutions per hour prior to AI model deployment (2.0 chats) relative to never-treated agents (1.7). This same pattern appears for CPH (Panel C) and RRs (Panel D): while ever-treated agents appear to be stronger performers at the outset than agents who are never treated, posttreatment agents perform substantially better. Looking instead at AHTs (Panel B), we see a starker pattern: pretreatment and never-treated agents have similar distributions of AHTs, centered at 40 minutes, but posttreatment agents have a lower average handle time of 35 minutes.

**中文译文**  
以主要生产率衡量指标为重点，图I的A面板和表I显示，从未接受处理的专员平均每小时解决1.7次聊天，而接受处理后的专员每小时解决2.5次聊天。这种差异可能部分源于初始选择：相对于从未接受处理的专员（1.7次聊天），最终接受处理的专员在部署人工智能模型前已经拥有较高的每小时问题解决数量（2.0次聊天）。每小时聊天数（C面板）和问题解决率（D面板）也存在相同模式：尽管最终接受处理的专员起初似乎比从未接受处理的专员表现更好，但接受处理后的专员表现显著更佳。如果转而观察平均处理时长（B面板），可以发现更加鲜明的模式：接受处理前和从未接受处理的专员具有相似的平均处理时长分布，集中在40分钟附近，但接受处理后的专员平均处理时长较低，为35分钟。〔译注：英文原文此处使用CPH描述每小时解决问题数量，结合表I和上下文应对应RPH，译文按原文所述的“解决”含义处理。〕

**English**  
These figures, of course, reflect raw differences that do not account for potential confounding factors such as differences in agent experience or differences in selection into treatment. In the next section, we more precisely attribute these raw differences to the impact of AI model deployment.

**中文译文**  
当然，这些数据反映的是尚未考虑潜在混杂因素的原始差异，例如专员经验差异或被选择进入处理组的差异。在下一节，我们将更加精确地将这些原始差异归因于人工智能模型部署的影响。

#### Table I / 表 I：客服专员样本的描述性统计

**Summary Statistics for the Sample of Customer-Service Agents**

| Variable / 变量 | All / 全部 | Never treated / 从未处理 | Treated, pre / 处理前 | Treated, post / 处理后 |
|---|---:|---:|---:|---:|
| Chats / 聊天次数 | 3,006,395 | 944,848 | 881,101 | 1,180,446 |
| Agents / 专员人数 | 5,172 | 3,517 | 1,340 | 1,636 |
| Number of teams / 团队数量 | 133 | 111 | 80 | 81 |
| Share U.S. agents / 美国专员比例 | 0.11 | 0.15 | 0.081 | 0.072 |
| Distinct locations / 不同地点数量 | 25 | 25 | 18 | 17 |
| Average chats per month / 月均聊天次数 | 128 | 83 | 147 | 188 |
| Average handle time (min.) / 平均处理时长（分钟） | 41 | 43 | 43 | 35 |
| St. average handle time (min.) / 平均处理时长的标准差（分钟） | 23 | 24 | 24 | 22 |
| Resolution rate / 问题解决率 | 0.82 | 0.78 | 0.82 | 0.84 |
| Resolutions per hour / 每小时解决问题数 | 2.1 | 1.7 | 2 | 2.5 |
| Customer satisfaction (NPS) / 客户满意度（NPS） | 79 | 78 | 80 | 80 |

**English (Notes):** This table shows summary statistics of conversations, agent characteristics, and issue resolution rates, customer satisfaction and average call duration. The first column consists of all agents in our sample, the second column includes control agents who never receive AI access. The third column presents statistics for treated agents before they receive AI access, and the fourth column includes treated agents after AI model deployment.

**中文（表注）：** 本表展示对话、专员特征、问题解决率、客户满意度及平均咨询时长的描述性统计。第一列包含样本中的所有专员；第二列包含始终未获得AI权限的对照组专员；第三列展示处理组专员在获得AI权限之前的统计结果；第四列包含部署AI模型之后的处理组专员。

#### Figure I / 图 I：按人工智能处理状态划分的原始生产率分布

**English (Caption):** Raw Productivity Distributions, by AI Treatment. This figure shows the distribution of various outcome measures. We split this sample into agent-month observations for agents who eventually receive access to the AI system before deployment (Pre AI, short dashed line), after deployment (Post AI, long dashed line), and for agent-months associated with agents who never receive access (Never AI, solid line). Our primary productivity measure is resolutions per hour, the number of customer issues the agent is able to successfully resolve per hour. We also provide descriptives for average handle time, the average length of time an agent takes to finish a chat; chats per hour, the number of chats completed per hour incorporating multitasking; resolution rate, the share of conversations that the agent is able to resolve successfully; and net promoter score (NPS), which is calculated by randomly surveying customers after a chat and calculating the percentage of customers who would recommend an agent minus the percentage who would not. All data come from the firm’s software systems.

**中文（图注）：** 本图展示各项结果指标的分布。样本分为最终获得AI系统使用权限的专员在部署前（Pre AI，短虚线）、部署后（Post AI，长虚线）的专员—月份观测值，以及从未获得权限的专员—月份观测值（Never AI，实线）。主要生产率指标是每小时解决问题数量，即专员每小时成功解决的客户问题数量。此外，还列示平均处理时长（专员完成一次聊天平均所需的时间）、每小时聊天数（考虑多任务处理后每小时完成的聊天数量）、问题解决率（专员能够成功解决的对话比例）和净推荐值（NPS，通过聊天结束后的随机客户调查，将愿意推荐专员的客户比例减去不愿推荐的客户比例计算得出）的描述性结果。所有数据均来自企业的软件系统。

原图见[论文正式版本](https://doi.org/10.1093/qje/qjae044) p. 905；本阶段保留图注译文，暂未复制图像。


### IV.C. Empirical Strategy / 实证策略

**English**  
We isolate the causal impact of access to AI recommendations using a standard difference-in-differences regression: yit = δt + αi + βAIit + γ Xit + εit. (1)

**中文译文**  
我们利用标准双重差分回归识别获得人工智能建议的因果影响：

$$y_{it}=\delta_t+\alpha_i+\beta AI_{it}+\gamma X_{it}+\varepsilon_{it}.\tag{1}$$

**English**  
Our outcome variables, yit, are performance measures for agent i in year-month t, with RPH as our main measure of productivity. We measure these outcomes in levels, and report percentage changes off the baseline pretreatment means. Our main variable of interest is AIit, an indicator that equals one if AI assistance is activated for agent i at time t. All regressions include year-month fixed effects, δt, to control for common, time-varying factors such as tax season or the end of the business quarter. In our preferred specifications, we include agent fixed effects, αi, to control for time-invariant differences in productivity across agents and time-varying tenure controls Xit (specifically, fixed effects for agent tenure in months). In our main specifications, we weight each agent-month equally and cluster standard errors at the agent level to reflect that AI access is rolled out individually, but Online Appendix Tables A.III and A.IV show that our results are robust to alternative weightings and clustering.

**中文译文**  
结果变量 $y_{it}$ 是专员 $i$ 在年月 $t$ 的绩效指标，其中每小时解决问题数量（RPH）是主要生产率衡量指标。我们以水平值衡量这些结果，并依据接受处理前的基准均值报告百分比变化。主要关注变量为 $AI_{it}$，这是一个指示变量：如果专员 $i$ 在时间 $t$ 的人工智能辅助已经启用，则取值为1。所有回归均包含年月固定效应 $\delta_t$，以控制报税季或商业季度末等共同的时变因素。在优先采用的模型设定中，我们包含专员固定效应 $\alpha_i$，以控制专员之间不随时间变化的生产率差异，以及随时间变化的任职时间控制变量 $X_{it}$（具体而言，按任职月数设置固定效应）。主要模型设定对每个专员—月份赋予相同权重，并将标准误聚类于专员层面，以反映人工智能权限按个体推广的事实；但在线附录表A.III和A.IV表明，采用其他权重及聚类方式时，结果依然稳健。

**English**  
A rapidly growing literature has shown that two-way fixed effects regressions deliver consistent estimates only with strong assumptions about the homogeneity of treatment effects and may be biased when treatment effects vary over time or by adoption cohort (Cengiz et al. 2019; de Chaisemartin and D’Haultfœuille 2020; Sun and Abraham 2021; Goodman-Bacon 2021; Callaway and Sant’Anna 2021; Borusyak, Jaravel, and Spiess 2024). For example, workers may take time to adjust to using the AI system, in which case its effect in the first month may be smaller. Alternatively, the on-boarding of later cohorts of agents may be smoother, so that their treatment effects may be larger.

**中文译文**  
迅速增长的一系列文献表明，双向固定效应回归只有在关于处理效应同质性的较强假设下才能得到一致估计；当处理效应随时间或采用批次变化时，估计可能存在偏误（Cengiz等，2019；de Chaisemartin和D’Haultfœuille，2020；Sun和Abraham，2021；Goodman-Bacon，2021；Callaway和Sant’Anna，2021；Borusyak、Jaravel和Spiess，2024）。例如，员工可能需要一段时间适应人工智能系统，因此第一个月的影响可能较小。又或者，较晚批次专员的接入过程可能更顺利，因此其处理效应可能较大。

**English**  
We study the dynamics of treatment effects using the interaction-weighted (IW) estimator proposed in Sun and Abraham (2021). Sun and Abraham (2021) show that this estimator is consistent assuming parallel trends, no anticipatory behavior, and cohort-specific treatment effects that follow the same dynamic profile. Our main difference-in-differences and eventstudy estimates are similar using robust estimators introduced in de Chaisemartin and D’Haultfœuille (2020), Sun and Abraham (2021), Callaway and Sant’Anna (2021), and Borusyak, Jaravel, and Spiess (2024), as well as using traditional two-way fixed effects OLS. In fact, Online Appendix Figure A.VIII shows similar treatment effects across adoption cohorts (e.g., those that received AI access earlier or later, and were thus subject to potentially different versions of the model). We also show that our results are similar when clustering at different levels of granularity (Online Appendix Table A.III) and instrumenting agent adoption with the date on which the first worker in the agent’s team received AI access (Online Appendix Table A.II).

**中文译文**  
我们使用Sun和Abraham（2021）提出的交互加权（IW）估计量研究处理效应的动态变化。Sun和Abraham（2021）指出，在平行趋势、无预期行为，以及不同批次的处理效应遵循相同动态模式的假设下，该估计量是一致的。无论采用de Chaisemartin和D’Haultfœuille（2020）、Sun和Abraham（2021）、Callaway和Sant’Anna（2021）以及Borusyak、Jaravel和Spiess（2024）提出的稳健估计量，还是采用传统的双向固定效应普通最小二乘法（OLS），本文主要的双重差分和事件研究估计结果均较为相似。事实上，在线附录图A.VIII显示，不同采用批次之间的处理效应也相近（例如较早或较晚获得人工智能权限、因而可能使用不同模型版本的专员）。我们还表明，在不同粒度层面聚类标准误（在线附录表A.III），以及以专员所属团队中第一名员工获得人工智能权限的日期作为专员个人采用时间的工具变量（在线附录表A.II）时，所得结果相近。

## V. Main Results / 主要实证结果

### V.A. Overall Impacts / 总体影响

**English**  
Table II examines the impact of the deployment of the AI model on our primary measure of productivity, RPH, using a standard two-way fixed effects model. In column (1), we show that, controlling for time and location fixed effects, access to AI recommendations increases RPH by 0.47 chats, up 23.9% from their pretreatment mean of 1.97. In column (2), we include fixed effects for individual agents to account for potential differences between treated and untreated agents. In column (3), we include additional fixed effects for agent tenure in months to account for time-varying experience levels. As we add controls, our effects fall slightly, so that with agent and tenure fixed effects, we find that the AI deployment increases RPH by 0.30 chats or 15.2%.

**中文译文**  
表II使用标准的双向固定效应模型，考察部署人工智能模型对主要生产率指标RPH的影响。第（1）列显示，在控制时间及地点固定效应后，获得人工智能建议使每小时解决问题的数量增加0.47次聊天，较接受处理前均值1.97次提高23.9%。在第（2）列中，我们引入个体专员固定效应，以考虑处理组和非处理组专员之间的潜在差异。在第（3）列中，我们进一步引入专员任职月数固定效应，以控制随时间变化的经验水平。随着控制变量的增加，估计效应略有下降；在同时控制专员固定效应和任职时间固定效应的情况下，我们发现部署人工智能使每小时解决问题数量增加0.30次聊天，即提高15.2%。

**English**  
Figure II shows the accompanying interactive-weighted event-study estimates of Sun and Abraham (2021) for the impact of AI assistance on RPH. We find a substantial and immediate increase in productivity in the first month of deployment. This effect grows slightly in the second month and remains stable and persistent up to the end of our sample.

**中文译文**  
图II展示了使用Sun和Abraham（2021）的交互加权事件研究法估计人工智能辅助对每小时解决问题数量影响的相应结果。我们发现，在部署的第一个月，生产率就立即显著提高。这一效应在第二个月略有增强，并一直保持稳定、持续至样本期末。

**English**  
In Table III, we report additional results using our preferred specification with fixed effects for year-month, agent, location, and agent tenure. Column (1) documents a 3.7-minute decrease in the average duration of customer chats, an 8.5% decline from the baseline mean of 43 minutes (shorter handle times are considered better). Column (2) indicates a 0.37 unit increase in the number of chats that an agent can handle per hour. Relative to a baseline mean of 2.4, this represents an increase of roughly 15%. Unlike AHT, CPH accounts for the possibility that agents may handle multiple chats simultaneously. The fact that we find a stronger effect on this outcome suggests that AI enables agents to both speed up chats and multitask more effectively.

**中文译文**  
表III利用我们优先采用的包含年月、专员、地点以及专员任职时间固定效应的模型设定，报告额外的结果。第（1）列显示客户聊天的平均持续时间减少3.7分钟，较43分钟的基准均值下降8.5%（较短的处理时长被认为更好）。第（2）列表明专员每小时能够处理的聊天数量增加0.37次。相对于2.4次的基准均值，这意味着约15%的增长。不同于平均处理时长（AHT），每小时聊天数（CPH）考虑了专员可能同时处理多场聊天的情况。我们在该结果变量上发现更强的效应，这表明人工智能既使专员处理聊天的速度更快，也帮助其更有效地并行处理多项任务。

**English**  
Table III, column (3) indicates a small, 1.3 percentage point increase in chat RRs. This effect is economically modest and insignificant given a high baseline RR of 82%. We interpret this as evidence that improvements in chat handling do not come at the expense of problem solving on average. Finally, column (4) finds no economically significant change in customer satisfaction, as measured by net promoter scores: the coefficient is −0.12 percentage points and the mean is 80%.

**中文译文**  
表III第（3）列显示，聊天问题解决率小幅提高1.3个百分点。鉴于基准问题解决率已达到82%，这一效应在经济意义上较小，且在统计上不显著。我们将其解释为证据，表明平均而言，聊天处理效率的提升并未以牺牲解决问题的能力为代价。最后，第（4）列发现，以净推荐值衡量的客户满意度没有发生具有经济意义的变化：估计系数为−0.12个百分点，均值为80%。

**English**  
Online Appendix Figure A.III presents the accompanying event studies for additional outcomes. We see immediate effects on AHT (Panel A) and CPH (Panel B), and relatively flat patterns for RR (Panel C) and customer satisfaction (Panel D). We interpret these findings as saying that on average, AI assistance increases productivity without negatively affecting resolution rates and surveyed customer satisfaction.

**中文译文**  
在线附录图A.III展示了其他结果变量的相应事件研究结果。我们观察到平均处理时长（A面板）和每小时聊天数（B面板）的即时效应，而问题解决率（C面板）和客户满意度（D面板）的变化模式则相对平坦。我们将这些发现解释为：平均而言，人工智能辅助提高了生产率，同时并未对问题解决率及调查所得客户满意度产生负面影响。

#### 1. RCT Analysis / 随机对照试验分析

**English**  
In August 2020, our data firm conducted a pilot analysis involving approximately 50 workers, with about half randomized into treatment. Unfortunately, we do not have information on the control-group workers that were part of the experiment, so we compare our treated group to all remaining untreated agents. Analysis of the randomized control trial, in Online Appendix Table A.I, shows similar effects on productivity as in our main sample. Online Appendix Figure A.V reports the accompanying event studies for our various outcomes, which are also similar to our main results.

**中文译文**  
2020年8月，数据企业进行了约50名员工参与的试点分析，其中约一半被随机分配至处理组。遗憾的是，我们没有参与该试验的对照组员工的信息，因此将处理组与所有其余未接受处理的专员进行比较。在线附录表A.I所示的随机对照试验分析表明，其对生产率的影响与主样本类似。在线附录图A.V报告了各结果变量的相应事件研究结果，这些结果也与本文主要结果相似。

#### 2. Robustness / 稳健性分析

**English**  
During the rollout process, managers decided which agents to on-board onto the AI system and scheduled when their training would occur. If managers allocated AI access to stronger workers first, our OLS results could overstate the effects of AI. To address this, in Online Appendix Table A.II, we instrument an individual agent’s AI adoption date with the first adoption date of the worker’s company, office location, and team. The effects on AHT and CPH are essentially identical to those under our main specification. However, resolutions increase by 0.55 CPH, compared with 0.30 in our main finding. We attribute the larger effect on RPH to the fact that this IV approach estimates a significant and larger impact on RRs.

**中文译文**  
在推广过程中，经理决定哪些专员接入人工智能系统，并安排其培训时间。如果经理首先向表现较强的员工分配人工智能权限，那么普通最小二乘法的估计结果可能高估人工智能的效应。为解决这一问题，我们在在线附录表A.II中利用员工所属公司、办公地点及团队首次采用人工智能的日期，作为个体专员采用人工智能日期的工具变量。对平均处理时长和每小时聊天数的估计效应与主要模型设定下的结果基本一致。然而，每小时解决问题数量增加0.55次聊天，而本文主要结果为0.30次。我们将RPH更大的影响归因于该工具变量方法估计出了显著且更大的问题解决率效应。

**English**  
We show similar results using alternative estimators and at different levels of clustering and weighting. Online Appendix Table A.V finds similar results using alternative differencein-difference estimators introduced in de Chaisemartin and D’Haultfœuille (2020), Sun and Abraham (2021), Callaway and Sant’Anna (2021), and Borusyak, Jaravel, and Spiess (2024). Similarly, Online Appendix Figure A.IV reports that our results are similar under alternative event-study estimators: de Chaisemartin and D’Haultfœuille (2020), Callaway and Sant’Anna (2021), Borusyak, Jaravel, and Spiess (2024), and traditional two-way fixed effects. In Online Appendix Table A.III, we show that our standard errors are similar whether clustering at the individual level, team level, or geographic location level. Finally, we explore robustness to alternative weighting. In Online Appendix Table A.IV, we weight agent-month observations by the number of customer chats that a worker conducts. Reweighting generates similar results to our main, equally weighted specifications.

**中文译文**  
采用其他估计量及不同聚类层级、权重方式时，我们仍得到相近结果。在线附录表A.V使用de Chaisemartin和D’Haultfœuille（2020）、Sun和Abraham（2021）、Callaway和Sant’Anna（2021）以及Borusyak、Jaravel和Spiess（2024）提出的其他双重差分估计量，得到相近结果。同样，在线附录图A.IV表明，采用其他事件研究估计量时，本文结果亦相近，包括de Chaisemartin和D’Haultfœuille（2020）、Callaway和Sant’Anna（2021）、Borusyak、Jaravel和Spiess（2024）的方法，以及传统双向固定效应。在在线附录表A.III中，我们表明无论是在个体层面、团队层面还是地理地点层面进行聚类，标准误均相近。最后，我们考察对其他权重方式的稳健性。在在线附录表A.IV中，我们按照员工处理的客户聊天数量为专员—月份观测值赋予权重。重新加权所产生的结果与主要模型中等权重设定的结果相近。

#### Table II / 表 II：主要效应——生产率（每小时解决问题数量）

| Variables / 变量 | (1) RPH | (2) RPH | (3) RPH |
|---|---:|---:|---:|
| Post AI × Ever treated / AI采用后 × 曾接受处理 | 0.469*** | 0.371*** | 0.301*** |
| (SE / 标准误) | (0.0325) | (0.0318) | (0.0329) |
| Ever treated / 曾接受处理 | 0.110** | — | — |
| (SE / 标准误) | (0.0440) | — | — |
| Observations / 观测值 | 13,192 | 12,295 | 12,295 |
| R-squared / R² | 0.249 | 0.562 | 0.575 |
| Year month FE / 年月固定效应 | Yes | Yes | Yes |
| Location FE / 地点固定效应 | Yes | Yes | Yes |
| Agent FE / 专员固定效应 | — | Yes | Yes |
| Agent tenure FE / 任职时间固定效应 | — | — | Yes |
| DV mean / 因变量均值 | 2.123 | 2.176 | 2.176 |

**English (Notes):** This table presents the results of difference-in-difference regressions estimating the effect of AI model deployment on our main measure of productivity, resolutions per hour, the number of technical support problems resolved by an agent per hour (resolutions/hour). Post AI × Ever treated captures the impact of AI model deployment on resolutions per hour. Column (1) includes agent geographic location and year-by-month fixed effects. Columns (2) and (3) include agent-level fixed effects, and column (3), our preferred specification described by equation (1), also includes fixed effects that control for months of agent tenure. Observations for this regression are at the agent-month level and all standard errors are clustered at the agent level. Section IV.A describes the AI rollout procedure. Robust standard errors are in parentheses. * p < .10, ** p < .05, *** p < .01.

**中文（表注）：** 本表列示双重差分回归结果，估计人工智能模型部署对主要生产率指标——每小时解决问题数量，即专员每小时解决的技术支持问题数量——的影响。Post AI × Ever treated 捕捉人工智能模型部署对每小时解决问题数量的影响。第（1）列包含专员地理位置及年月固定效应。第（2）和（3）列包含专员层面固定效应，第（3）列为方程（1）描述的优先模型设定，还包括控制专员任职月数的固定效应。该回归的观测值位于专员—月份层面，标准误在专员层面聚类。第IV.A节描述人工智能推广程序。括号内为稳健标准误。*、**、***分别表示在10%、5%和1%水平上显著。

#### Figure II / 图 II：事件研究——生产率

**English (Caption):** Event Studies, Productivity. This figure plots the coefficients and 95% confidence intervals from event-study regressions of AI model deployment on our measure of productivity, resolutions per hour, using the Sun and Abraham (2021) interaction-weighted estimator. Our specification follows equation (1) and includes fixed effects for agent, chat year-month, and agent tenure in months. Observations are at the agent-month level, which is the most granular level at which resolutions per hour is available. Robust standard errors are clustered at the agent level. Section IV.A describes the rollout and Online Appendix J.C outlines the regression specification.

**中文（图注）：** 本图使用Sun和Abraham（2021）的交互加权估计量，绘制人工智能模型部署对主要生产率指标（每小时解决问题数量）的事件研究回归系数及其95%置信区间。模型遵循方程（1），包括专员、聊天年月以及专员任职月数固定效应。观测值位于专员—月份层面，该层级是能够获得每小时解决问题数量数据的最细粒度层级。稳健标准误在专员层面聚类。第IV.A节描述推广部署过程，在线附录J.C概述回归模型设定。

原图见[论文正式版本](https://doi.org/10.1093/qje/qjae044) p. 908。

#### Table III / 表 III：主要效应——其他结果变量

| Variables / 变量 | (1) AHT / 平均处理时长 | (2) CPH / 每小时聊天数 | (3) RR / 问题解决率 | (4) NPS / 净推荐值 |
|---|---:|---:|---:|---:|
| Post AI × Ever treated / AI采用后 × 曾接受处理 | −3.746*** | 0.365*** | 0.0132 | −0.119 |
| (SE / 标准误) | (0.369) | (0.0345) | (0.00882) | (0.524) |
| Observations / 观测值 | 21,839 | 21,839 | 12,295 | 12,541 |
| R-squared / R² | 0.591 | 0.563 | 0.371 | 0.526 |
| Year month FE / 年月固定效应 | Yes | Yes | Yes | Yes |
| Agent FE / 专员固定效应 | Yes | Yes | Yes | Yes |
| Agent tenure FE / 任职时间固定效应 | Yes | Yes | Yes | Yes |
| DV mean / 因变量均值 | 40.64 | 2.559 | 0.822 | 79.59 |

**English (Notes):** This table presents the results of difference-in-difference regressions estimating the effect of AI model deployment on additional measures of productivity and agent performance. Post AI × Ever treated measures the impact of AI model deployment after deployment on treated agents for average handle time (AHT) in column (1); chats per hour, the number of chats an agent handles per hour in column (2); resolution rate, the share of technical support problems they can resolve in column (3); and net promoter score (NPS), an estimate of customer satisfaction in column (4). Our regression specification, equation (1), includes fixed effects for each agent, chat year-month, and agent months of tenure. Observations for this regression are at the agent-month level and all standard errors are clustered at the agent level. Section IV.A describes the AI rollout procedure. Robust standard errors are in parentheses. * p < .10, ** p < .05, *** p < .01.

**中文（表注）：** 本表报告双重差分回归结果，估计部署人工智能模型对其他生产率及专员绩效指标的影响。Post AI × Ever treated 衡量部署后人工智能模型对处理组专员的影响，分别对应第（1）列平均处理时长（AHT）、第（2）列每小时聊天数量（即专员每小时处理的聊天数量）、第（3）列问题解决率（即能够解决的技术支持问题所占比例）以及第（4）列净推荐值（NPS，估计客户满意度）。方程（1）的回归设定包含各专员、聊天年月及专员任职月数的固定效应。回归观测值位于专员—月份层面，标准误在专员层面聚类。第IV.A节介绍人工智能推广程序。括号内为稳健标准误。*、**、***分别表示在10%、5%和1%水平上显著。


### V.B. Heterogeneity by Agent Skill and Tenure / 按员工技能和任职时间划分的异质性

**English**  
There is substantial interest in the distributional consequences of AI-based technologies. An extensive literature suggests that earlier waves of information technology complemented high-skill workers, with effects on productivity, labor demand, and wage differentials. Together with important changes in relative supply and demand for skilled labor, these changes shaped patterns of wage inequality in the labor market (Goldin and Katz 1998, 2008). Unlike earlier waves of IT, generative AI does not simply execute routine tasks. Instead, as outlined in Section II.B, AI models identify patterns in data that replicate the behaviors of many types of workers, including those engaged in nonroutine, creative, or knowledge-based tasks. These fundamental technical differences suggest that generative AI may impact different workers in different ways.

**中文译文**  
人们十分关注基于人工智能的技术所产生的分配效应。大量文献表明，早期信息技术浪潮与高技能劳动者形成互补关系，并对生产率、劳动力需求和工资差距产生影响。这些变化与技能劳动的相对供需发生的重要变化相结合，塑造了劳动力市场中的工资不平等格局（Goldin and Katz 1998, 2008）。不同于以往的信息技术浪潮，生成式人工智能不只是执行常规任务。相反，正如第二节B部分所述，人工智能模型从数据中识别模式，模拟多种劳动者的行为，其中包括从事非常规、创造性或知识型任务的劳动者。这些根本性的技术差异表明，生成式人工智能可能对不同劳动者产生不同的影响。

**English**  
1. Pretreatment Worker Skill. We explore two components that are important for understanding the distributional consequences of AI adoption: its impacts by agent productivity and tenure. We measure an agent’s “skill” using an index incorporating three key performance indicators: call-handling speed, issue RRs, and customer satisfaction. To construct this index, we compute an agent’s ranking within its employer company-month for each component productivity measure and then average these rankings into a single index. Then we calculate the average index value over the three months for each agent, to smooth out month-to-month shocks in agent performance. An agent in the top quintile of this productivity index demonstrates excellence across all three metrics: efficient call handling, high issue RRs, and superior customer-satisfaction scores.

**中文译文**  
**1. 处理前员工技能。** 为理解人工智能采用的分配效应，我们考察两个重要方面：按客服专员生产率及任职时间划分的影响。我们构建包含三个关键绩效指标的指数来衡量员工的“技能”：对话处理速度、问题解决率（RR）与客户满意度。具体而言，我们计算每位客服专员在所属雇主公司—月份内各项生产率指标的排名，再将这些排名平均得到单一指数。随后，对每名员工计算该指数在三个月内的平均值，以平滑员工绩效的月度冲击。处于该生产率指数最高五分位组的员工在三个维度均表现优异：高效处理对话、较高的问题解决率和较高的客户满意度得分。

**English**  
Figure III, Panel A shows how our productivity effects vary across workers in each quintile of our skill index, measured in the month before AI access. To isolate the effect of worker skill, our regression specification, available in Online Appendix J.C, includes a set of fixed effects for months of worker tenure. We find that the productivity effect of AI assistance is most pronounced for workers in the lowest skill quintile (leftmost side), who see an increase of 0.5 in RPH, or 36%. In contrast, AI assistance does not lead to any significant change in productivity for the most skilled workers (rightmost side).

**中文译文**  
图III的A面板展示生产率效应在技能指数各五分位组之间的差异，技能在获得人工智能使用权限前一个月测量。为分离员工技能的影响，我们在回归设定中纳入员工任职月数固定效应，详见在线附录J.C。结果表明，人工智能辅助对技能最低五分位组（最左侧）的生产率影响最显著：每小时解决问题数量（RPH）增加0.5，即提高36%。相比之下，人工智能辅助未使技能最高的员工（最右侧）的生产率发生显著变化。

**English**  
In Figure III, Panels B–E we show that less skilled agents consistently see the largest gains across our other outcomes as well. For the highest-skilled workers, we find mixed results: a zero effect on AHT (Panel B); a small but positive effect for CPH (Panel C); and, interestingly, small but statistically significant decreases in RRs and customer satisfaction (Panels D and E).

**中文译文**  
图III的B至E面板表明，在其他结果变量上，低技能员工同样始终获得最大的改善。对于技能最高的员工，结果有好有坏：对平均处理时长（AHT）没有影响（B面板）；每小时处理对话数量（CPH）略有提高（C面板）；有趣的是，问题解决率和客户满意度小幅但显著下降（D、E面板）。

**English**  
These results are consistent with the idea that generative AI tools may function by exposing lower-skill workers to the best practices of higher-skill workers. Lower-skill workers benefit because AI assistance provides new solutions, whereas the best performers may see little benefit from being exposed to their own best practices. Indeed, the negative effects along measures of chat quality—RR and customer satisfaction—suggest that AI recommendations may distract top performers or lead them to choose the faster or less cognitively taxing option (following suggestions) rather than taking the time to come up with their own responses. Addressing this outcome is potentially important because the conversations of top agents are used for ongoing AI training.

**中文译文**  
上述结果与这样一种观点一致：生成式人工智能工具可能通过使低技能员工接触高技能员工的最佳实践而发挥作用。低技能员工之所以受益，是因为人工智能辅助向他们提供了新的解决方案；而表现最佳的员工接触的正是他们自身的最佳实践，因此可能获益甚微。事实上，在对话质量指标——问题解决率与客户满意度——上的负面影响表明，人工智能建议可能分散优秀员工的注意力，或使他们选择更快、更不费认知精力的方案（采纳建议），而不是花时间形成自己的回答。处理这一问题可能非常重要，因为优秀客服专员的对话会被用于人工智能的持续训练。

**English**  
Our results could be driven by mean reversion: agents who performed well just before AI adoption may see a natural decline in their productivity afterward, while lower-performing agents may rebound. To address this concern, we plot raw resolutions per hour in event time, graphed by skill tercile at AI treatment in Online Appendix Figure A.VII. If mean reversion were driving our observed effects, we would expect to see a convergence of productivity levels after treatment, with top tercile agents showing decreased performance and the least skilled agents demonstrating improved output. However, our analysis reveals a consistent linear increase in productivity across all skill levels after AI implementation, with no strong evidence of mean reversion, suggesting that productivity gains are attributable to AI assistance.

**中文译文**  
我们的结果可能由均值回归驱动：在人工智能采用前表现良好的员工，生产率之后可能自然下降，而表现较差的员工则可能出现反弹。为解决这一疑虑，我们在在线附录图A.VII中，按人工智能处理时点的技能三分位组绘制事件时间上的原始每小时解决问题数量。若均值回归驱动了所观察到的效应，我们应当看到处理后生产率水平趋同，即最高三分位组员工绩效下降，技能最低的员工产出提高。然而，我们的分析显示，人工智能实施后，各技能水平员工的生产率均稳定地线性增长，没有均值回归的有力证据，这表明生产率的提高归因于人工智能辅助。

**English**  
2. Pretreatment Worker Experience. We repeat our previous analysis for agent tenure to understand how the treatment effects of AI access vary by worker experience. To do so, we divide agents into five groups based on their months of tenure at the time the AI model is introduced. Some agents have less than a month of tenure when they receive AI access, whereas others have more than a year of experience. To isolate the effect of worker tenure, this analysis controls for the worker skill quintile at AI adoption, with the regression specification in Online Appendix J.C.

**中文译文**  
**2. 处理前员工经验。** 我们针对员工任职时间重复此前的分析，以理解获得人工智能使用权限的处理效应如何随员工经验而变化。为此，我们依据人工智能模型引入时员工已经任职的月数将其分为五组。部分员工获得人工智能权限时任职不足一个月，而另一些员工已有一年以上经验。为分离员工任职时间的影响，这项分析控制了员工采用人工智能时的技能五分位组，回归设定见在线附录J.C。

**English**  
In Figure IV, Panel A, we see a clear monotonic pattern in which the least experienced agents see the greatest gains in RPH. Agents with less than one month of tenure improve by 0.7 RPH, with larger effects for less experienced workers. In contrast, we see no effect for agents with more than a year of tenure.

**中文译文**  
在图IV的A面板中，我们看到明显的单调变化模式：经验最少的员工在每小时解决问题数量方面的增幅最大。任职不足一个月的员工RPH提高0.7，员工经验越少，效应越大。相比之下，任职超过一年的员工没有出现明显效应。

**English**  
In Figure IV, Panels B–E, we report results for other outcomes. In Panels B and C, we see that AI assistance generates large gains in call-handling efficiency, measured by AHTs and CPH, respectively, among the newest workers. In Panels D and E, we find positive effects of AI assistance on chat quality, as measured by RRs and customer satisfaction, respectively. For the most experienced workers, we see modest positive effects for AHT (Panel B), positive but statistically insignificant effects on CPH (Panel C), and small but statistically significant negative effects for measures of call quality and customer satisfaction (Panels D and E).

**中文译文**  
图IV的B至E面板报告其他结果变量。B、C面板显示，人工智能辅助使最新入职员工的对话处理效率大幅提高，分别由平均处理时长和每小时处理对话数量衡量。D、E面板显示，人工智能辅助对对话质量产生积极影响，分别由问题解决率和客户满意度衡量。对于经验最丰富的员工，平均处理时长方面出现较小的正向效应（B面板），每小时处理对话数量方面的效应为正但统计上不显著（C面板），而对话质量和客户满意度指标则出现较小但统计上显著的负向效应（D、E面板）。

**English**  
Overall, these patterns are very similar to our findings for agent skill, even though our regressions are designed to isolate the distinct roles of skill and experience—our skill regressions control for experience and vice versa. This suggests that even in the same task, access to AI systems disproportionately improves the performance of both novice and less skilled workers.

**中文译文**  
总体而言，这些模式与按员工技能划分的研究发现十分相似，尽管我们的回归设计旨在分别识别技能和经验的不同作用——技能回归控制经验，反之亦然。这表明，即便从事相同任务，使用人工智能系统也会使新手和技能较低的员工获得更大的绩效提升。

**English**  
3. Moving Down the Experience Curve. To further explore how AI assistance affects newer workers, we examine how worker productivity evolves on the job. In Figure V, we plot productivity variables by agent tenure for three distinct groups: agents who never receive access to the AI model (“never treated”), those who have access from the time they join the firm (“always treated”), and those who receive access in their fifth month with the firm (“treated 5 mo.”).

**中文译文**  
**3. 沿经验曲线加速进步。** 为进一步探究人工智能辅助对新员工的影响，我们考察员工在任职期间生产率的变化。在图V中，我们按照员工任职时间绘制三组员工的生产率指标：始终未获得人工智能模型权限的员工（从未接受处理）、从入职开始即拥有权限的员工（始终接受处理），以及入职第五个月获得权限的员工（第5个月接受处理）。

**English**  
We see that all agents begin at around 1.8 RPH. Never-treated workers (long-dashed blue line; color version available online) slowly improve their productivity with experience, reaching approximately 2.5 RPH 8–10 months later. In contrast, workers who always have access to AI assistance (short-dashed red line) increase their productivity to 2.5 RPH after only two months and continue to improve until they are resolving more than 3 CPH after five months of tenure. Comparing just these two groups suggests that access to AI recommendations helps workers move more quickly down the experience curve and reduces ramp-up time.

**中文译文**  
我们看到，所有员工最初的RPH均约为1.8。从未接受处理的员工（蓝色长虚线，彩色版可在线查看）随着经验积累缓慢提高生产率，在8至10个月后达到约2.5 RPH。相反，始终可获得人工智能辅助的员工（红色短虚线）仅两个月后就将生产率提高到2.5 RPH，并持续改善，任职五个月后每小时解决的问题超过3个（原文此处单位写为CPH）。仅比较这两组就表明，获得人工智能建议能够帮助员工更快沿经验曲线进步，并缩短达到熟练水平所需时间。

**English**  
The final group in Panel A tracks workers who begin their tenure without access to AI assistance but who receive access after five months on the job (solid green line). These workers initially improve at the same rate as never-treated workers, but after gaining AI access in month 5, their productivity begins to increase more rapidly, following the same trajectory as the always-treated agents. These findings demonstrate that AI assistance not only accelerates ramp-up for new workers but also increases the rate at which even experienced workers improve in their roles.

**中文译文**  
A面板的最后一组追踪初入职时没有人工智能辅助权限、但任职第五个月获得权限的员工（绿色实线）。这些员工最初以与从未接受处理的员工相同的速度进步，但在第五个月获得人工智能权限后，其生产率开始更加迅速地提高，并沿着与始终接受处理的员工相同的轨迹发展。这些发现表明，人工智能辅助不仅加速了新员工达到熟练水平的过程，还提高了有经验员工在岗位上继续进步的速度。

**English**  
In Online Appendix Figure A.VI, we plot these curves for other outcomes. We see clear evidence that the experience curve for always-treated agents is steeper for handle time, chats per hour, and resolution rates (Panels A–C). Panel D follows a similar but noisier pattern for customer satisfaction. Across many of the outcomes that we examine, agents with two months of tenure and access to AI assistance perform as well as or better than agents with more than six months of tenure who do not have access. AI assistance alters the relationship between on-the-job productivity and time, with potential implications for how firms might value prior experience, or approach training and worker development.

**中文译文**  
在在线附录图A.VI中，我们绘制其他结果变量对应的曲线。明确的证据表明，对于始终接受处理的员工，平均处理时长、每小时处理对话数量和问题解决率的经验曲线更加陡峭（A至C面板）。D面板中客户满意度的变化模式类似，但波动更大。在我们考察的多项结果指标上，任职两个月且能够获得人工智能辅助的员工，表现与任职六个月以上但没有使用权限的员工相当，甚至更好。人工智能辅助改变了在职生产率与时间之间的关系，这可能影响企业如何评价既往经验，以及如何开展培训和员工发展工作。


## VI. Adherence, Learning, Topic Handling, and Conversational Change / 建议采纳、学习、问题处理及对话变化

**English**  
We conduct the following analyses to understand better the mechanisms driving our main results. We examine patterns in how workers of varying skills engage AI recommendations. We look at how exposure to AI helps agents master their jobs, sharp- ening their diagnostic skills and language fluency, and how AI assistance influences the communication patterns of higher- and lower-skill workers.

**中文译文**  
为更好理解主要结果背后的机制，我们开展以下分析。我们考察不同技能员工使用人工智能建议的模式，分析接触人工智能如何帮助客服专员掌握工作技能、提升问题诊断能力和语言流利程度，以及人工智能辅助如何影响高技能与低技能员工的沟通模式。

### VI.A. Adherence to AI Recommendations / 人工智能建议采纳

**English**  
The AI tool we study makes suggestions, but agents are ultimately responsible for what they say to the customer. Thus far, our analysis evaluates the effect of AI assistance, irrespective of the frequency with which users adhere to its suggestions. Here we examine how closely agents adhere to AI recommendations and document the association between adherence and returns to adoption. We define adherence as the proportion of AI suggestions an agent typically adopts, when an AI suggestion is generated, omitting messages where the AI does not make suggestions. The AI company considers an agent to have adhered when they either directly copy the AI’s proposed text or manually enter highly similar content. To gauge initial adherence, we classify each treated agent into a quintile based on their level of adherence during their first month using the AI tool.

**中文译文**  
我们研究的人工智能工具提供建议，但员工最终对自己向客户表达的内容负责。迄今为止，我们的分析评估人工智能辅助的效应，而不考虑使用者采纳建议的频率。在此，我们考察员工采纳人工智能建议的程度，并记录建议采纳与采用收益之间的关联。我们将采纳率定义为在人工智能生成建议时，员工通常采纳这些建议的比例，不包括没有生成建议的消息。当员工直接复制人工智能提出的文本或手动输入高度相似的内容时，人工智能公司即认定其采纳了建议。为衡量初始采纳情况，我们根据每位接受处理的员工在使用该工具第一个月的采纳程度将其划分为五分位组。

**English**  
Figure VI, Panel A shows the distribution of average agent-month-level adherence for our post-AI sample, weighted by the log number of AI recommendations provided to that agent in that month. The average adherence rate is 38%, with an interquartile range of 23%–50%: agents frequently disregard recommendations. In fact, the share of recommendations followed is similar to the share of other publicly reported numbers for generative AI tools; a study of GitHub Copilot reports that individual developers use 27%–46% of code recommendations (Zhao 2023). Such behavior may be appropriate, given that AI models may make incorrect or irrelevant suggestions. In Online Appendix Figure A.IX, we further show that the variation in adherence is similar within locations and teams, indicating that it is not driven by some organizational segments being systematically more supportive than others.

**中文译文**  
图VI的A面板显示使用人工智能后样本中员工—月份层面平均采纳率的分布，权重为该员工当月收到的人工智能建议数量的对数。平均采纳率为38%，四分位距为23%至50%，员工经常不采纳建议。事实上，这一建议采纳比例与其他生成式人工智能工具公开报告的数据相似；一项关于GitHub Copilot的研究表明，个人开发者使用27%至46%的代码建议（Zhao 2023）。鉴于人工智能模型可能给出错误或不相关的建议，这种行为或许是恰当的。在线附录图A.IX进一步显示，不同地点和团队内部的采纳率变异程度相似，表明这种差异并非由某些组织部门系统性地比其他部门更加支持人工智能所驱动。

**English**  
Figure VI, Panel B shows that returns to AI model deployment are higher when agents follow recommendations. We measure this by dividing agents into quintiles based on the share of AI recommendations they follow in the first month of AI access. Following equation (3) in the Online Appendix, we separately estimate the impact of AI assistance for each group, including year-month, agent, and agent-tenure fixed effects. (A) (B)

**中文译文**  
图VI的B面板显示，员工采纳建议时，人工智能模型部署的收益更高。我们依据员工获得人工智能权限的第一个月内采纳建议的比例，将其分为五分位组。遵循在线附录方程（3），我们分别估计人工智能辅助对每个组别的影响，并纳入年月、员工和员工任职时间固定效应。

**English**  
We find a steady and monotonic increase in returns by agent adherence. Among agents in the lowest quintile, we still see a 10% gain in productivity, but for agents in the highest quintile, the estimated impact is over twice as high, close to 25%. Online Appendix Figure A.X shows the results for our other four outcome measures. The positive correlation between adherence and returns holds most strongly for AHT (Panel A) and CPH (Panel B), and more noisily for RR (Panel C) and customer satisfaction (Panel D).

**中文译文**  
我们发现，收益随员工采纳率稳定且单调上升。采纳率最低五分位组的员工生产率仍提高10%，最高五分位组的员工估计效应是其两倍以上，接近25%。在线附录图A.X显示其他四项结果指标。采纳与收益之间的正相关关系在平均处理时长（A面板）和每小时处理对话数量（B面板）中最为明显，而在问题解决率（C面板）和客户满意度（D面板）中估计波动更大。

**English**  
Our results are consistent with the idea that there is a treatment effect of following AI recommendations on productivity. We note that this relationship could also be driven by other factors: selection (agents who choose to adhere are more productive for other reasons) or selection on gains (agents who follow recommendations are those with the greatest returns). We consider the worker’s revealed preference: do they continue to follow AI recommendations over time? If our results were driven purely by selection, we would expect workers with low adherence to continue having low adherence, since it was optimal for them to do so.

**中文译文**  
我们的结果与采纳人工智能建议对生产率具有处理效应的观点一致。值得注意的是，这种关系也可能由其他因素驱动，例如选择效应（选择采纳建议的员工由于其他原因而具有更高生产率）或基于收益的选择（采纳建议的员工正是收益最大的人）。我们考察员工的显示性偏好：随着时间推移，他们是否继续采纳人工智能建议？如果结果完全由选择效应驱动，那么我们预期低采纳率的员工将继续维持低采纳率，因为这样做对他们而言是最优选择。

**English**  
Online Appendix Figure A.XI plots the evolution of AI adherence over time, for various categories of agents. Panel A begins by considering agents who differ in their initial AI compliance, which we categorize based on terciles of AI adherence in the first month of model deployment (initial adherence). We see that compliance either stays stable or grows over time. The initially most compliant agents continue to comply at the same rates (just above 50%). The initially least compliant agents increase their compliance over time: those in the bottom tercile initially follow recommendations less than 20% of the time, but by month five their compliance rates have increased by over 50%.

**中文译文**  
在线附录图A.XI绘制不同类别员工的人工智能建议采纳率随时间的演变。A面板首先考察初始采纳程度不同的员工，根据模型部署第一个月的采纳率（初始采纳率）将其分为三分位组。我们发现采纳率随时间推移保持稳定或提高。最初采纳率最高的员工继续以相同的比例采纳（略高于50%）。最初采纳率最低的员工则逐步提高采纳率：最低三分位组最初采纳建议的比例不足20%，但到第五个月时，其采纳率已提高50%以上。

**English**  
Panel B divides workers up by tenure at the time of AI deployment. More senior workers are initially less likely to follow AI recommendations: 30% for those with more than a year of tenure compared with 37% for those with less than three months of tenure. Over time, all workers increase adherence, with more senior workers doing so faster, and the groups converge five months after deployment.

**中文译文**  
 B面板按照人工智能部署时员工的任职时间分组。资深员工最初采纳人工智能建议的可能性较低：任职一年以上的员工采纳率为30%，任职不足三个月的员工为37%。随着时间推移，所有员工均提高采纳率，其中资深员工提高得更快，部署五个月后各组趋于一致。

**English**  
In Panel C, we show the same analysis by worker skill at AI deployment. We see that compliance rates are similar across skill groups, and all groups increase their compliance over time. In Online Appendix Figure A.XII we show that these patterns are robust to examining within-agent changes in adherence (that is, adherence rates residualized by agent fixed effects), suggesting that increases in adherence over time are not driven exclusively by less adherent agents leaving.

**中文译文**  
C面板按人工智能部署时员工的技能进行相同分析。我们发现各技能组的采纳率相似，所有组的采纳率均随时间上升。在线附录图A.XII显示，在考察员工内部采纳程度变化（即剔除员工固定效应后的采纳率）时，这些模式仍保持稳健，表明采纳率随时间提高并非完全由低采纳率员工离职所驱动。

**English**  
The results in Online Appendix Figures A.XI and A.XII are consistent with agents, particularly those who are initially more skeptical, coming to value AI recommendations over time. We note that high-skill agents increase their adherence as quickly as their lower-skill peers, even though their productivity gains are smaller and—in the case of some quality measures—even negative. This suggests an alternate possibility: some agents may be overrelying on AI recommendations beyond what is optimal in the long run. Top agents, in particular, may see little additional value in taking the time to provide the highest-quality inputs when an adequate AI suggestion is readily available. High AI adherence in the present may then reduce the quality or diversity of solutions used for AI training in the future. However, in the short run, our analysis finds no evidence that the model is declining in quality over our sample period. In Online Appendix Figure A.VIII, we show that workers who received later access to the AI system— and therefore to a more recently updated version—had similar first-month treatment effects as those who received access to an earlier version of the model.

**中文译文**  
在线附录图A.XI和A.XII的结果与这样一种解释一致：员工，尤其是最初较为怀疑的员工，逐渐认识到人工智能建议的价值。我们注意到，高技能员工提高采纳率的速度与低技能同事一样快，尽管他们的生产率收益更小，在某些质量指标上甚至为负。这提示了另一种可能：一些员工对人工智能建议的依赖程度可能超过长期最优水平。特别是表现最佳的员工，在能够轻易获得足够好的人工智能建议时，可能认为耗费时间提供最高质量的输入并无太多额外价值。当前较高的建议采纳率可能降低未来人工智能训练所用解决方案的质量或多样性。不过，短期内我们没有发现模型在样本期间质量下降的证据。在线附录图A.VIII显示，较晚获得人工智能系统权限（因而使用最近更新版本）的员工与较早获得旧版本权限的员工具有相似的首月处理效应。

### VI.B. Worker Learning / 员工学习

**English**  
A key question raised by our findings so far is whether these improvements in productivity and changes in communication patterns reflect durable changes in the human capital of workers or simply their growing reliance on AI assistance. In the latter case, the introduction of AI assistance could actually lead to an erosion in human capital, and we would expect treated workers to be less able to address customer questions if they are no longer able to access AI assistance. For example, research in cognitive science has shown that individuals learn less about spatial navigation when they follow GPS directions, relative to using a traditional map (Brügger, Richter, and Fabrikant 2019).

**中文译文**  
迄今为止的研究发现引出一个关键问题：生产率的提高及沟通模式的变化，究竟反映员工人力资本的持久变化，还是仅仅反映他们对人工智能辅助的依赖增强？如果是后者，引入人工智能辅助实际可能造成人力资本贬损，而且我们预期，接受处理的员工失去人工智能辅助权限时，解决客户问题的能力会下降。例如，认知科学研究表明，与使用传统地图相比，按照GPS导航信息行动的人对于空间导航的学习更少（Brügger, Richter, and Fabrikant 2019）。

**English**  
We examine how workers perform during periods in which they are not able to access AI recommendations due to technical issues at the AI firm. Outages occur occasionally in our data and can last anywhere from a few minutes to a few hours. During an outage, the system fails to provide recommendations to some (but not necessarily all) workers. For example, outages may affect agents who log into their computers after the system crashes, but not those working at the same time who had signed in earlier. Outages may also affect workers using one physical server but not another. Our AI firm tracks the most significant outages to perform technical reviews of what went wrong. We compile these system reports to identify periods in which a significant fraction of chats are affected by outages.

**中文译文**  
我们考察由于人工智能公司的技术问题导致员工无法获得人工智能建议的期间内的绩效。数据中偶尔会出现系统故障，持续时间从几分钟到数小时不等。系统故障期间，系统无法向部分（而非必然全部）员工提供建议。例如，故障可能影响系统崩溃后登录计算机的员工，而不影响同一时段工作但提前登录的员工；也可能影响使用某台物理服务器的员工，而不影响使用另一台服务器的员工。人工智能公司会记录最重大的故障以开展技术复盘。我们汇总这些系统报告，以识别大量对话受故障影响的期间。

**English**  
Online Appendix Figure A.XIII shows an example of such an outage, which occurred on September 10, 2020. The y-axis plots the share of posttreatment chats (e.g., those occurring after the AI system has been deployed for a given agent) for which the AI software does not provide any suggestions, aggregated to the hour level. The x-axis tracks hours in days leading up to and following the outage event (hours with fewer than 15 posttreatment chats are plotted as zeros for figure clarity). During non-outage periods, the share of chats without AI recommendations is typically 30% to 40%, reflecting that the AI system does not normally generate recommendations in response to all messages. On the morning of September 10, however, we see a notable spike in the number of chats without recommendations, increasing to almost 100%. Records from our AI firm indicate that this outage was caused by a software engineer running a load test that crashed the system.

**中文译文**  
在线附录图A.XIII展示此类故障的一个实例，发生于2020年9月10日。纵轴绘制人工智能软件没有提供任何建议的处理后对话（例如某员工已部署人工智能系统后发生的对话）占比，汇总到小时层面。横轴追踪故障发生前后数日中的各小时（为使图形清晰，处理后对话不足15次的小时绘制为零）。在非故障期间，没有人工智能建议的对话占比通常为30%至40%，反映系统通常不会针对每条消息都生成建议。然而，9月10日上午，没有建议的对话占比明显激增至接近100%。人工智能公司的记录表明，故障原因是一名软件工程师执行负载测试，导致系统崩溃。

**English**  
Figure VII examines the impact of access to the AI system for chats that occur during and outside these outage periods. These regressions are estimated at the individual-chat level to precisely compare conversations that occurred during outage periods with those that did not. Because we do not have information on chat resolution at this level of granularity, our main outcome measure is chat duration. Panel A considers the effect of AI assistance using only post-adoption periods in which the AI system is not affected by a software outage. Consistent with our main results, we see an immediate decline in the duration of individual chats by approximately 10% to 15%.

**中文译文**  
图VII考察在故障期间及非故障期间发生的对话中，使用人工智能系统的影响。回归在单次对话层面估计，以便精确比较故障期间与其他期间的对话。由于没有这一细分层级的问题解决信息，我们的主要结果变量为对话时长。A面板仅使用人工智能采用后系统未受软件故障影响的期间考察人工智能辅助的效应。与主要结果一致，我们观察到单次对话时长立即减少约10%至15%。

**English**  
In Panel B, we use the same pretreatment observations, but now restrict to post-adoption periods that are affected by large outages. We find that even during outage periods when the AI system is not working, AI-exposed agents continue to handle calls faster (equivalent to 15%–25% declines in chat duration). Because AI outages are rare, our estimates are noisy and could reflect differences in the types of chats that are seen during outage periods than during non-outage periods. However, when focusing on the size of estimated effects over time, an interesting pattern emerges. Rather than declining immediately post-adoption and staying largely stable as we see in Panel A for non-outage periods, Panel B shows that the benefit of exposure to AI assistance increases with time during outage periods. That is, if an outage occurs one month after AI adoption, workers do not handle the chat much more quickly than their pre-adoption baseline. If an outage occurs after three months of exposure to AI recommendations, workers handle the chat faster—even though they are not receiving direct AI assistance in either case.

**中文译文**  
B面板使用相同的处理前观测值，但将采用后期间限制为受重大系统故障影响的时段。我们发现，即使在人工智能系统无法工作的故障期间，曾接触人工智能的员工仍能更快处理对话（相当于对话时长减少15%至25%）。由于人工智能故障很少发生，估计结果较为嘈杂，也可能反映故障时段与非故障时段对话类型之间的差异。然而，如果着眼于估计效应随时间的大小，会出现有趣的模式。不同于A面板非故障期间所示的采用后立即下降并大致保持稳定，B面板显示，发生故障时，此前接触人工智能辅助的收益会随时间增加。也就是说，如果在采用人工智能后一个月发生故障，员工处理对话的速度并不比采用前基准水平快多少；如果在接触人工智能建议三个月后发生故障，员工处理对话的速度会提高——尽管两种情形下都未直接得到人工智能辅助。

**English**  
Panel B highlights the potential scope for improving existing employee training practices. Prior to AI assistance, training was limited to brief weekly coaching sessions where managers reviewed select conversations and provided feedback. By necessity, managers can only provide feedback on a small fraction of the conversations an agent conducts. Moreover, because managers are often short on time and may lack training, they often simply point out weak metrics (“you need to reduce your handling time”) rather than identifying strategies for how an agent could better approach a problem (“you need to ask more questions at the beginning to diagnose the issue better”). Such coaching can be ineffective and counterproductive to employee engagement (Berg et al. 2018). In contrast, AI assistance offers workers specific, real-time, actionable suggestions, potentially addressing a limitation of traditional coaching methods.

**中文译文**  
B面板突显改善现有员工培训实践的潜在空间。在人工智能辅助之前，培训仅限于简短的每周辅导，经理回顾选定的对话并提供反馈。受客观条件限制，经理只能对员工处理的一小部分对话进行反馈。此外，经理通常时间不足并可能缺乏培训，因此往往只是指出薄弱指标（例如需要缩短处理时间），而不是提出员工如何更好处理问题的策略（例如需要在开始时多提问以更好诊断问题）。这类辅导可能缺乏成效，并对员工投入产生反作用（Berg et al. 2018）。相比之下，人工智能辅助为员工提供具体、实时、可操作的建议，有可能弥补传统辅导方法的局限。

**English**  
To better understand how learning might occur, in Figure VII, Panels C and D, we divide our main study of outage events by the initial adherence of the worker to AI, as described in Section VI.A. When a worker chooses not to follow a particular AI recommendation, they miss the opportunity to observe how the customer might respond. AI suggestions may prompt workers to communicate in ways that differ from their natural style, such as by expressing more enthusiasm or empathy or by frequently pausing to recap the conversation. Workers who do not try out these recommendations may never realize that customers could react positively to them.

**中文译文**  
为更好理解学习可能如何发生，在图VII的C、D面板中，我们按照第六节A部分所述员工初始人工智能建议采纳率，对主要故障事件研究进行分组。当员工选择不采纳某项人工智能建议时，他们错过了观察客户可能如何回应的机会。人工智能建议可能促使员工采用不同于其自然风格的沟通方式，例如表现出更多热情或同理心，或经常停下来总结对话。未尝试这些建议的员工可能永远不会意识到，客户可能对此作出积极回应。

**English**  
Panel C reveals that workers with high initial adherence to AI recommendations experience significant and rapid declines in chat processing times, even during outages, relative to their pre-adoption baseline. In contrast, Panel D shows no such improvement for workers who frequently deviate from AI suggestions; they see no reduction in chat times during outage periods, even after prolonged AI access.

**中文译文**  
C面板显示，相较于采用前基准水平，初始建议采纳率高的员工即使在故障期间也经历显著且快速的对话处理时长下降。相比之下，D面板显示经常偏离人工智能建议的员工未发生此类改善；即使长时间拥有人工智能权限，他们在故障期间的对话时长也没有缩短。

**English**  
These findings suggest that workers learn more by actively engaging with AI suggestions and observing firsthand how customers respond. These findings are consistent with other evidence from education that higher adherence and engagement with LLM-generated responses positively affected learning (Kumar et al. 2023). In addition to directly improving productivity, exposure to AI assistance could supplement existing on-the-job training programs.

**中文译文**  
这些研究发现表明，员工积极参与人工智能建议并亲自观察客户如何回应时，能够学到更多。这些发现与教育领域的其他证据一致，即更高程度地采纳和参与大语言模型生成的回答，对学习产生了积极影响（Kumar et al. 2023）。除直接提高生产率外，接触人工智能辅助还可能补充现有的在职培训计划。

### VI.C. Handling Routine and Nonroutine Topics / 常规与非常规问题的处理

**English**  
In addition to varying by the characteristics of the worker, the effect of AI assistance could depend on the types of problems it is asked to resolve. Agents encounter customer questions that range from common requests for help on-boarding an employee or changing a password to less common issues such as setting up wage garnishments in child support cases or ensuring compliance with international tax treaties. We examine how the effect of AI assistance varies between more and less routine customer problems. We use Gemini, an LLM developed by Google DeepMind, to classify the interactions into topic categories. The details of this process, along with our human validation of the LLM classification process, are described in Online Appendix J.B (Gemini Team 2023).

**中文译文**  
除随员工特征变化之外，人工智能辅助的影响还可能取决于要求其解决的问题类型。员工遇到的客户问题范围很广，从帮助员工入职或修改密码等常见请求，到处理子女抚养费案件中的工资扣缴、确保遵守国际税收协定等较少见的问题。我们考察人工智能辅助对不同常规程度客户问题的影响差异。使用Google DeepMind开发的大语言模型Gemini将互动归入各主题类别。这一过程及我们对大语言模型分类过程的人工验证详见在线附录J.B（Gemini Team 2023）。

**English**  
Online Appendix Figure A.XIV reports the distribution of conversation topics in our data set. Unsurprisingly, we observe a small number of frequent issues, accompanied by a long tail of less common problems. Specifically, the two most prevalent topics—payroll and taxes, and account access and management— make up half of all conversations, and the top 16 topics represent over 90% of all chats.

**中文译文**  
在线附录图A.XIV报告数据集中的对话主题分布。不出意料，我们观察到少量频繁出现的问题，以及大量较不常见问题构成的长尾。具体而言，最常见的两个主题——工资薪酬与税收、账户访问与管理——占所有对话的一半，而前16个主题占全部对话的90%以上。

**English**  
To evaluate the impact of AI assistance based on the frequency of customer inquiries, we categorize conversations into four distinct groups. The Payroll/Account category, comprising 50% of all chats, includes inquiries related to payroll, taxes, and account access and management. The next 25% of chats covers five categories, including those dealing with bank transfers or managing subscriptions. The following 15% of chats encompass nine topics, and the final 10% of chats consists of all the remaining topics. Our regression, in Online Appendix J.C, is conducted at the chat level, with a focus on chat duration.

**中文译文**  
为依据客户咨询的频率评估人工智能辅助的影响，我们将对话划分为四组。工资薪酬／账户类别占全部对话的50%，包括工资薪酬、税收、账户访问与管理相关问题。接下来的25%对话涵盖五个类别，包括银行转账或订阅管理。再接下来的15%对话包含九个主题，最后10%的对话由其余所有主题构成。回归在对话层面开展，重点关注对话时长，详见在线附录J.C。

**English**  
Figure VIII, Panel A shows the average treatment effect of AI assistance based on how common the inquiry is. The pattern is non-monotonic and suggests that AI assistance has the greatest effect on workers’ ability to handle problems that are moderately rare. Workers with access to AI assistance handle the most routine problems—payroll and account management—about four to five minutes faster, which corresponds to an approximately 10% decrease from the pretreatment mean duration for these topics. We see the largest decline, five to six minutes, for issues that are in the 75th–90th percentiles of topic rarity, corresponding to a (B) (A) 14% reduction from the pretreatment means for those topics. Finally, we see a smaller four-minute or 11% decrease for the most rare problems. It should be noted that the system does not provide suggestions at all when there was insufficient training data.

**中文译文**  
图VIII的A面板展示人工智能辅助按咨询普遍程度划分的平均处理效应。这种模式并非单调，表明人工智能辅助对于员工处理中等罕见程度问题的能力影响最大。拥有人工智能辅助权限的员工处理最常规问题（工资薪酬、账户管理）快约4至5分钟，相当于这些主题处理前平均时长减少约10%。主题罕见程度处于第75至90百分位的问题，时长下降最大，为5至6分钟，相当于处理前均值下降14%。最后，最罕见问题的时长降幅较小，为4分钟或11%。需要注意的是，当训练数据不足时，系统完全不会提供建议。

**English**  
These results highlight the difference between the technical quality of an AI system and its potential productivity effects in real-world settings. AI models generally perform better when trained on large data sets, which provide diverse examples and richer contextual information. Such data sets enable the model to learn more robust and generalizable patterns while reducing the risk of overfitting (Halevy, Norvig, and Pereira 2009). Consequently, we might expect an AI system to function best when dealing with routine problems, where training data are abundant.

**中文译文**  
这些结果突显人工智能系统的技术质量与其在现实环境中潜在生产率效应之间的区别。人工智能模型一般在大型数据集训练时表现更好，因为大型数据集提供多样化示例和更丰富的情境信息。这使模型能够学习更稳健、更具泛化能力的模式，同时降低过拟合风险（Halevy, Norvig, and Pereira 2009）。因此，我们可能预期人工智能系统在处理训练数据丰富的常规问题时表现最佳。

**English**  
The value of AI systems is less straightforward when they are used to complement human workers. Customer-service agents, especially those dealing with common issues, are specifically trained to address these routine problems and become most experienced answering them. For example, even novice workers are likely to know how to reset a customer’s password. In such cases, access to even high-quality AI assistance may not have a large complementary effect. Rather, as our findings suggest, the impact of an AI system on workplace productivity depends critically on its capabilities relative to workers’ baseline skills. The greatest productivity gains may occur not where the AI system is most capable in absolute terms, but where its capabilities most effectively complement or exceed those of human workers.

**中文译文**  
当人工智能系统用于补充人类劳动者时，其价值则没有那么直接。客服专员，特别是处理常见问题的员工，接受专门培训以解决这些常规问题，并在回答这些问题方面拥有最丰富的经验。例如，即便是新手也可能知道如何重置客户密码。在此类情况下，即便能够获得高质量人工智能辅助，也可能没有很大的互补效应。相反，正如研究发现所表明的，人工智能系统对工作场所生产率的影响在很大程度上取决于其能力相对于员工基准技能的水平。最大的生产率提升可能并不发生在人工智能系统绝对能力最强的领域，而发生在其能力最有效地补充或超越人类劳动者能力的领域。

**English**  
In our setting, the heterogeneous effect of AI access appears to reflect both factors. AI access has the smallest reduction in handle time for problems where human agents are already well trained (very routine problems) or where its training data may be sparse (very rare problems). We see the largest improvements in the handle time for moderately uncommon problems. The AI system is likely to have enough training data to assess these problems, while individual agents are less likely to have had much firsthand experience. For example, the AI-recommended links to potentially relevant technical documentation may be particularly valuable for the types of cases where agents otherwise would need to search for an answer.

**中文译文**  
在我们的研究情境中，人工智能权限的异质性效应似乎反映上述两种因素。对于员工已经接受良好训练的问题（非常常规的问题），或者人工智能训练数据可能稀缺的问题（非常罕见的问题），处理时长降幅最小。中等罕见问题的处理时长改善最大。人工智能系统可能拥有足够的训练数据评估这些问题，但个体员工不太可能拥有丰富的直接经验。例如，人工智能推荐的潜在相关技术文档链接，对员工原本需要搜索答案的问题可能尤其有价值。

**English**  
To examine the role of agent-specific experience, Figure VIII, Panel B plots the effect of AI assistance on chat duration by quartiles of topic frequency with respect to an individual agent, controlling for the overall frequency of a problem. AI assistance re- duces conversation times by 15% for the least common problems compared with 10% for the most common. Once we control for a topic’s overall frequency, we find a monotonic relationship between agent-specific exposure to a problem and the impact of AI. That is, holding constant the AI model’s exposure to a problem, the effect of AI assistance is greatest for problems that a specific agent is least exposed to. Although AI in isolation may be most effective where training data is most plentiful, the marginal value of AI assistance appears to be highest where humans have a greater need for AI input.

**中文译文**  
为考察员工特定经验的作用，图VIII的B面板在控制问题总体频率的同时，按主题对个体员工而言的出现频率四分位组，绘制人工智能辅助对对话时长的效应。人工智能辅助使最不常见问题的对话时长下降15%，相比之下最常见问题下降10%。控制主题总体频率后，我们发现员工特定的问题接触程度与人工智能影响之间存在单调关系。也就是说，在人工智能模型接触某问题的程度保持不变时，对于特定员工最少接触的问题，人工智能辅助的效应最大。尽管人工智能单独使用时可能在训练数据最充分的领域最有效，但在人类更加需要人工智能投入的领域，人工智能辅助的边际价值似乎最高。

### VI.D. Conversational Style / 对话风格

**English**  
1. English Fluency. The ability to communicate in clear, idiomatic English is crucial for customer satisfaction and the job performance of contact workers serving U.S. customers. In our data, 80% of the agents are based in the Philippines, where many residents are fluent English speakers for various cultural and historical reasons. However, cultural differences and language nuances occasionally lead to misunderstandings or a sense of disconnect, even when an agent’s technical language skills are strong. We assess how AI assistance influences workers’ ability to communicate clearly.

**中文译文**  
**1. 英语流利程度。** 对于服务美国客户的联络中心员工而言，使用清晰、地道的英语进行沟通对于客户满意度和工作绩效至关重要。我们的数据中80%的客服专员位于菲律宾，出于多种文化及历史原因，当地许多居民能流利使用英语。然而，即便员工的技术性语言技能很强，文化差异和语言细微差别有时也会导致误解或疏离感。我们评估人工智能辅助如何影响员工清晰沟通的能力。

**English**  
We measure the proficiency of text in two ways: its comprehensiblity and its native fluency. The comprehensibility score assesses whether the agent produces text that is cogent and easy to understand, using a scale of 1–5, where 1 indicates “very difficult to comprehend” and 5 signifies “very fluent and easily understandable, with no significant errors.” In contrast, native fluency focuses on whether the text was likely to have been produced by a native speaker of American English. Native fluency is based on the Interagency Language Roundtable “functionally native” proficiency standard. The native-fluency score is also on a five-point scale where 1 indicates a writer is “definitely not a native American English speaker” and 5 indicates they definitely are. For instance, “I could care less” is grammatically incorrect but a common Englishlanguage expression. On the other hand, Filipino agents often use the greeting “to have a blessed day,” which is grammatically correct, but not a common greeting in the United States. We use Gemini to score agents’ text in each conversation along these two dimensions. For more information on our specific approach, prompts, and validation tests, see Online Appendix J.B.5.

**中文译文**  
我们从两个方面衡量文本熟练程度：可理解性和母语流利程度。可理解性评分评估员工生成的文本是否连贯易懂，采用1至5分量表，1代表极难理解，5代表非常流畅、容易理解且没有明显错误。相比之下，母语流利程度关注文本是否可能由美国英语母语者生成，依据跨机构语言圆桌会议的功能性母语水平标准。该评分同样采用五分制，1代表作者肯定不是美国英语母语者，5代表肯定是。例如，“I could care less”在语法表达上不正确，但却是常见英语表达；另一方面，菲律宾员工常使用“to have a blessed day”这一问候语，语法正确，但在美国并不常见。我们使用Gemini从这两个维度对员工在每次对话中的文本进行评分。具体方法、提示词和验证检验见在线附录J.B.5。

**English**  
The general level of both comprehensibility and native fluency is high. Before having AI access, the interquartile range of comprehensibility scores was 4.28–4.67; for native fluency it was 4.26–4.65. Despite this high baseline level, we find clear evidence that access to AI assistance increases proficiency scores. Online Appendix Figure A.XV presents the raw pre- and postAI distribution of comprehensibility and native-fluency scores for never-treated workers, pretreatment workers, and posttreatment workers. The never-treated and pretreatment workers have identical distributions, but we see markedly higher scores for posttreatment workers. In Figure IX, Panels A and B we report the accompanying event studies, which show that AI access leads to large improvements in both comprehensibility and native fluency.

**中文译文**  
可理解性和母语流利程度的总体水平都很高。在获得人工智能权限之前，可理解性评分的四分位区间为4.28至4.67，母语流利程度为4.26至4.65。尽管基准水平已经很高，我们依然发现获得人工智能辅助权限提高了熟练程度评分的明确证据。在线附录图A.XV展示从未接受处理员工、处理前员工及处理后员工使用人工智能前后的原始可理解性和母语流利程度评分分布。从未接受处理和处理前的员工分布相同，而处理后员工的得分明显更高。图IX的A、B面板报告相应事件研究结果，表明人工智能权限使可理解性与母语流利程度均大幅改善。

**English**  
Finally, in Figure IX, Panels C and D, we report separate coefficients for U.S.- and Philippines-based workers. We see a positive effect for all workers, but a larger improvement for workers based in the Philippines.

**中文译文**  
最后，图IX的C、D面板分别报告位于美国和菲律宾员工的估计系数。所有员工均获得正向效应，但菲律宾员工的改善幅度更大。

**English**  
2. Textual Convergence. The foregoing analysis focuses on an important but narrow aspect of how workers communicate. To gain a broader understanding of AI’s influence on communication patterns, we examine how the text produced by workers evolves over time: do they change how they write relative to their preAI baseline, and does AI access affect the relative communication patterns of high- and low-skill workers? Because tacit knowledge is, by definition, not something that can be codified as a set of rules, we examine the overall textual similarity of conversations using textual embeddings, rather than looking for the presence of specific formulaic phrases (Hugging Face 2023).

**中文译文**  
**2. 文本趋同。** 上述分析聚焦员工沟通方式的一个重要但较狭窄的方面。为更全面理解人工智能对沟通模式的影响，我们考察员工生成文本如何随时间变化：与使用人工智能之前的基准相比，他们是否改变书写方式？人工智能权限是否影响高技能与低技能员工的相对沟通模式？根据定义，隐性知识无法被编码为一套规则，因此我们使用文本嵌入考察对话的总体文本相似性，而不是寻找特定的程式化短语（Hugging Face 2023）。

**English**  
Online Appendix Figure A.XVI, Panel A plots the evolution of agents’ communication over time, before and after access to AI assistance. We compute the cosine similarity of agents’ text in each given event-time week to their own chats from the month before AI deployment (week −4 to week −1). Cosine similarity runs from zero to one, with zero meaning two pieces of text are orthogonal (when represented as semantic vectors), and one indicating exact semantic similarity.

**中文译文**  
在线附录图A.XVI的A面板绘制员工获取人工智能辅助权限前后的沟通演变。我们计算员工各事件周文本与其部署前一个月（第−4至−1周）自身对话文本之间的余弦相似度。余弦相似度取值为0至1，其中0表示两段文本在以语义向量表示时彼此正交，1表示语义完全相似。

**English**  
Before deploying AI, the similarity between a worker’s own text from month to month is stable at 0.67, which reflects consistency in an individual agent’s language use, while also capturing differences in the topics and customers that she faces. After AI deployment, the similarity of agents’ text drops. The drop is equivalent to about half of a standard deviation of within-agent cosine similarity across the pre-period. This is consistent with the idea that AI assistance changes the content of agents’ messages, rather than merely leading workers to type the same content but faster. Online Appendix Figure A.XVI, Panel B plots the average change in textual content separately by pre-AI worker skill. Lower-skill agents experience greater textual change after AI adoption, relative to top performers.

**中文译文**  
部署人工智能之前，员工自身文本在月份之间的相似度稳定在0.67，这既反映个体员工语言使用的一致性，也捕捉其所面对主题和客户的差异。部署人工智能后，员工文本相似度下降，下降幅度约相当于处理前员工内部余弦相似度的半个标准差。这与人工智能辅助改变员工消息内容而非仅让员工更快输入相同内容的观点一致。在线附录图A.XVI的B面板分别按照使用人工智能前的员工技能绘制文本内容的平均变化。相较于表现最佳的员工，低技能员工在采用人工智能后经历了更大的文本变化。

**English**  
We find across-worker changes in communication changes with AI access. Online Appendix Figure A.XVI, Panel C plots the cosine similarity between high- and low-skill agents at specific moments in calendar time, separately for workers without (blue dots) and with (red diamonds) access to AI assistance. For non-AI users, we define skill levels based on monthly quintiles of our skill index. For AI users, we use skill quintiles at the time of AI deployment. Without AI, high- and low-productivity workers show a moderate level of similarity in their language use, with an average cosine similarity between high and low workers of 0.55. This similarity remains stable over time, suggesting that there are no divergent trends between skill groups that do not have access to AI assistance. After AI adoption, text similarity between high- and low-skill workers begins increasing, from 0.55 to 0.61. Although this change may seem modest, it represents a substantial narrowing of language gaps, given that the average similarity of a high-skill worker’s own pre- and post-AI text is only 0.67. The change is equivalent to half of a standard deviation of the average high- and low-worker textual similarity.

**中文译文**  
我们发现，获得人工智能权限后，员工之间的沟通也发生变化。在线附录图A.XVI的C面板绘制特定日历时点高技能与低技能员工之间的余弦相似度，并分别展示没有人工智能辅助权限的员工（蓝点）和拥有权限的员工（红色菱形）。对于不使用人工智能的员工，我们根据技能指数的月度五分位组定义技能水平；对于人工智能使用者，采用部署时的技能五分位组。没有人工智能时，高生产率与低生产率员工的语言使用呈现中等程度相似性，二者平均余弦相似度为0.55。这一相似度随时间保持稳定，表明未获得辅助权限的各技能组之间不存在分化趋势。采用人工智能后，高、低技能员工的文本相似度开始从0.55提高到0.61。尽管这一变化看似不大，但考虑到高技能员工自身使用人工智能前后文本的平均相似度仅为0.67，这代表语言差距显著缩小，约相当于高低技能员工平均文本相似度的半个标准差。

**English**  
Taken together, the patterns in Online Appendix Figure A.XVI are consistent with AI assistance leading to more pronounced changes in how lower-skill workers communicate and ultimately to their communicating more like high-skill workers. We caution that changes in agent text can reflect many factors that are not directly related to a worker’s style or tacit skills, such as changes in conversation topics driven by customers. As a result, this analysis is only suggestive.

**中文译文**  
综合来看，在线附录图A.XVI的模式与人工智能辅助促使低技能员工沟通方式发生更明显变化、最终使其更像高技能员工的观点一致。需要谨慎的是，员工文本的变化可能反映许多与员工风格或隐性技能没有直接关系的因素，例如客户驱动的对话主题变化。因此，这一分析仅属于提示性证据。

## VII. Effects on the Experience of Work / 对工作体验的影响

### VII.A. Customer Sentiment / 客户情绪

**English**  
Qualitative studies suggest that working conditions for contact-center agents can be unpleasant. Customers often vent their frustrations to anonymous service agents; in our data, we see regular instances of swearing, verbal abuse, and “yelling” (typing in all caps). The stress associated with this type of emotional labor is often cited as a key cause of burnout and attrition among customer-service workers (Lee 2015).

**中文译文**  
定性研究表明，联络中心客服专员的工作条件可能令人不愉快。客户常向匿名客服专员发泄不满；我们的数据经常出现辱骂、言语攻击和“喊叫”（全部使用大写字母输入）的情形。这种情绪劳动所伴随的压力经常被认为是客服员工职业倦怠和离职的主要原因（Lee 2015）。

**English**  
Access to AI assistance may affect how customers treat agents, but in theory, the direction and magnitude of these effects are ambiguous. AI assistance may improve the tenor of conversations by helping agents set customer expectations or resolve their problems more quickly. Alternatively, customers may become more frustrated if AI-suggested language feels “corporate” or insincere.

**中文译文**  
获得人工智能辅助权限可能影响客户如何对待员工，但理论上这些效应的方向与大小并不明确。人工智能辅助可能帮助员工管理客户预期或更快解决其问题，从而改善对话氛围。另一种可能是，如果人工智能建议的措辞显得过于官样或不真诚，客户可能更加沮丧。

**English**  
To assess this, we capture the affective nature of both agent and customer text, using sentiment analysis (Mejova 2009). For this analysis, we use SiEBERT, an LLM that is fine-tuned for sentiment analysis using a variety of data sets, including product reviews and social media posts (Hartmann et al. 2023). Sentiment is measured on a scale from −1 to 1, where −1 indicates negative sentiment and 1 indicates positive. In a given conversation, we compute separate sentiment scores for both agent and customer text. We aggregate these chat-level variables into a measure of average agent sentiment and average customer sentiment for each agent-year-month.

**中文译文**  
为评估这一点，我们采用情绪分析捕捉员工和客户文本中的情感特征（Mejova 2009）。我们使用SiEBERT，这是利用产品评论、社交媒体帖子等多个数据集进行微调以开展情绪分析的大语言模型（Hartmann et al. 2023）。情绪用−1至1之间的量表衡量，其中−1表示负面情绪，1表示正面情绪。在每次对话中，我们分别计算员工文本和客户文本的情绪评分，再将这些对话层面的变量汇总为员工—年月层面的平均员工情绪与平均客户情绪。

**English**  
Figure X, Panels A and B consider how sentiment scores respond following the rollout of AI assistance. In Panel A, we see an immediate and persistent improvement in customer sentiment. This effect is large: according to Table IV, column (1), access to AI improves the mean customer sentiments (averaged over an agent-month) by 0.18 points, equivalent to half of a standard deviation. In Panel B, we see no detectable effect for agent sentiment, which is already very high at baseline. Table IV, column (2) indicates agent sentiments increase by only 0.02 points or about 1% of a standard deviation.

**中文译文**  
图X的A、B面板考察推出人工智能辅助后情绪评分的变化。A面板显示客户情绪立即并持续改善，且效应很大：根据表IV第（1）列，获得人工智能权限使员工—月份层面平均客户情绪提高0.18分，相当于半个标准差。B面板显示，员工情绪在基准期已很高，未观察到明显效应。表IV第（2）列显示员工情绪仅增加0.02分，约为标准差的1%。

**English**  
Focusing on customer sentiment, Online Appendix Figure A.XVII, Panels C and D examine whether access to AI has different effects across agents. We find access to AI assistance significantly improves how customers treat agents of all skill and experience levels, with the largest effects for agents in the lower to lower-middle range of both the skill and tenure distributions. Consistent with our productivity results, the highest-performing and most experienced agents see the smallest benefits of AI access. These results suggest that AI recommendations, which were explicitly designed to prioritize more empathetic responses, may improve agents’ demonstrated social skills and have a positive emotional effect on customers.

**中文译文**  
围绕客户情绪，在线附录图A.XVII的C、D面板考察人工智能权限对不同员工是否存在差异化效应。我们发现，获得人工智能辅助权限显著改善客户对所有技能和经验水平员工的态度，其中技能及任职时间处于较低至中低区间的员工效应最大。与生产率结果一致，表现最好的员工和经验最丰富的员工获益最少。这些结果表明，有意优先提供更具同理心回复的人工智能建议，可能增强员工实际表现出的社交技能，对客户产生积极的情绪影响。

### VII.B. Customer Confidence and Managerial Escalation / 客户信任与向主管升级

**English**  
Changes in individual productivity may have broader implications for organizational workflows (Athey et al. 1994; Athey and Stern 1998; Garicano 2000). In most customer-service settings, frontline agents attempt to resolve customer problems but can seek the help of supervisors when they are unsure how to proceed. Customers, knowing this, will sometimes attempt to escalate a conversation by asking to speak to a manager. This type of request generally occurs when frustrated customers feel that the current agent is not adequately addressing their problem.

**中文译文**  
个体生产率变化可能对组织工作流程具有更广泛的影响（Athey et al. 1994; Athey and Stern 1998; Garicano 2000）。在多数客服情境中，一线员工尝试解决客户问题，但当不确定如何继续时可以寻求主管帮助。客户了解这一点，有时会通过要求与经理交谈来尝试升级对话。这类请求通常发生在失望的客户认为当前客服专员未充分解决其问题时。

**English**  
In Figure X, Panel C, we consider the effect of AI assistance on the frequency of chat escalation. The outcome variable we focus on is the share of an agent’s chats in which a customer requests to speak to a manager or supervisor, aggregated to the year-month level. We focus on requests for escalation rather than actual escalations because we lack data on actual escalations and because requests are a better measure of customer confidence in an agent’s competence or authority.

**中文译文**  
图X的C面板考察人工智能辅助对对话升级频率的影响。我们关注的结果变量是员工所有对话中，客户请求与经理或主管交谈的比例，并汇总到年月层面。我们关注升级请求而非实际升级，是因为缺乏实际升级数据，也因为请求能够更好地衡量客户对员工能力或权限的信任程度。

**English**  
After the introduction of AI assistance, we see a gradual but substantial decline in requests for escalation. Relative to a baseline rate of approximately 6%, these coefficients suggest that AI assistance generates an almost 25% decline in customer requests to speak to a manager. In Online Appendix Figure A.XVII, Panels E and F, we consider how these patterns change depending on the skill and experience of the worker. Though these results are relatively noisy, our point estimates suggest that requests for escalation are disproportionately reduced for agents who were less skilled or less experienced at the time of AI adoption.

**中文译文**  
引入人工智能辅助后，我们观察到升级请求逐步但大幅减少。相对于约6%的基准比例，估计系数表明人工智能辅助使客户要求与经理交谈的请求减少近25%。在线附录图A.XVII的E、F面板考察这些模式如何随员工技能与经验变化。尽管估计结果较为嘈杂，点估计表明，在采用人工智能时技能较低或经验较少的员工，升级请求减少的幅度更大。

### VII.C. Attrition / 员工离职

**English**  
The adoption of generative AI tools can affect workers in various ways, including their productivity, the level of stress they experience, how customers perceive them, and their overall job satisfaction. Although we cannot directly observe all these factors, we can analyze turnover patterns as a broad measure of how workers respond to AI implementation.

**中文译文**  
采用生成式人工智能工具可以从多方面影响员工，包括生产率、压力水平、客户对他们的看法和总体工作满意度。尽管不能直接观察所有这些因素，我们仍可以分析离职模式，作为衡量员工如何应对人工智能实施的总体指标。

**English**  
We compare attrition rates between AI-assisted agents and untreated agents with equal tenure. We drop observations for treated agents before treatment because they do not experience attrition by construction (they must survive to be treated in the future), and control for location and time fixed effects.

**中文译文**  
我们比较任职时间相同、分别获得与未获得人工智能辅助的员工的离职率。由于按构造接受处理的员工在处理前不会发生离职（必须在职至未来接受处理时点），我们剔除其处理前的观测值，同时控制地点和时间固定效应。

**English**  
Consistent with our findings so far, Online Appendix Figure A.XVIII, Panel A shows that access to AI assistance is associated with the strongest reductions in attrition among newer agents, those with less than six months of experience. The magnitude of this coefficient, around 10 percentage points, translates into a 40% decrease relative to a baseline attrition rate in this group of 25%. In Panel B, we examine attrition by worker skill. We find a significant decrease in attrition for all skill groups, although without a clear gradient.

**中文译文**  
与目前研究发现一致，在线附录图A.XVIII的A面板表明，人工智能辅助权限与新员工（经验不足六个月）离职率降幅最大相关。约10个百分点的系数量级，相对于该群体25%的基准离职率，相当于下降40%。B面板按员工技能考察离职率，发现所有技能组的离职率均显著下降，但没有清晰的梯度。

**English**  
These results should be taken with more caution relative to our main results because attrition occurs once per worker, and therefore we are unable to include agent fixed effects. Our results may overstate the effect of AI access on attrition if, for example, the firm is more likely to give AI access to agents deemed more likely to stay.

**中文译文**  
与主要研究结果相比，对上述结果应更加谨慎地理解，因为每位员工只发生一次离职事件，因而无法纳入员工固定效应。例如，如果企业更可能向被认为将留任的员工提供人工智能权限，我们的结果就可能高估人工智能权限对离职率的影响。


## VIII. Conclusion / 结论

**English**  
Advances in AI technologies open up a broad set of economic possibilities. This article provides early empirical evidence on the effects of a generative AI tool in a real-world workplace. In our setting, we find that access to AI-generated recommendations increases overall worker productivity by 15%, with even larger effects for lower-skill and novice agents. These productivity gains in part reflect durable worker learning rather than rote reliance on AI suggestions. Furthermore, AI assistance appears to improve worker on-the-job experiences, such as by improving customer sentiment and confidence, and is associated with reductions in turnover.

**中文译文**  
人工智能技术的进步带来了广泛的经济可能性。本文提供了生成式AI工具在真实工作场所产生影响的早期实证证据。在我们的研究情境下，获得AI生成的建议使员工总体生产率提高15%，且对低技能和新手专员的影响更大。这些生产率提升在一定程度上反映了员工持久性的学习，而不只是机械依赖AI建议。此外，AI辅助似乎能够改善员工在岗工作体验，例如改善客户情绪和信心，并且与员工流动率的降低相关。

**English**  
Our analysis is subject to some caveats and raises many unanswered questions. First, we note again that our findings apply for a particular AI tool, used in a single firm, in a single occupation, and should not be generalized across all occupations and AI systems. For example, our setting has a relatively stable product and set of technical support questions. In areas where the product or environment is changing rapidly, the relative value of AI recommendations may be different. For instance, AI may be better able to synthesize changing best practices, or could impede learning by promoting outdated practices observed in historical training data. Indeed, recent work by Perry et al. (2023) and Otis et al. (2023) have found cases in which AI adoption has limited or even negative effects.

**中文译文**  
我们的分析存在一些需要注意的限制，也提出了许多尚未解决的问题。第一，再次强调，研究发现适用于单一企业、单一职业中所使用的一种特定AI工具，不应将其推广至所有职业和AI系统。例如，本文研究情境中的产品和技术支持问题相对稳定。在产品或环境快速变化的领域，AI建议的相对价值可能有所不同。例如，AI可能更善于综合不断变化的最佳实践，也可能由于推广历史训练数据中观察到的过时做法而阻碍学习。事实上，Perry等（2023）和Otis等（2023）的近期研究发现，某些情形下AI采用的影响有限，甚至为负。

**English**  
Second, we report partial equilibrium short- to medium-run effects of AI deployment. Although we do not have access to compensation data, the managers we spoke to believed that workers may have received higher performance pay as a result of AI assistance, since these bonuses were typically tied to targets related to AHT and RRs. They caution that potential gains in bonus pay may not be long-lived because it is common practice to adjust performance targets if too many agents were reaching the goals. As a result, workers may eventually be subject to a ratchet effect if AI assistance leads performance targets to be readjusted upward.

**中文译文**  
第二，本文报告的是部署AI所产生的短期至中期局部均衡效应。虽然我们无法获得薪酬数据，但受访管理者认为，由于员工奖金通常与平均处理时长（AHT）及问题解决率（RR）相关的目标挂钩，员工可能因AI辅助而获得更高的绩效薪酬。他们提醒说，奖金的潜在增加可能不会持续很久，因为当过多专员达到绩效目标时，通常会调整这些目标。因此，如果AI辅助导致绩效目标被向上调整，员工最终可能面临棘轮效应。

**English**  
More generally, we are not able to observe longer-run equilibrium responses. In principle, the increased productivity we observe could lead to either lower or higher demand for customer-service agents. If customer demand for assistance is inelastic, then the productivity gains we document will likely translate into less demand for human labor. A back-of-the-envelope calculation suggests the firm could field the same number of customersupport issues with 12% fewer worker-hours. Conversely, individuals may currently avoid contacting customer service because of the long wait times and low-quality service. AI assistance that improves this experience may boost consumer demand for product support, resulting in increased labor demand (Berg et al. 2018; Korinek 2022). In addition, the use of AI could create new jobs for customer-service agents, such as testing and training AI models (Autor et al. 2024). One manager we spoke with reports that high-skill workers in some contact centers are already being tasked with reviewing AI suggestions and providing better alternatives. Other work shows that even low levels of AI adoption can affect market equilibrium prices and quantities, highlighting the need for more work on the equilibrium effects of AI on the labor market (Raymond 2023).

**中文译文**  
更一般地说，我们无法观察长期均衡调整。原则上，我们观察到的生产率提升既可能降低，也可能提高对客服专员的需求。如果客户对辅助服务的需求缺乏弹性，则本文记录的生产率提升很可能转化为较低的人类劳动力需求。粗略计算表明，企业可以用减少12%的工时处理同等数量的客户支持问题。相反，目前有些人可能因为等待时间长和服务质量低而不愿联系客服。如果AI辅助改善这种体验，消费者对产品支持的需求可能增加，进而导致劳动力需求增加（Berg等，2018；Korinek，2022）。此外，使用AI可能为客服专员创造新工作岗位，例如测试和训练AI模型（Autor等，2024）。一位受访管理者报告称，一些联络中心的高技能员工已经被指派审查AI建议并提供更好的替代方案。其他研究表明，即使较低程度的AI采用也可能影响市场均衡价格和数量，凸显进一步研究AI对劳动力市场均衡影响的必要性（Raymond，2023）。

**English**  
Finally, our findings also raise questions about the nature of worker productivity. Traditionally, a support agent’s productivity refers to their ability to help the customers. Yet in a setting where customer-service conversations are fed into training data sets, a worker’s productivity also includes the AI training data they produce. Top performers, in particular, contribute many of the examples used to train the AI system we study. This increases their value to the firm. At the same time, our results suggest that access to AI suggestions may lead them to put less effort into coming up with new solutions. Going forward, compensation policies that provide incentives for people to contribute to model training could be important. Given the early stage of generative AI, these and other questions deserve further scrutiny.

**中文译文**  
最后，本文研究发现还提出了有关员工生产率本质的问题。传统上，客服专员的生产率是指其帮助客户的能力。然而，在将客户服务对话纳入训练数据集的情境中，员工的生产率也包括其所生成的AI训练数据。尤其是表现最好的员工，他们提供了许多用于训练本文所研究AI系统的示例。这提高了他们对企业的价值。与此同时，研究结果表明，获得AI建议可能使他们减少在提出新解决方案方面投入的努力。展望未来，鼓励人们为模型训练作出贡献的薪酬政策可能十分重要。鉴于生成式AI仍处于早期发展阶段，这些以及其他问题均值得进一步研究。

---

**版本说明：** 期刊正文各章节和独立在线附录初译已整合，全文须终审。
