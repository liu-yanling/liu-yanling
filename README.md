<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:020617,45:0F172A,100:111827&text=%E5%88%98%E7%87%95%E7%8E%B2%20%C2%B7%20Liu%20Yanling&fontColor=FFFFFF&fontSize=42&fontAlignY=36&desc=AI%20Product%20Manager%20%C2%B7%20Agent%20/%20Harness&descSize=16&descAlignY=56&animation=fadeIn" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2600&pause=900&color=94A3B8&center=true&vCenter=true&width=820&lines=Agent+%C3%97+RAG+%C3%97+Evaluation;Building+products+that+can+be+verified;From+a+vague+ask+to+an+acceptable+delivery" />

<br/>

<a href="https://github.com/liu-yanling">
  <img src="https://img.shields.io/badge/GitHub-liu--yanling-181717?style=for-the-badge&logo=github" alt="GitHub" />
</a>
<a href="https://liu-yanling.github.io/personal-site/">
  <img src="https://img.shields.io/badge/个人主页-刘燕玲-0F172A?style=for-the-badge" alt="个人主页" />
</a>
<a href="https://github.com/liu-yanling/daily-works">
  <img src="https://img.shields.io/badge/daily--works-每日作品-111827?style=for-the-badge" alt="daily-works" />
</a>
<a href="https://www.xiaohongshu.com/user/profile/676955c80000000018015dd4">
  <img src="https://img.shields.io/badge/小红书-跑通再吹-FF2442?style=for-the-badge" alt="小红书 跑通再吹" />
</a>

</div>

---

## 关于我

我是 **刘燕玲 / Liu Yanling**，AI 产品经理，方向是 **Agent / Harness**，现居北京。

我做的是把 AI 从「会回答」做成「能验收」：把真实业务拆成可编排的 Agent，把知识库做成可追溯的依据，并从 0 定义评测标准、评测集和上线口径。熟悉甲方成本管理与房建咨询场景，也做过教育答疑和具身智能产品。

> 让我们一起加速 ASI 的实现。让劳作归于算法，让灵魂奔向星辰。

---

## 代表作：BuildQuote

<table>
  <tr>
    <td width="58%">
      <h3>BuildQuote · 房建 AI 成本工作台</h3>
      <p>
        <b>把建材询价比价、成本动态归集、超支预警，串成一条可对话的产品链路。</b>
      </p>
      <p>
        我在碧晟科技担任产品负责人期间（2025.06–2026.09），从 0 到 1 搭建这个面向甲方成本与造价团队的工作台，以多 Agent 编排 + RAG 知识库整合合同清单、签证单、结算资料和多源报价。
      </p>
      <p>
        覆盖 20 类主材询价与 1 个房建项目的成本动态监控：询价报告从人工半天缩短到分钟级，成本由月度人工归集升级为 T+1 日级监控，超支发现从 1–2 个月缩短到次日。预警准确率经三轮迭代由约 50% 提升到 80%+，RAG 引用可追溯率 90%，报告一次可用率 85%，并推广为工作室内部标准工具。
      </p>
      <p>
        <a href="https://github.com/liu-yanling/BuildQuote">查看仓库 →</a>
      </p>
    </td>
    <td width="42%">
      <pre>
询价问答 / 自动报告
        ↓
   成本归集 Subagent
        ↓
   异常预警 Subagent
        ↓
 问答助手 / 可追溯报告
      </pre>
    </td>
  </tr>
</table>

<div align="center">

<img src="https://img.shields.io/badge/Multi--Agent-111827?style=flat-square" alt="Multi-Agent" />
<img src="https://img.shields.io/badge/RAG-111827?style=flat-square" alt="RAG" />
<img src="https://img.shields.io/badge/Prompt%20Engineering-111827?style=flat-square" alt="Prompt Engineering" />
<img src="https://img.shields.io/badge/Evaluation-111827?style=flat-square" alt="Evaluation" />
<img src="https://img.shields.io/badge/PRD-111827?style=flat-square" alt="PRD" />
<img src="https://img.shields.io/badge/Harness-111827?style=flat-square" alt="Harness" />

</div>

<br/>

```text
BuildQuote = 询价 Agent + 成本归集 + 超支预警 + RAG 引用治理 + 评测闭环
```

---

## 我关注的产品方向

<table>
  <tr>
    <td width="25%">
      <h3>Agent 编排</h3>
      <p>把一条业务链路拆成可配置的 Subagent，跑通完整 Agent Loop，而不是停在单次对话生成。</p>
    </td>
    <td width="25%">
      <h3>RAG 与引用治理</h3>
      <p>做多源文档切分、召回和引用约束，让每句结论都能指回原文，经得起复核。</p>
    </td>
    <td width="25%">
      <h3>评测与验收</h3>
      <p>从 0 定义评测标准、评测集和「能不能上线」的口径，用 badcase 迭代 Prompt 与知识库。</p>
    </td>
    <td width="25%">
      <h3>Harness / PRD</h3>
      <p>先写清任务边界、完成态和失败交接，再让 Agent 开工；用 PRD 和高保真原型把方案讲清楚。</p>
    </td>
  </tr>
