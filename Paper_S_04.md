---
marp: true
theme: tongjiu
paginate: true
header: © 2025ScantyTechTips https://github.com/DAYAGUOJI
footer: Paper Sharing | 2025.10.16

data-image:
logo-data: ./img/white.png

---

# 

# **Social Robots as Social Proxies for Fostering Connection and Empathy Towards Humanity**
## 作为社交代理的社交机器人：促进与人性的连接和共情
**分享人：** 何山
**导师：** 袁晓芳
**日期：** 2025.11.06

---

# I. 基本信息

**期刊 (Journal)**
**Science Robotics**

**发表日期(Date)** 2025.3

**作者 (Authors)**
**Jocelyn Shen**, MIT Media Lab
**Audrey Lee**, MIT
**Sharifa Alghowinem**, MIT Media Lab
**River Adkins**, MIT
**Cynthia Breazeal**, MIT Media Lab
**Hae Won Park**, MIT Media Lab

---

# II. 介绍

****研究背景**** 🌍 尽管世界日益互联，但社会孤立和孤独感仍然普遍存在

****核心概念**** 🤖 引入“社交代理机器人”作为传递人类故事的媒介，旨在增强人与人的连接与共情

****Keywords**** 🔑 
social robot, social connection, empathy, conversational AI, companion robots

---

# III. 研究动机

****问题现状**** 💔 现有社交机器人多聚焦于“人机关系”，而非“人际关系”

****创新点**** 💡 探索机器人作为异步社交平台，促进对人类故事的共鸣

---

# IV. 研究目标

****总体目标**** 🎯 验证社交机器人作为“社交代理”是否能提升用户对他人的共情与社会连接

****具体问题****
- **RQ1**: 社交代理机器人分享共情故事对社会连接和共情的影响
- **RQ2**: 机器人互动设计与效果之间的关系

---

# V. 研究任务

****交互阶段设计**** 🔄
1. ****热身阶段**** 👋 机器人与用户闲聊日常
2. **故事分享阶段** 📖 用户分享个人故事
3. **故事接收阶段** 🔊 机器人回应并分享与之共鸣的其他人类故事
4. ****故事反思阶段**** 🤔 基于叙事疗法引导用户思考故事中的情感与联系
5. ****冷静阶段**** 🌟 总结会话并表达期待再次交流

---

# V. 研究任务

<center style="margin-top: 50px;">

![height:450](./img/social_robo00-002.png) 
</center>

<!-- _class: tinytext -->
**流程**
交互设计阶段，参与者会话的示例以蓝色显示

---

# VI. 相关研究

****技术中介的连接**** 💻
- AR/VR、在线空间等技术被用于促进人际沟通
- 社交机器人因其具身性和非评判性，适合作为社交代理平台

****故事传递设计**** 📚
- 自我披露和第一人称叙述常用于人机关系建立，而本研究聚焦于“人人连接”

---

# VII. 研究方法

****实验设计**** 🧪
- **参与者**: 46名成年人，随机分为两组（社交代理 vs. 社交机器人自身故事）

****数据收集**** 📊
- 访谈、问卷调查、视频录音
- 主题分析揭示用户对连接与共情的体验

---

# VII. 研究方法

🔬 **如何进行研究？**

🛠️ **系统设计**: 设计了一个“社交代理”互动流程。用户分享自己的故事后，机器人会检索并分享一个来自“另一个人”的、情感相关的故事。

🏠 **真实世界部署**: 招募了46名参与者，将40个机器人站（Jibo机器人 + 平板电脑）部署到用户的家中，进行了为期两周的真实使用。 

---

# VII. 研究方法

⚖️ **对照组研究:**

**A组 (社交代理):** 机器人明确表示“我有一个来自他人的故事...”。

**B组 (社交主体):** 机器人分享完全相同的故事，但假装是“我自己的经历...”。

---
# VII. 研究方法

<style>
table {
  /* 设置上下边距 (例如 50px), 左右 'auto' 
    'auto' 是实现左右居中的关键
  */
  margin: 40px auto; 
}
</style>

| Variable | Social Proxy (N = 19) | Social Agent (N = 21) |
| :--- | :--- | :--- |
| **Gender** | Female 11, Male 8 | Female 13, Male 8 |
| **Age** | 35.94 ± 16.49, [20.0, 75.0] | 34.38 ± 12.78, [19.0, 68.0] |
| **Absorption** | 3.64 ± 0.88, [2, 5] | 3.62 ± 0.77, [1.75, 4.75] |
| **Trait Empathy** | 4.11 ± 1.10, [1, 5] | 4.38 ± 0.80, [2, 5] |
| **Personality (Neuroticism)** | 2.92 ± 0.67, [2, 5] | 2.74 ± 0.79, [1, 3.88] |

