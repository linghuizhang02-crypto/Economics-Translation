# Attention Utility — Supplementary Appendix / 注意力效用：补充附录

[返回首页](README.md) · [正文](02-Attention-Utility.md)

原文来源：Quispe-Torreblanca et al., REStud (2026). [DOI](https://doi.org/10.1093/restud/rdaf028)。文章许可 CC BY 4.0；附录发布前须核对单独的权利声明。

本附录保留原图表、回归数值、原始英文图表注释及中文图表注释，常见图内标签和变量名另有中英对照。实验图内文字以原图为英语对应材料。译文为 AI 辅助初译。

## 图表统一术语 / Figure and table labels

| English | 中文 |
|---|---|
| Login; N Logins; Probability of Login | 登录；登录次数；登录概率 |
| Login Frequency; Trading Frequency | 登录频率；交易频率 |
| Days following stock purchase | 股票买入后天数 |
| Gain; Loss | 盈利；亏损 |
| Top-Up Buy; New Buy | 加仓；新买入 |
| Single-/Multiple-Stock Portfolio | 单只股票/多只股票组合 |
| Most Recent Stock; Second Most Recent Stock | 最近买入股票；倒数第二只买入股票 |
| Highest Value Stock; Remaining Stocks (Remaing Stocks) | 持仓价值最高股票；其余股票 |
| %Δ+ = 1; %Δ+; %Δ−; %Δ | 收益为正的虚拟变量；正收益；负收益；收益百分比变化 |
| FTSE100; S&P500 | 富时100指数；标普500指数 |
| Constant; Observations; R² | 常数项；观察值数；决定系数 |
| Customer Controls; Account Controls | 客户控制变量；账户控制变量 |
| Account FE; Stock FE; Day FE | 账户、股票、日期固定效应 |
| Wald test on equality of coefficients; χ²; p | 系数相等的Wald检验；卡方统计量；p值 |
| Female = 1; Number of Stocks (10 Stocks) | 女性虚拟变量；股票数量（以10只为单位） |
| Log Portfolio Value (£1000) | 投资组合价值的对数（千英镑） |
| Target Stock; Sell/Buy Other Stock | 目标股票；卖出/买入其他股票 |
| A Login = 1; Sell Stock = 1 | 当日登录虚拟变量；卖出股票虚拟变量 |
| Logit Coefficients; Marginal Effects | Logit回归系数；边际效应 |
| AIC; Log.Lik. | 赤池信息准则；对数似然 |
| All Investors; Low/High Ostrich Type Investors | 全部投资者；低/高鸵鸟倾向投资者 |
| Including Participants Failing Verification Checks | 包含未通过核验的参与者 |
| Replacing Actual Stock Gains with Perceived Stock Gains | 用感知盈利代替实际盈利 |
| Effects of Absolute Gains; Effects of Gains Relative to FTSE100/S&P500 | 绝对盈利效应；相对富时100/标普500指数盈利效应 |
| Gain = 1; Perceived Gain = 1 | 盈利虚拟变量；感知盈利虚拟变量 |
| Gain Relative to FTSE100/S&P500 = 1 | 相对于富时100/标普500指数盈利的虚拟变量 |
| Perceived Gain Relative to FTSE100/S&P500 = 1 | 感知相对于富时100/标普500指数盈利的虚拟变量 |
| £2 Treatment = 1; Information Treatment = 1 | 2英镑处理组虚拟变量；信息处理组虚拟变量 |
| Gender (Ref: Male); Female; Other/Unreported | 性别（参照男性）；女性；其他/未报告 |
| Ethnicity (Ref: White); Asian; Black; Mixed | 族裔（参照白人）；亚裔；黑人；混合族裔 |
| Education (Ref: Secondary school); A-levels; University; Post-graduate degree; Unreported | 教育（参照中学）；A-level课程；大学；研究生学位；未报告 |
| Percentage Change in Value; Past 6 months | 价值百分比变化；过去六个月 |
| Standard errors clustered by account in parentheses | 括号内为账户层面聚类标准误 |


统计显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01（以图表原文为准）。主要系数、标准误、样本量等数字严格保留于原始图表中。

### Figure A1: Frequency of Logins vs. Frequency of Trades / 登录频率与交易频率

原PDF第 1 页（附录页码 1）。

![登录频率与交易频率](assets/appendices/att-appendix-p01.png)

**English notes**

Panel A shows shows a binned scatter plot (100 bins) of the account-level average distance between days with a login (y-axis) and the account-level average distance between days with a trade (x-axis). Panels B and C show histograms of the x- and y-axis variables. In Panels B and C the baseline sample is further restricted to the bottom 95% of observations.

**中文图注／表注**

 A面板展示100个分箱的散点图，纵轴为账户登录日期之间的平均间隔，横轴为账户交易日期之间的平均间隔。B、C面板展示横纵轴变量的直方图。在B、C面板中，进一步将基准样本限制为较低95%的观测值。

### Figure A2: Logins Around Buy-Days / 买入日前后的登录

原PDF第 2 页（附录页码 2）。

![买入日前后的登录](assets/appendices/att-appendix-p02.png)

**English notes**

Figure shows the probability of logging in the seven days before and after a buy transaction, conditional on no transaction the week before and after. Weekends are excluded. The figures includes 7,346,925 account × days.

**中文图注／表注**

本图展示一笔买入交易前后七天的登录概率，条件为交易前后一周没有其他交易；排除周末。图中包括7,346,925个账户×日期观察值。

### Figure A3: Daily Stock Returns and Logins for Top-Up Buys / 加仓买入的每日股票收益与登录

原PDF第 3 页（附录页码 3）。

![加仓买入的每日股票收益与登录](assets/appendices/att-appendix-p03.png)

**English notes**

The panels shows the probability of login during the 5 business days following the purchase of an stock, excluding bank holidays, by the daily return of that stock. The probability is displayed for the cases in which the trader (A) has only one stock in his portfolio and increases his position in that stock (21,956 weeks from 10,845 accounts), (B) has one or more stocks in his portfolio and increases his position in one of these stocks (115,325 weeks from 39,763 accounts), and (C) has a portfolio of stocks and buys a new stock (91,422 weeks from 45,588 accounts). In all weeks, no other transaction has taken place. Lines span 95% confidence intervals.

**中文图注／表注**

各面板按股票日收益展示买入后五个工作日（不包括银行假日）的登录概率。展示三种情形：A，交易者仅持有一只股票并增加该股票仓位（10,845个账户的21,956周）；B，持有一只或多只股票并增加其中一只的仓位（39,763个账户的115,325周）；C，持有股票组合并买入新股票（45,588个账户的91,422周）。所有这些周均未发生其他交易，线段表示95%置信区间。

### Figure A4: Returns Since Purchase and Logins for Top-Up Buys / 加仓买入的自买入以来收益与登录

原PDF第 4 页（附录页码 4）。

![加仓买入的自买入以来收益与登录](assets/appendices/att-appendix-p04.png)

**English notes**

The panels shows the probability of login during the 5 business days following the purchase of an stock, excluding bank holidays, by return of the stock since the purchase day. The probability is displayed for the cases in which the trader (A) has only one stock in his portfolio and increases his position in that stock (21,956 weeks from 10,845 accounts), (B) has one or more stocks in his portfolio and increases his position in one of these stocks (115,325 weeks from 39,763 accounts), and (C) has a portfolio of stocks and buys a new stock (91,422 weeks from 45,588 accounts). In all weeks, no other transaction has taken place. Lines span 95% confidence intervals.

**中文图注／表注**

各面板按股票自买入日以来的收益展示买入后五个工作日（不包括银行假日）的登录概率。展示三种情形：A，交易者仅持有一只股票并增加该股票仓位（10,845个账户的21,956周）；B，持有一只或多只股票并增加其中一只的仓位（39,763个账户的115,325周）；C，持有股票组合并买入新股票（45,588个账户的91,422周）。所有这些周均未发生其他交易，线段表示95%置信区间。

### Figure A5: Daily Stock Returns and Logins for Top-Up Buys Over 20 Days / 20日内加仓买入的每日股票收益与登录

原PDF第 5 页（附录页码 5）。

![20日内加仓买入的每日股票收益与登录](assets/appendices/att-appendix-p05.png)

**English notes**

The panels shows the probability of login during the 20 business days following the purchase of an stock, excluding bank holidays, by the daily return of that stock. The probability is displayed for the cases in which the trader (A) has only one stock in his portfolio and increases his position in that stock (15,823 months from 9,266 accounts), (B) has a portfolio of stocks and buys a new stock (60,665 months from 30,324 accounts), and (C) has one or more stocks in his portfolio and increases his position in one of these stocks (51,192 months from 33,809 accounts). In all months, no other transaction has taken place. Lines span 95% confidence intervals.

**中文图注／表注**

各面板按股票日收益展示买入后20个工作日（不包括银行假日）的登录概率。展示三种情形：A，交易者仅持有一只股票并增加该股票仓位（9,266个账户的15,823个月）；B，持有股票组合并买入新股票（30,324个账户的60,665个月）；C，持有一只或多只股票并增加其中一只的仓位（33,809个账户的51,192个月）。所有这些月份均未发生其他交易，线段表示95%置信区间。

### Figure A6: Returns Since Purchase and Logins for Top-Up Buys Over 20 Days / 20日内加仓买入的自买入以来收益与登录

原PDF第 6 页（附录页码 6）。

![20日内加仓买入的自买入以来收益与登录](assets/appendices/att-appendix-p06.png)

**English notes**

The panels shows the probability of login during the 20 business days following the purchase of an stock, excluding bank holidays, by the return of the stock since the purchase day. The probability is displayed for the cases in which the trader (A) has only one stock in his portfolio and increases his position in that stock (15,823 months from 9,266 accounts), (B) has a portfolio of stocks and buys a new stock (60,665 months from 30,324 accounts), and (C) has one or more stocks in his portfolio and increases his position in one of these stocks (51,192 months from 33,809 accounts). In all months, no other transaction has taken place. Lines span 95% confidence intervals.

**中文图注／表注**

各面板按股票自买入日以来的收益展示买入后20个工作日（不包括银行假日）的登录概率。展示三种情形：A，交易者仅持有一只股票并增加该股票仓位（9,266个账户的15,823个月）；B，持有股票组合并买入新股票（30,324个账户的60,665个月）；C，持有一只或多只股票并增加其中一只的仓位（33,809个账户的51,192个月）。所有这些月份均未发生其他交易，线段表示95%置信区间。

### Figure A7: Returns Since Purchase and Logins / 自买入以来收益与登录

原PDF第 7 页（附录页码 7）。

![自买入以来收益与登录](assets/appendices/att-appendix-p07.png)

**English notes**

Figure illustrates the relationship between returns on a recently purchased stock, and the probability of an account login, over the following five market open days after the purchase day. Panel A shows the probability of a login on each of the five market open days following the purchase of a stock, by the return since purchase of that stock. Panel B pools together account × day observations from the sample in Panel A and shows the probability of a login against stock return since purchase. The sample is restricted to five-day periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following five days This sample restriction provides 243,386 five-day periods from 69,100 accounts. In all weeks, no other transaction has taken place. Lines span 95% confidence intervals.

**中文图注／表注**

本图展示最近买入股票的收益与买入后五个开市日账户登录概率之间的关系。A面板按自买入以来的股票收益展示各开市日登录概率。B面板合并A面板中账户×日期观察值，展示登录概率与自买入以来收益的关系。样本限于买入新股票（第0日）或加仓现有股票后五日内无其他交易的期间，共69,100个账户的243,386个五日期间。所有这些周均无其他交易。线段表示95%置信区间。

### Figure A8: Example of Email Sent to Participants - Baseline Experiment / 发送给参与者的电子邮件示例：基准实验

原PDF第 8 页（附录页码 8）。

![发送给参与者的电子邮件示例：基准实验](assets/appendices/att-appendix-p08.png)

**English notes**

The figure shows an example of the email sent to participants. Participants were shown the performance of their stocks with respect to the FTSE100 and invited to participate in a second survey in exchange for a reward of £1.

**中文图注／表注**

本图展示发给参与者的电子邮件示例。向参与者展示其股票相对于富时100指数的表现，并邀请其参加第二项调查以换取1英镑报酬。

**图中英文材料的中文翻译**

**股票表现。** 您好！这封邮件讨论您在几天前收到的简短Qualtrics调查中指出的那只股票（您已持有至少六个月、价值最高的个股）。在过去六个月，该股票价格低于初始价格，且表现逊于富时100指数。第六个月的当前价格为45.595英镑。下图用价格百分比变化展示您的股票表现，与富时100指数值的百分比变化相比较。全部数值反映相对于六个月前初始价格的变化。感谢您查看关于您最大股票持仓表现的信息。我们希望询问有关该股票及您更广泛投资行为的额外问题。如果愿意再完成一份简短调查（您几天前回答的Prolific研究将增加1英镑奖金），请点击原图链接。如果在完成调查时有任何疑问或顾虑，请联系图中研究者。

### Figure A9: Example of Email Sent to Participants in Additional Incentive Experiment (£1 Treatment) / 额外激励实验发送给参与者的电子邮件示例（1英镑处理组）

原PDF第 9 页（附录页码 9）。

![额外激励实验发送给参与者的电子邮件示例（1英镑处理组）](assets/appendices/att-appendix-p09.png)

**English notes**

The figure shows an example of the email sent to participants. Participants were shown the performance of their stocks with respect to the FTSE100 and invited to participate in a second survey in exchange for a reward of £1.

**中文图注／表注**

本图展示发给参与者的电子邮件示例。向参与者展示其股票相对于富时100指数的表现，并邀请其参加第二项调查以换取1英镑报酬。

**图中英文材料的中文翻译**

**股票表现。** 您好！这封邮件讨论您在几天前收到的简短Qualtrics调查中指出的那只股票（已持有至少六个月、价值最高的个股）。您的股票在六个月内高于初始价格，并且跑赢富时100指数。第六个月的当前价格为252便士（GBX252）。下图按价格百分比变化展示股票表现，并与富时100指数值的百分比变化比较。所有数值均相对于六个月前的原始价格。感谢您查看最大股票持仓表现的信息。我们希望再了解有关您股票及投资行为的一般问题。为表达感谢，我们很高兴为您付出的时间和提供的见解提供1英镑额外报酬，直接计入您几天前参与的Prolific研究。如感兴趣，请点击原图所示链接。完成调查如有疑问或顾虑，请联系图中研究者。感谢参与。

### Figure A10: Example of Email Sent to Participants in Information Treatment / 信息处理组发送给参与者的电子邮件示例

原PDF第 10 页（附录页码 10）。

![信息处理组发送给参与者的电子邮件示例](assets/appendices/att-appendix-p10.png)

**English notes**

The figure shows an example of the email sent to participants. Participants were shown the performance of their stocks with respect to the FTSE100, but with the y-axis values redacted. These were shown on the last screen of the second survey, illustrated in Figure A11.

**中文图注／表注**

本图展示发给参与者的电子邮件示例。向参与者展示其股票相对于富时100指数的表现，但隐去纵轴数值。上述数值将在第二项调查的最后界面显示，见图A11。

**图中英文材料的中文翻译**

**股票表现。** 您好！这封邮件讨论您几周前收到的简短Qualtrics调查中指定的股票（您持有至少六个月、价值最高的个股）。过去六个月股票价格超过初始价格，并跑赢标普500指数。下图按价格百分比变化展示股票表现，并与标普500指数值的百分比变化比较。所有数值均以六个月前的初始价格为基础，但此次暂不列出确切百分比变化。感谢您查看最大股票持仓表现的信息。我们希望再了解有关股票及更一般的投资行为。为感谢您宝贵的时间及见解，我们很高兴提供1英镑额外报酬，该奖金直接计入您几周前参与的Prolific研究。参加后续调查，您还将获得股票具体价格及百分比变化的信息。如果感兴趣，请点击原图链接。如有任何疑问或顾虑，请联系图中研究者。感谢参与。〔译者注：截图中的指数为标普500；原图注称富时100，保留原文。〕

### Figure A11: Example of Last Screen of the Second Survey in the Information Treatment / 信息处理组第二项调查最后界面示例

原PDF第 11 页（附录页码 11）。

![信息处理组第二项调查最后界面示例](assets/appendices/att-appendix-p11.png)

**English notes**

The figure illustrates an example from one of the final screens in the second survey of the information treatment experiment. In this experiment, participants were first presented with general questions about their trading behaviour. It was only after these questions that they encountered the plot indicating the percentage gain/loss with a labeled y-axis. Subsequent to viewing this plot, participants indicated whether their stocks increased or decreased in value, answers that enable us to check their understanding of the graph.

**中文图注／表注**

本图展示信息处理实验第二项调查最后几个界面之一。实验中首先向参与者提出关于交易行为的一般性问题，之后才提供标有纵轴的盈亏百分比图。看图后，参与者指出股票价值上涨还是下跌，作者借助回答检查受试者是否理解图表。

**图中英文材料的中文翻译**

**股票表现。** 最后，我们希望提供一些关于您几周前在简短Qualtrics调查中指定股票的信息，它指您持有至少六个月、价值最高的个股。六个月内，该股票价格超过原始价格，并跑赢标普500指数。第六个月当前价格为250.22美元。下图用价格百分比变化展示股票表现，并与标普500指数值的百分比变化比较。所有数值均反映相对于六个月前初始价格的变化。请点击右下方箭头进入调查最后部分。

### Table A1: Logins and Returns Since Previous Day (Frequency of Logins) / 登录与相对于前一日的收益（登录次数）

原PDF第 12 页（附录页码 12）。

![登录与相对于前一日的收益（登录次数）](assets/appendices/att-appendix-p12.png)

**English notes**

Table reports ordinary least squares regression estimates. The dependent variable is the count of logins on a given day. The sample is restricted to five-day periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following five days. This sample restriction provides 69,100 accounts. Each five-day period provides five account × day observations for the regression sample. Regressions exclude account × day outliers in returns, returns below or above percentiles 1 and 99. Columns 5 and 6 are conditional on having a portfolio with at least 2 stocks. Standard errors clustered by account in parentheses. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告OLS回归估计，因变量为给定日期的登录次数。样本限定为投资者买入新股票（第0日）或加仓已有股票后五日内无其他交易的期间，共69,100个账户。每个五日期间贡献五个账户×日期观测值。排除收益低于第1百分位或高于第99百分位的账户×日期异常值。第5、6列限制投资组合至少包含两只股票，括号内为账户层面聚类标准误。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A2: Regression Estimates: Logins and Returns Since Purchase / 回归估计：登录与自买入以来收益

原PDF第 13 页（附录页码 13）。

![回归估计：登录与自买入以来收益](assets/appendices/att-appendix-p13.png)

**English notes**

Table reports ordinary least squares regression estimates. The dependent variable is a dummy variable indicating whether the account made a login on a given day. The sample is restricted to fiveday periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following five days. This sample restriction provides 69,100 accounts. Each five-day period provides five account × day observations for the regression sample. Regressions exclude account × day outliers in returns, returns below or above percentiles 1 and 99. Columns 5 and 6 are conditional on having a portfolio with at least 2 stocks. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告OLS回归估计，因变量为账户给定日期是否登录的虚拟变量；样本限制为买入新股票（第0日）或加仓已有股票后五日内无其他交易的期间，共69,100个账户，每个五日期间贡献五个账户×日期观测值。剔除收益低于第1或高于第99百分位的账户×日期异常值。第5、6列限制组合至少包含两只股票。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A3: Logins and Returns Since Previous Day Slopes Specification (Frequency of Logins) / 登录与相对于前一日的收益：斜率设定（登录次数）

原PDF第 14 页（附录页码 14）。

![登录与相对于前一日的收益：斜率设定（登录次数）](assets/appendices/att-appendix-p14.png)

**English notes**

Table reports ordinary least squares regression estimates. The dependent variable is the count of logins on a given day. The sample is restricted to five-day periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following five days. Each five-day period provides five account × day observations for the regression sample. Sample is further conditional on having a portfolio with at least 2 stocks. Standard errors clustered by account in parentheses. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告OLS回归估计，因变量为给定日期登录次数。样本限制为买入新股票（第0日）或加仓已有股票后五日内无其他交易的期间，每个五日期间贡献五个账户×日期观察值。进一步限制组合至少持有两只股票，括号内为账户层面聚类标准误。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A4: Logins and Returns Since Purchase for Account Sub-Samples / 账户子样本的登录与自买入以来收益

原PDF第 15 页（附录页码 15）。

![账户子样本的登录与自买入以来收益](assets/appendices/att-appendix-p15.png)

**English notes**

Table reports ordinary least squares regression estimates. The dependent variable is a dummy variable indicating whether the account made a login on a given day. The sample is restricted to five-day periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following five days. Each five-day period provides five account × day observations for the regression sample. Sample split into mutually exclusive sub-samples in Columns 1 - 3. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告OLS回归估计，因变量为账户给定日期是否登录的虚拟变量。样本限定为买入新股票（第0日）或加仓已有股票后五日无其他交易的期间，每个五日期间贡献五个账户×日期观察值。第1至3列为互斥子样本。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A5: Logins and Returns Since Previous Day, Recent vs Earlier Stocks / 登录与相对于前一日的收益：最近与较早买入的股票

原PDF第 16 页（附录页码 16）。

![登录与相对于前一日的收益：最近与较早买入的股票](assets/appendices/att-appendix-p16.png)

**English notes**

Table reports ordinary least squares regression estimates. The dependent variable is a dummy variable indicating whether the account made a login on a given day. The sample is restricted to The sample is restricted to portfolios with at least three stocks. The sample includes four weeks, four five-day periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following twenty days. Each five-day period provides five account × day observations for the regression sample. Outliers above or below the 99 and 1 percentiles of returns (both, since purchase and since the previous day) for the most recent stocks and remaining stocks are excluded. Standard errors clustered by account in parentheses. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告OLS回归估计，因变量为给定日期账户是否登录的虚拟变量。样本限于至少三只股票的组合，包含投资者买入新股票（第0日）或加仓已有股票后20日不进行其他交易的四周（四个五日期间）。每个五日期间贡献五个账户×日期观察值。剔除最近买入股票及其他股票自买入以来和相对于前一日的收益低于第1或高于第99百分位的异常值，括号内为账户层面聚类标准误。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A6: Logins and Returns Since Previous Day Over Four Weeks - Controlling for the Performance of the Most Valuable Stock in the Portfolio / 四周内登录与相对于前一日的收益：控制组合中持仓价值最高股票的表现

原PDF第 17 页（附录页码 17）。

![四周内登录与相对于前一日的收益：控制组合中持仓价值最高股票的表现](assets/appendices/att-appendix-p17.png)

**English notes**

Table reports ordinary least squares regression estimates. The dependent variable is a dummy variable indicating whether the account made a login on a given day. The sample is restricted to portfolios with at least two stocks. The sample includes four weeks, four five-day periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following twenty days. Each five-day period provides five account × day observations for the regression sample. Outliers above or below the 99 and 1 percentiles of returns (both, since purchase and since the previous day) for the most recent stocks and remaining stocks are excluded. Standard errors clustered by account in parentheses. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告OLS回归估计，因变量为给定日期是否登录的虚拟变量。样本限制为至少两只股票的组合，包含买入新股票（第0日）或加仓已有股票后20日内无其他交易的四周（四个五日期间）。每个五日期间贡献五个账户×日期观察值。剔除最近买入股票及其余股票的自买入以来及相对于前一日收益低于第1或高于第99百分位的异常值，括号内为账户层面聚类标准误。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A7: Regression Estimates Interaction Terms, Returns Since Purchase / 回归估计：交互项，自买入以来收益

原PDF第 18 页（附录页码 18）。

![回归估计：交互项，自买入以来收益](assets/appendices/att-appendix-p18.png)

**English notes**

The table tests whether the main results presented in Table A2, that stocks in gain induce excess logins compared with those in loss, vary by investor characteristics and account characteristics: gender (Column 1), the number of stocks held (Column 2), and the portfolio value (Column 3). ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表检验表A2中的主要结果，即相对于亏损股票，盈利股票引起额外登录的现象是否随投资者及账户特征变化：性别（第1列）、持有股票数量（第2列）、投资组合价值（第3列）。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A8: Logins and Spillovers: Trades of Other Stocks and Returns Since Previous Day / 登录与溢出效应：其他股票交易及相对于前一日的收益

原PDF第 19 页（附录页码 19）。

![登录与溢出效应：其他股票交易及相对于前一日的收益](assets/appendices/att-appendix-p19.png)

**English notes**

The table displays the effect of a gain in a target stock on the trading activity of other stocks in the days after the target stock is purchased. The target stock is defined as the first stock purchased in the month. Target stocks exclude those purchased on days when the investor traded multiple stocks. The sample includes the 30 days subsequent to the purchase of the target stocks, excluding weekends, during which transactions in other stocks may or may not have occurred. Outliers above or below the 99 and 1 percentile of returns are excluded. Standard errors clustered by account in parentheses. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表展示目标股票盈利对买入后数日其他股票交易活动的影响。目标股票定义为当月首次买入的股票，不包括投资者当日交易多只股票时买入的股票。样本涵盖目标股票买入后30天（不含周末），其间其他股票可能发生或不发生交易。排除收益低于第1或高于第99百分位的异常值，括号内为账户层面聚类标准误。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A9: Logistic Regression Estimates and Marginal Effects / Logistic回归估计及边际效应

原PDF第 20 页（附录页码 20）。

![Logistic回归估计及边际效应](assets/appendices/att-appendix-p20.png)

**English notes**

Table reports logit coefficients and average marginal effects at the mean of the covariates. The dependent variable is a dummy variable indicating whether the account made a login on a given day. The sample is restricted to five-day periods following the day on which the investor buys new stock (day zero), either through the purchase of a new stock or top-up of an existing stock, and makes no other trades over the following five days. Each five-day period provides five account × day observations for the regression sample. Sample is further conditional on having a portfolio with at least 2 stocks. Standard errors clustered by account in parentheses. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告Logit系数及协变量均值处的边际效应（按原文表注）。因变量为账户给定日期是否登录的虚拟变量。样本限于买入新股票（第0日）或加仓已有股票后五日无其他交易的期间，每个五日期间贡献五个账户×日期观察值。进一步限制组合至少包含两只股票，括号内为账户层面聚类标准误。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A10: Logistic Regression Estimates and Marginal Effects for Sequential Market Closure Days / 连续市场休市日的Logistic回归估计及边际效应

原PDF第 21 页（附录页码 21）。

![连续市场休市日的Logistic回归估计及边际效应](assets/appendices/att-appendix-p21.png)

**English notes**

The table presents logit coefficients and average marginal effects at the mean of the covariates for market closure days. The analysis focuses on the day immediately following the first login in each sequence of consecutive market closure days. Column 1 assesses whether the account logged in the day after the initial login (𝑡 + 2), such as a Sunday login following Saturday. Column 2 considers the number of logins on this subsequent day. The sample includes market closure days within the month after an investor purchases or tops up a stock, excluding days when the investor trades on the first market-open day following the closures.∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表报告休市日的Logit系数及协变量均值处的边际效应。分析聚焦每段连续休市日首次登录后的次日。第1列考察账户初次登录的次日（t+2）是否登录，例如星期六登录后的星期日登录；第2列考察该次日的登录次数。样本包含投资者买入或加仓股票后一个月内的休市日，排除休市后首个开市日进行交易的情形。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A11: Logins and the Disposition Effect / 登录与处置效应

原PDF第 22 页（附录页码 22）。

![登录与处置效应](assets/appendices/att-appendix-p22.png)

**English notes**

The table shows the effect of a gain since purchase in a target stock on the likelihood of its sale, known as the disposition effect. The target stock is defined as the first stock purchased in the month. Target stocks exclude those stocks purchased in days in which the investor traded multiple stocks. The sample includes the 30 days subsequent to the purchase of the target stocks. Outliers above or below the 99 and 1 percentile of returns are excluded. Panel A includes data from all investors. Panels B and C categorize the sample into investors with high and low ostrich tendencies. This categorization is achieved by calculating individual ostrich effect estimates, considering only those who have logged into their accounts at least ten times. Standard errors clustered by account in parentheses. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01.

**中文图注／表注**

本表展示目标股票自买入以来的盈利对其卖出可能性的影响，即处置效应。目标股票定义为当月首次买入的股票，排除投资者当日交易多只股票时买入的股票。样本涵盖目标股票买入后30日，排除收益低于第1或高于第99百分位的异常值。A面板包含全部投资者的数据；B、C面板将样本划分为高、低鸵鸟倾向投资者。这一分类通过计算个体鸵鸟效应估计值得到，仅考虑至少登录10次的投资者。括号内为账户层面聚类标准误。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A12: Robustness Checks: Effect of Gains on Participation on Survey 2 - Baseline Experiment / 稳健性检验：盈利对调查2参与的影响——基准实验

原PDF第 23 页（附录页码 23）。

![稳健性检验：盈利对调查2参与的影响——基准实验](assets/appendices/att-appendix-p23.png)

**English notes**

The table displays ordinary least-squares regression estimates for the effect of stock gains on participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 1 and 2 include participants who did not pass the checks verifying their understanding of the plots that display the performance of their stocks (e.g., those reporting that the performance increased when, in fact, it decreased). Columns 3 and 4 replace the gain dummies with the perceived gains for all participants who responded to Survey 2. Participants who reported not remembering their performance were excluded from the analysis. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参加调查2影响的OLS回归估计。因变量为参与者是否回答调查2的虚拟变量，回答时为1。第1、2列包含未通过股票表现图理解检查的参与者（例如实际下跌却报告上涨）。第3、4列以所有回答调查2的参与者感知的盈利替换盈利虚拟变量。不记得股票表现者被排除。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A13: Effect of Gains on Participation on Survey 2 - Additional Incentive Experiment (Sample of Link Openers for Survey 2 Invitation) / 盈利对调查2参与的影响——额外激励实验（打开调查2邀请链接的样本）

原PDF第 24 页（附录页码 24）。

![盈利对调查2参与的影响——额外激励实验（打开调查2邀请链接的样本）](assets/appendices/att-appendix-p24.png)

**English notes**

The table displays ordinary least squares regression estimates for the effect of stock gains on the participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 2 and 4 add demographic controls. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参与调查2影响的OLS回归估计。因变量为是否回答调查2的虚拟变量，回答时为1。第2、4列加入人口统计控制变量。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A14: Robustness Checks: Effect of Gains on Participation on Survey 2 - Additional Incentive Experiment / 稳健性检验：盈利对调查2参与的影响——额外激励实验

原PDF第 25 页（附录页码 25）。

![稳健性检验：盈利对调查2参与的影响——额外激励实验](assets/appendices/att-appendix-p25.png)

**English notes**

The table displays ordinary least-squares regression estimates for the effect of stock gains on participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 1 and 2 include participants who did not pass the checks verifying their understanding of the plots that display the performance of their stocks (e.g., those reporting that the performance increased when, in fact, it decreased). Columns 3 and 4 replace the gain dummies with the perceived gains for all participants who responded to Survey 2. Participants who reported not remembering their performance were excluded from the analysis. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参加调查2影响的OLS估计。因变量为是否回答调查2的虚拟变量，回答时为1。第1、2列包含未通过股票表现图理解检查的参与者（例如实际下跌却报告上涨）。第3、4列以所有回答调查2的参与者感知的盈利替换盈利虚拟变量。不记得股票表现者被排除。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A15: Robustness Checks: Effect of Gains on Participation on Survey 2 - Additional Incentive Experiment (Sample of Link Openers for Survey 2 Invitation) / 稳健性检验：盈利对调查2参与的影响——额外激励实验（打开调查2邀请链接的样本）

原PDF第 26 页（附录页码 26）。

![稳健性检验：盈利对调查2参与的影响——额外激励实验（打开调查2邀请链接的样本）](assets/appendices/att-appendix-p26.png)

**English notes**

The table displays ordinary least-squares regression estimates for the effect of stock gains on participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 1 and 2 include participants who did not pass the checks verifying their understanding of the plots that display the performance of their stocks (e.g., those reporting that the performance increased when, in fact, it decreased). Columns 3 and 4 replace the gain dummies with the perceived gains for all participants who responded to Survey 2. Participants who reported not remembering their performance were excluded from the analysis. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参加调查2影响的OLS估计。因变量为是否回答调查2的虚拟变量，回答时为1。第1、2列包含未通过股票表现图理解检查的参与者（例如实际下跌却报告上涨）。第3、4列以所有回答调查2的参与者感知的盈利替换盈利虚拟变量。不记得股票表现者被排除。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A16: Effect of Gains on Participation on Survey 2 - Information Experiment (Sample of Link Openers for Survey 2 Invitation) / 盈利对调查2参与的影响——信息实验（打开调查2邀请链接的样本）

原PDF第 27 页（附录页码 27）。

![盈利对调查2参与的影响——信息实验（打开调查2邀请链接的样本）](assets/appendices/att-appendix-p27.png)

**English notes**

The table displays ordinary least squares regression estimates for the effect of stock gains on the participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 2 and 4 add demographic controls. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参与调查2影响的OLS回归估计。因变量为是否回答调查2的虚拟变量，回答时为1。第2、4列加入人口统计控制变量。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A17: Effect of Gains and Treatment Interaction on Survey 2 Participation - Information Experiment (Sample of Link Openers for Survey 2 Invitation) / 盈利及处理交互项对调查2参与的影响——信息实验（打开调查2邀请链接的样本）

原PDF第 28 页（附录页码 28）。

![盈利及处理交互项对调查2参与的影响——信息实验（打开调查2邀请链接的样本）](assets/appendices/att-appendix-p28.png)

**English notes**

The table displays ordinary least squares regression estimates for the effect of stock gains on the participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 2 and 4 add demographic controls. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参与调查2影响的OLS回归估计。因变量为是否回答调查2的虚拟变量，回答时为1。第2、4列加入人口统计控制变量。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A18: Robustness Checks: Effect of Gains on Survey 2 Participation - Information Experiment / 稳健性检验：盈利对调查2参与的影响——信息实验

原PDF第 29 页（附录页码 29）。

![稳健性检验：盈利对调查2参与的影响——信息实验](assets/appendices/att-appendix-p29.png)

**English notes**

The table displays ordinary least-squares regression estimates for the effect of stock gains on participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 1 and 2 include participants who did not pass the checks verifying their understanding of the plots that display the performance of their stocks (e.g., those reporting that the performance increased when, in fact, it decreased). Columns 3 and 4 replace the gain dummies with the perceived gains for all participants who responded to Survey 2. Participants who reported not remembering their performance were excluded from the analysis. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参加调查2影响的OLS估计。因变量为参与者是否回答调查2的虚拟变量，回答时为1。第1、2列包含未通过股票表现图理解检查的参与者（例如实际下跌却报告上涨）。第3、4列以所有回答调查2的参与者感知的盈利替换盈利虚拟变量。不记得股票表现者被排除。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。

### Table A19: Robustness Checks: Effect of Gains on Survey 2 Participation - Information Experiment (Sample of Link Openers for Survey 2 Invitation) / 稳健性检验：盈利对调查2参与的影响——信息实验（打开调查2邀请链接的样本）

原PDF第 30 页（附录页码 30）。

![稳健性检验：盈利对调查2参与的影响——信息实验（打开调查2邀请链接的样本）](assets/appendices/att-appendix-p30.png)

**English notes**

The table displays ordinary least-squares regression estimates for the effect of stock gains on participation in Survey 2. The dependent variable is a dummy that takes the value of 1 if the participant replied to Survey 2. Columns 1 and 2 include participants who did not pass the checks verifying their understanding of the plots that display the performance of their stocks (e.g., those reporting that the performance increased when, in fact, it decreased). Columns 3 and 4 replace the gain dummies with the perceived gains for all participants who responded to Survey 2. Participants who reported not remembering their performance were excluded from the analysis. ∗p<0.1; ∗∗p<0.05; ∗∗∗p<0.01

**中文图注／表注**

本表报告股票盈利对参加调查2影响的OLS估计。因变量为参与者是否回答调查2的虚拟变量，回答时为1。第1、2列包含未通过股票表现图理解检查的参与者（例如实际下跌却报告上涨）。第3、4列以所有回答调查2的参与者感知的盈利替换盈利虚拟变量。不记得股票表现者被排除。

显著性标记：* p < 0.10；** p < 0.05；*** p < 0.01。
