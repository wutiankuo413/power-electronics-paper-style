# 电力电子论文中英搭配与改写

表中“原写法”包括脱敏改写和自拟反例，不是聊天或文献逐字引用。候选表达只在保留原意时采用。数字与编号只示范格式。用中文意图或英文中心词搜索即可，先核对最后一列。一个说法可以在某处不合适，在别处完全正确。

| 位置 | 中文意图 | 原写法或易误用形式 | 建议表达 | 适用条件 |
|---|---|---|---|---|
| 题名 | 来源与用途 | Extraction for Datasheets | Curve Extraction from Datasheets for Device Modeling | from 引来源，for 引用途 |
| 题名 | 连续名词堆叠 | Power Device Datasheet Curve Data Extraction Method | Extracting Characteristic Curves from Power Device Datasheets | 让读者快速看出动作与对象 |
| 正文 | 引入例子 | a throughout example | Consider the output characteristics in Fig. 3. | 英语直接引例，中文“以……为例” |
| 正文 | 省去空泛导读 | It should be pointed out that Fig. 4 shows … | Fig. 4 shows … | 只在确有特殊提醒时保留引导语 |
| 正文 | 不解释排图动机 | For clarity, the two panels are placed side by side. | 整句删除 | 图面已直接呈现，无须作者解释 |
| 正文 | 不替自己保证公平 | To ensure a fair comparison, it should be emphasized that both models use the same gate resistance. | Both models use the same gate resistance. | 若同一事实已在紧邻处清楚给出，可连同整句删去 |
| 正文 | 范围顺手带出 | It should be noted that this agreement is only approximate and applies only to the current range shown. | The two curves nearly coincide over the current range shown. | 原意确指这两条曲线，保留程度和范围 |
| 图表 | 不重复念图例 | The black and blue lines denote the measured and simulated waveforms, respectively. | 图例清楚时省去正文此句 | 若两条线在图中无法辨认，先修图例 |
| 正文 | 把主语说清楚 | It can be seen that there is a difference in … | The two curves differ in … | 指出比较双方 |
| 正文 | 减少名词化 | perform the extraction of the curves | extract the curves | 把动作放进动词 |
| 正文 | 描述重复出现的对象 | the working image / the operating picture | the input image | 若同指输入图像，全篇固定一种叫法 |
| 正文 | “前景区间”首次出现 | a foreground interval | a contiguous run of foreground pixels in a column | 只有在确指同一列连续像素时采用 |
| 正文 | 条件与曲线的对应 | do the matching between curves and conditions | associate each curve with its test conditions | 保留 each 和 its 的一一对应 |
| 正文 | 段落衔接 | Next, the next step is to … | The resulting coordinates are used to … | 后一句用上一句的结果接续 |
| 正文 | 避免软件菜单式叙述 | The user inputs the datasheet into the website. | The method extracts the characteristic curves from the datasheet. | 只适用于强调处理动作的段落，操作说明按原意另写 |
| 正文 | 避免宣传语 | can effectively and accurately realize … | extracts … / estimates … / generates … | 删掉没有具体信息的评价词，必要限定保留 |
| 正文 | 说明差异 | On this basis, a difference can be found between A and B. | A differs from B in … | 紧接具体差异，主语固定 |
| 正文 | 同值不重复 | A and B give 0.87 nF and 0.87 nF, respectively. | Both A and B give 0.87 nF. | 同一精度下确实相同，若为近似值保留 approximately |
| 正文 | 数值比较 | 1.6 times larger than B | 1.6 times the value of B | 仅当原意是比值为 1.6。含义不确定时询问或标注 |
| 正文 | 引用作者 | As introduced in the paper of … | Wang et al. proposed … | 作者名为示范，按本稿文献著录，不能凭示例填人名 |
| 图表 | 图中比较关系 | The comparison is shown in the following figure. | Fig. 5 compares A and B. | 明确对象并用编号，不依赖“下图”位置 |
| 图表 | 正文引用子图 | the second picture in Figure 5 | Fig. 5(b) | 一定确认该图编号实际为 b |
| 图表 | 表中列出 | The values can be found in the table below. | Table III lists the circuit parameters. | 若前一句已给出参数，可只在句末引表 |
| 图表 | 放大图 | Amplification picture | Enlarged view / Detail of region A | 前者为一般放大图，后者需有 A 区标识 |
| 图表 | 对照图短标题 | Original one / Processed one | Source plot / Extracted curves | 标题使用同一语法层次，具体内容与面板相符 |
| 图表 | 图例并列 | Measure / Simulated / Ours | Measurement / Manufacturer model / Proposed model | 按实际对象选两项或三项，用名词短语并列 |
| 图表 | 仿真与实测 | simulation and experiment curves | simulated and measured waveforms | 采用平行的过去分词修饰同一对象 |
| 图表 | 实验平台照片 | The real object picture | Photograph of the experimental setup | 用于真实照片。电路图用 circuit diagram |
| 图表 | 等效电路图 | The equivalent figure of … | Equivalent circuit of … | 多幅用 Equivalent circuits of … |
| 图表 | 示例波形 | Waveforms under different situations | Switching waveforms at two load currents | 区分条件已知时直接说出变化的量 |
| 器件与动作 | 作名词或图中动作标题 | On / Off | Turn-on / Turn-off | 仅指开关动作。表示导通状态时保留 on-state 等 |
| 器件与动作 | 作动词 | The device turns-on. | The device turns on. | 动词短语不加连字符 |
| 器件与动作 | 作前置定语 | turn on energy | turn-on energy | 需要开通动作作定语时加连字符 |
| 器件与动作 | 双脉冲测试 | double pulses experiment | double-pulse test | test 作中心词，首次可定义 DPT |
| 器件与动作 | 开关损耗相对误差 | the error of the loss | the relative error in switching loss | 只在确实是相对误差时加 relative |
| 器件与动作 | 指代两种器件 | SiC and GaN devices | SiC MOSFETs and GaN HEMTs | 本稿明确指这两类器件时用全名。材料语境不替换 |
| 器件与动作 | 量与器件 | the load inductance is connected … | the load inductor is connected … | inductor 是电感器。inductance 表示电感量 |
| 器件与动作 | 开通和关断栅阻 | 10/2 Ω | 10 Ω at turn-on and 2 Ω at turn-off | 表中可分两列并将单位放在表头 |
| 器件与动作 | 驱动电平 | 6/−3 V | 6 V for turn-on and −3 V for turn-off | 避免误读斜杠，单位和负号都保留 |
| 器件与动作 | 温度表达 | Under 25°C | at 25 °C | 介词和数值单位留空按本稿形式 |
| 器件与动作 | 电压电流组合 | under 400 V/35 A | at 400 V and 35 A | 图下短标签可写 400 V, 35 A |
| 器件与动作 | 开关动作与相应时间 | the off of the device | during turn-off / at turn-off | during 强调过程，at 强调时刻 |
| 公式与引用 | 定义符号 | where the meaning of x is … | where x denotes … | 接续上一公式且句法允许时用 where |
| 公式与引用 | 独立解释符号 | In the above formula … | In (7), x denotes … | 按当前稿编号，用独立完整句 |
| 公式与引用 | 引出等式 | The expression of the current can be expressed as | The current is given by | 避免 expression 和 expressed 叠用 |
| 公式与引用 | 段落中续引 | From the above-mentioned equation, it can be obtained that … | Substituting (4) into (5) gives … | 仅当确有代入关系。避免凭文风改变推导逻辑 |
| 公式与引用 | 单复数 | each curves / several curve | each curve / several curves | 检查 each、these、both 及动词形式 |
| 结论与展望 | 结束文章 | In the future work, this method will … | We will extend the method to … / This approach could be extended to … | 明确计划用 will，仅表示可能性时用 could。不要改变承诺强度 |

## 缩写和术语首现

按稿件实际范围，可写 silicon carbide (SiC) metal–oxide–semiconductor field-effect transistor (MOSFET) 和 gallium nitride (GaN) high-electron-mobility transistor (HEMT)。后文按数量和句法使用 the SiC MOSFET、SiC MOSFETs、a GaN HEMT 或 GaN HEMTs。按目标刊要求决定摘要与正文是否分别定义缩写。不能将设备名称中的大小写改成普通英文标题格式。

## 项目自定义词

对自定义术语首次说明含义。英文使用 each branch、several branches、branch selection 等形式时先判断是单数名词、复数名词还是前置修饰。没有必要命名时直接写 select a procedure based on the page layout。不要把项目词当作公认学科术语。

## 补词规则

后续从目标期刊积累表达时，一条记录至少保存完整搭配、句法角色、中文意图、适用对象和原文位置。只看过一篇用例就写“有此用例”，不称“通常都这么写”。不将自编例句署到原论文作者名下。