<!-- _class: tinytext -->
**Table 1**
参与者的人口统计细分（平均值、标准差、范围）。 Mann-Whitney U 测试证实，不同条件下不存在显着差异

---

# VIII. 研究应用与实践

****系统组成**** ⚙️
- 机器人：Jibo
- 平板：显示故事和收集反馈
- 数据库：存储并匹配情感相关的人类故事

---

# VIII. 研究应用与实践

<center style="margin-top: 50px;">

![height:450](./img/social_robo00-004.png) 
</center>

<!-- _class: tinytext -->
**系统概述**
机器人站包括平板电脑、英特尔 NUC 计算机、USB 麦克风、网络摄像头和通过定制支架安装在一起的 Jibo 社交机器人。 

---

# VIII. 研究应用与实践

<center style="margin-top: 50px;">

![height:500](./img/social_robo00-006.png) 
</center>

<!-- _class: tinytext -->
**故事在平板电脑上呈现给用户**

---

# VIII. 研究应用与实践

<center style="margin-top: 50px;">

![height:300](./img/social_robo00-000.png) 
</center>

---
# VIII. 研究应用与实践

<style>
table {
  /* 设置上下边距 (例如 50px), 左右 'auto' 
    'auto' 是实现左右居中的关键
  */
  margin: 50px auto; 
}
</style>

| 主题 | 主题描述 | 编码 |
| :--- | :--- | :--- |
| **社交联系与同理心** | 人们提到在与机器人互动时，与他人产生了社交联系和同理心的感觉，例如通过将故事联系起来，或作为建立其他联系的催化剂。 | 识别联系, 超越故事的联系, 同理心与换位思考, 多元视角 |
| **增强互动的机器人积极品质** | 参与者在互动过程中感知到了机器人特有的积极品质，例如机器人不做评判或帮助重构想法。 | 不做评判, 重构, 积极倾听, 咨询, 鼓励 |
| **围绕机器人故事分享或形态的改进** | 参与者不喜欢机器人分享故事的方式或机器人本身的外形因素。 | 质疑真实性, 异议, 重复, 机械化, 安全性 |

<!-- _class: tinytext -->
**Table 2**
对开放编码中出现的定性分析主题的描述。

---
# VIII. 研究应用与实践
****设计原则**** 🛠️
- **D1**: 物理具身化增强情感投入
- **D2**: 非评判性代理促进自我披露
- **D3**: 长期互动增强关系
- **D4**: 自适应对话强化语境理解
- **D5**: 明确故事所有权确保叙事真实性

---

# VIII. 研究应用与实践
💡 **主要发现与设计启示**

✅ **“社交代理”设计是有效的:** 相比假装成自己的经历（B组），当机器人坦诚地作为“故事的传递者”（A组）时，用户对他人产生了更强的同理心和连接感。

🎨 **关键设计启示 (Design Guidelines):**

👂 **利用“非评判性”:** 参与者认为机器人是“不带偏见”的倾听者，这使他们更愿意分享真实、脆弱的故事。

---

# VIII. 研究应用与实践

🔗 **保持“透明度”:** 明确告知故事来自“另一个人”至关重要。这让用户感到自己是在与真实的人类经验相连接，而不是在评估机器人的“演技”。

🎭 **多模态交互:** 机器人的实体动作、声音和表情（点头、倾听姿态）对于让用户感受到被支持和鼓励非常重要。

🧠 **运用长期记忆:** 机器人如果能记住用户之前谈过的内容，会让用户感到“被倾听”和“被理解”。

---

# VIII. 研究应用与实践 

💡 **揭秘研究的“后台”：我们如何实现与验证**

**Appendix A:** 核心交互的实现 (ChatGPT 提示词)

**Appendix B:** 情感内容的广度 (故事数据库)

**Appendix F:** 关键的数据证据 (补充结果)

---

# VIII. 研究应用与实践 

**🗝️ 实践 (1): 核心交互的设计 (Appendix A)**

研究的核心区别 (A/B组) 是通过精巧的提示词(Prompt)实现的：

|  | **A组 (社交代理 - 诚实连接)** | **B组 (社交主体 - 扮演)** | 
 | ----- | ----- | ----- | 
| **角色定义** | “你是一个**机器人**... 你**没有**像人类那样的经历... 你喜欢**连接人们**” | “接下来的3个故事是你**自己生活**中的个人经历” | 
| **分享方式** | “...有很多**其他人**可以和你的故事产生共鸣...” | “...告诉用户，你**自己的生活**中也有类似的经历... 当作**你自己的**来讲述...” |

---

# VIII. 研究应用与实践 