</table>

---

## 项目与创作

<table>
  <tr>
    <td width="50%">
      <h3>产品工厂</h3>
      <p>给 AI 产品经理用的本地原型工具：一句话需求，1–3 分钟给出能点、能演示的高保真原型，单文件 HTML 输出，Key 和记录都留在本地。</p>
      <p>
        <a href="https://github.com/liu-yanling/product-factory">查看仓库 →</a>
      </p>
    </td>
    <td width="50%">
      <h3>daily-works</h3>
      <p>每日更新的公开作品集：短 PRD、验收清单、可离线使用的小工具，用来把 Agent 产品里的判断标准写清楚、用起来。</p>
      <p>
        <a href="https://github.com/liu-yanling/daily-works">查看仓库 →</a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>猎头 AI 提效平台</h3>
      <p>本地运行的猎头工作台，把「筛简历 → 深挖 → 核实 → 生成话术」串起来。AI 只排序、只给证据，淘汰权留在人。</p>
      <p>
        <a href="https://github.com/liu-yanling/hunter-ai-platform">查看仓库 →</a>
      </p>
    </td>
    <td width="50%">
      <h3>Vela 具身智能导盲机器人</h3>
      <p>2026.10 担任产品 / PM。基于人形机器人做端侧离线原型，跑通感知、决策、认知、执行四层；VLM 只做语义描述与问答，不碰运动指令。紧急制动端到端延迟小于 300ms，并完成蒙眼真人引路 Demo。</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>course-notes</h3>
      <p>本地优先的 macOS 应用，把 B 站课程整理成知识地图和 Word 学习笔记，也提供可部署的 Web MVP。</p>
      <p>
        <a href="https://github.com/liu-yanling/course-notes">查看仓库 →</a>
        ·
        <a href="https://liu-yanling.github.io/course-notes/">项目站点 →</a>
      </p>
    </td>
    <td width="50%">
      <h3>作业帮 AI 助教 Agent</h3>
      <p>2024.11–2025.04 作为 AI PM 实习生，参与答疑辅导 Agent 从 0 到 1 落地。链路为意图识别 → 题库 RAG 检索 → Prompt 组装 → 答案生成 → 学情回执，并推动两轮体验迭代。</p>
    </td>
  </tr>
</table>

---

## 能力

<table>
  <tr>
    <td><b>产品</b></td>
    <td>PRD / 高保真原型 / 需求洞察 / 验收口径</td>
  </tr>
  <tr>
    <td><b>Agent</b></td>
    <td>Agent Loop / Subagent 编排 / Harness</td>
  </tr>
  <tr>
    <td><b>知识工程</b></td>
    <td>RAG 切分 / 召回 / 引用治理 / 知识库版本管理</td>
  </tr>
  <tr>
    <td><b>评测</b></td>
    <td>评测集设计 / 指标看板 / badcase 迭代</td>
  </tr>
  <tr>
    <td><b>工程协作</b></td>
    <td>Python / JavaScript / 本地可运行原型</td>
  </tr>
</table>

---

## 我关心的事

```text
让 Agent 的每句结论都能指回原文，而不是只有角标和文档名。
让评测 Case 和验收口径先于上线，字段不齐就不能当完整 Case。
让任务做到一半失败时，下一轮能接上，而不是把已经做过的再做一遍。
```

---

## GitHub

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=liu-yanling&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=liu-yanling&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />

</div>

<br/>

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=liu-yanling&theme=github-compact&hide_border=true&area=true" alt="Contribution graph" />

</div>

---

## 写作与公开记录

我会持续记录关于 **Agent 产品、评测验收、RAG 与交付标准** 的思考。

<div align="center">

<a href="https://github.com/liu-yanling/daily-works">
  <img src="https://img.shields.io/badge/daily--works-每日作品-181717?style=flat-square&logo=github" alt="daily-works" />
</a>
<a href="https://liu-yanling.github.io/personal-site/">
  <img src="https://img.shields.io/badge/个人主页-阅读介绍-0F172A?style=flat-square" alt="个人主页" />
</a>
<a href="https://www.xiaohongshu.com/user/profile/676955c80000000018015dd4">
  <img src="https://img.shields.io/badge/小红书-跑通再吹-FF2442?style=flat-square" alt="小红书" />
</a>

</div>

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:000000,50:111827,100:0F172A" alt="" />

<samp>先跑通，再开口。把能验收的标准写清楚。</samp>

</div>