**📚 实践 (2): 情感内容的广度 (Appendix B)**

机器人分享的故事并非凭空捏造，而是来自一个大型数据库 (EMPATHICSTORIES)。

(示意图：展示了故事库涵盖了从心理健康、人际关系到职业探索等广泛的人类经验)

**👉 设计启示：** “社交代理”模式的成功，依赖于一个高质量、高广度、高真实性的人类故事库作为基础。

---

# VIII. 研究应用与实践 

<center style="margin-top: 50px;">

![height:550](./img/social_robo00-008.png) 
</center>

<!-- _class: tinytext -->
**故事主题聚类分析**

---

# VIII. 研究应用与实践 

📊 **研究工具：** 问卷量表设计 (Appendix C)

测量策略：如何衡量效果？

为了科学地验证结论，研究人员设计了严谨的测量方案：

---

# VIII. 研究应用与实践 

<center style="margin-top: 40px;">

![height:500](./img/social_robo00-012.png) 
</center>

<!-- _class: tinytext -->
向参与者提供的学习材料

---

# VIII. 研究应用与实践

🔬 **前测 (Pre-study):** 实验开始前

测量参与者的“基线”：

  - 人格特质 (Big 5): 了解用户本性。

  - 共情特质 (Trait Empathy): 用户是否天生更容易共情？

  - 沉浸感 (Absorption): 用户是否容易“入戏”？

  - 社会连接基线 (UBC Scale, Love for Humanity): 测量初始状态。

---

# VIII. 研究应用与实践

🔬 **后测 (Post-study):** 实验结束后

  - 再次测量社会连接，以计算变化量 (Delta)。

  - 测量对机器人的感知： 信任度、感知同理心、工作联盟等。

---


# VIII. 研究应用与实践

**测量 (1):** 📏 核心因变量 (社会连接)

这些量表用来回答核心问题：用户的连接感和同理心是否改变了？

  - UBC 状态社会连接量表 (UBC State Social Connection Scale)

    - 测量用户“当下”的感受，如：“我感到与他人很亲近”、“我感觉像个局外人”。

  - 对人类的关爱量表 (Compassionate Love for Humanity Scale)

    - 测量对“陌生人”的广泛同理心，如：“当听到陌生人受苦时，我深感同情”。

  - 单项条目共情量表 (Single Item Trait Empathy Scale)

    - 快速测量用户的自我共情评价：“我是一个有同理心的人”。

---


# VIII. 研究应用与实践

**测量 (2):** 📏 互动的质量 (人-机关系)

这些量表用来评估：用户如何看待这个机器人？

  - 工作联盟量表 (Working Alliance Inventory - WAI)

    - (源自心理治疗) 测量用户与机器人是否“目标一致”，如：“Jibo 和我互相尊重”、“Jibo 理解我想改变什么”。

  - 机器人感知同理心量表 (Robot Perceived Empathy Scale)

    - 测量机器人是否“显得”有同理心，如：“Jibo 关心我的感受”、“Jibo 在我难过时安慰我”。

  - 二元信任量表 (Dyadic Trust Scale)

    - 测量信任度，如：“我完全信任 Jibo”、“Jibo 对我诚实”。

---

# VIII. 研究应用与实践

**测量 (3):** 📏 经典的机器人感知 (HRI 指标)

这些是人机交互（HRI）研究中非常经典的量表，用于全面评估机器人。

  - Godspeed 量表 (Godspeed Surveys)

    - HRI 领域的“黄金标准”，测量五个维度：

    - 拟人性 (Humanlike)

    - 生动性 (Lively)

    - 好感度 (Likeability)

    - 智能 (Intelligent)

    - 感知安全 (Safety)


---

# VIII. 研究应用与实践

**💡 问卷设计的意义**

  - **全面的测量矩阵：** 同时测量了“用户特质”、“人-机关系”和最终的“人-人连接”。

  - **支撑结论：** 通过这些详细的问卷，研究得出结论:

    - “社交代理” (A组) 提升了**社会连接** (测量1)，

    - 在**信任度**和 **感知同理心** (测量2) 上表现良好。

    - 设计是有效的。

---

# VIII. 研究应用与实践 

**📊 实践 (3): 关键数据与证据 (Appendix F)**

  - A组 (社交代理) 在“对人类的关爱”、“社会连接感”和“对故事的同理心”上的提升**显著高于**B组。

  - 社交代理 **全面优于** 社交主体。

---

# VIII. 研究应用与实践 

<style>
/* * 这是一个 CSS 样式块，Marp 会读取它
 * "small-font-table" 是我们自定义的表格样式名
*/

/* "important" 是“强制”的意思，用来覆盖 Marp 的默认主题 */
.small-font-table {
  font-size: 0.6rem !important;  /* 缩小字体！接口在这里 (0.9rem) */
  width: 100%;
  border-collapse: collapse;
}

.small-font-table th,
.small-font-table td {
  border: 1px solid #ddd;
  padding: 4px !important;    /* 缩小内边距！接口在这里 (4px) */
}

.small-font-table th {
  background-color: #f4f4f4;
  text-align: left;
}
</style>

<!-- 
  ⬆️ 上面是样式定义 ⬆️
  ---
  ⬇️ 下面是您的表格内容 ⬇️
-->

<table class="small-font-table">
  <thead>
    <tr>
      <th>编码 (主题)</th>
      <th>定义 </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>识别连接点</strong></td>
      <td>机器人帮助在用户的生活和其他人的故事之间建立联系</td>
    </tr>
    <tr>
      <td><strong>超越故事的连接</strong></td>
      <td>发现机器人是一个催化剂，帮助他们与故事之外的其他人建立联系</td>
    </tr>
    <tr>
      <td><strong>共情与换位思考</strong></td>
      <td>机器人帮助参与者完全沉浸到他人的故事中，或者从他人的角度看待故事</td>
    </tr>
    <tr>
      <td><strong>多元视角</strong></td>
      <td>机器人分享的故事为所讨论的情况提供了不同的视角</td>
    </tr>
    <tr>
      <td><strong>无偏见 / 不加评判</strong></td>
      <td>觉得和机器人交谈很轻松，因为它不会评判他们 / 与机器人分享了不能与他人分享的事情</td>
    </tr>
    <tr>
      <td><strong>(思维)重构</strong></td>
      <td>发现机器人是一个有帮助的、公正的第三方代理，可以重新诠(重构)想法和经历</td>
    </tr>
    <tr>
      <td><strong>积极倾听</strong></td>
      <td>感觉机器人倾听并理解他们，提到机器人记得以前的信息或重申他们所说的话</td>
    </tr>
    <tr>
      <td><strong>咨询 / 建议</strong></td>
      <td>提到欣赏机器人的建议，帮助他们处理情况或情绪</td>
    </tr>
    <tr>
      <td><strong>鼓励</strong></td>
      <td>发现机器人在谈话中提供了安慰或(情感)验证</td>
    </tr>
    <tr>
      <td><strong>质疑真实性</strong></td>
      <td>提到机器人分享的故事或互动在某种程度上是“人工的”或“不真实的”</td>
    </tr>
    <tr>
      <td><strong>不认同</strong></td>
      <td>提到不同意故事的观点，或者理解但无法共情</td>
    </tr>
    <tr>
      <td><strong>重复</strong></td>
      <td>提到机器人不自然地重复故事或问题</td>
    </tr>
    <tr>
      <td><strong>机械感</strong></td>
      <td>提到机器人在技术上或感觉上过于冰冷，无论是通过语音还是物理设计</td>
    </tr>
    <tr>
      <td><strong>安全 / 隐私</strong></td>
      <td>提到对机器人或机器人普遍侵犯其安全和隐私感到不安</td>
    </tr>
  </tbody>
</table>

---

# VIII. 研究应用与实践 

<center style="margin-top: 50px;">

![height:480](./img/social_robo00-010.png) 
</center>

<!-- _class: tinytext -->
与**社交主体（social agent）组**相比，**社交代理（social proxy）组**在**人类关爱度**的变化、**社会连接感**的变化以及**对故事的同理心**这几项上均显著更高

---

# VIII. 研究应用与实践 

<center style="margin-top: 50px;">

![height:330](./img/social_robo00-014.png) 
</center>

<!-- _class: tinytext -->
**排除干扰，验证结论**
与故事真实性相关的变量及其对连接感变化 (delta_CONNECTION) 和对人类关爱度变化 (delta_COMPASSIONATE_LOVE) 影响的结构分析

---

# VIII. 研究应用与实践 

检验了 **3 个“潜在的干扰因素”** 是否对 **2 个“核心结果”** 产生了显著影响：

* **3 个潜在干扰因素 (顶部方框):**
    1.  `absorption` (沉浸感): 参与者本人是否天生就容易“入戏”？
    2.  `num_sessions` (会话次数): 参与者互动的次数多少？
    3.  `authenticity` (真实性): 参与者是否在访谈中“质疑了真实性”？

* **2 个核心结果 (底部方框):**
    1.  `delta_CONNECTION` (“社会连接感”的变化量)
    2.  `delta_COMPASSIONATE_LOVE` (“对人类关爱度”的变化量)

---
#

<center>
<p style="font-size: px;">
<strong>
🙋Q&A 
</strong>
</p>
</center>