---
title: "【AI智能体】Codex 实现生产级服务迁移实战操作详解"
url: "https://blog.csdn.net/zhangcongyi420/article/details/169366438"
bookmark_id: "1559"
captured_at: "2026-12-01T15:06:06.102Z"
---

# 【AI智能体】Codex 实现生产级服务迁移实战操作详解

原创

              已于 2026-11-29 17:12:00 修改
                ·
                置顶
                ·
                831 阅读

                  ·
                  ![](https://csdnimg.cn/release/blogv2/dist/pc/img/newHeart2023Active.png)
                  ![](https://csdnimg.cn/release/blogv2/dist/pc/img/newHeart2023Black.png)

                      19

                ·
                [
                  ![](https://csdnimg.cn/release/blogv2/dist/pc/img/tobarCollect2.png)
                  ![](https://csdnimg.cn/release/blogv2/dist/pc/img/tobarCollectionActive2.png)

                      18

                ]()

                    ·

                      本内容遵循CC 4.0 BY-SA版权协议

                                  版权声明：本文为博主原创文章，遵循[ CC 4.0 BY-SA ](http://creativecommons.org/licenses/by-sa/4.0/)版权协议，转载请附上原文出处链接和本声明。

                    [
                      GEO检测

                    ](https://mp.csdn.net/geo?title=%E3%80%90AI%E6%99%BA%E8%83%BD%E4%BD%93%E3%80%91Codex+%E5%AE%9E%E7%8E%B0%E7%94%9F%E4%BA%A7%E7%BA%A7%E6%9C%8D%E5%8A%A1%E8%BF%81%E7%A7%BB%E5%AE%9E%E6%88%98%E6%93%8D%E4%BD%9C%E8%AF%A6%E8%A7%A3&url=https%3A%2F%2Fblog.csdn.net%2Fzhangcongyi420%2Farticle%2Fdetails%2F169366438&utm_source=blog_geo)

      ·

        收录于

        ![](https://i-blog.csdnimg.cn/columns/default/20201014180756913.png?x-oss-process=image/resize,m_fixed,h_224,w_224)
        技术总结

当前文章被收录于：

            [
              ![](https://i-blog.csdnimg.cn/columns/default/20201014180756913.png?x-oss-process=image/resize,m_fixed,h_224,w_224)
            ](https://blog.csdn.net/zhangcongyi420/category_10485802.html)

              [

技术总结

              ](https://blog.csdn.net/zhangcongyi420/category_10485802.html)

                  *58*
                  篇文章

                  *64*
                  人学习

            [订阅专栏]()
          [查看详情](https://blog.csdn.net/zhangcongyi420/category_10485802.html)

        ![](https://i-blog.csdnimg.cn/columns/default/20201014180756927.png?x-oss-process=image/resize,m_fixed,h_224,w_224)
        架构技术栈

当前文章被收录于：

            [
              ![](https://i-blog.csdnimg.cn/columns/default/20201014180756927.png?x-oss-process=image/resize,m_fixed,h_224,w_224)
            ](https://blog.csdn.net/zhangcongyi420/category_10382231.html)

              [

架构技术栈

              ](https://blog.csdn.net/zhangcongyi420/category_10382231.html)

                  *31*
                  篇文章

                  *20*
                  人学习

            [订阅专栏]()
          [查看详情](https://blog.csdn.net/zhangcongyi420/category_10382231.html)

当前文章被以下社区和专栏收录：

          于 2026-11-29 17:08:42 首次发布

            ![](https://i-operation.csdnimg.cn/images/a7311a21245d4888a669ca3155f1f4e5.png)本文以生产环境Java服务迁移为场景，详细阐述如何利用Codex AI智能体完成从旧服务器到新服务器的全流程自动化运维操作，涵盖服务器诊断、依赖环境部署、资源文件迁移、服务启动与接口验证等关键环节，并强调AI在AIOps中实现主动预防、精准定位与自动闭环的核心能力。

**目录**

[一、背景](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E4%B8%80%E3%80%81%E8%83%8C%E6%99%AF)

[二、Codex 介绍](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E4%BA%8C%E3%80%81Codex%20%E4%BB%8B%E7%BB%8D)

[2.1 Codex 是什么](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.1%20Codex%20%E6%98%AF%E4%BB%80%E4%B9%88)

[2.2 Codex 能做什么](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.2%20Codex%20%E8%83%BD%E5%81%9A%E4%BB%80%E4%B9%88)

[2.3 AI 运维介绍](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3%20AI%20%E8%BF%90%E7%BB%B4%E4%BB%8B%E7%BB%8D)

[2.3.1 AI 运维是什么](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3.1%20AI%20%E8%BF%90%E7%BB%B4%E6%98%AF%E4%BB%80%E4%B9%88)

[2.3.2 AI运维特点](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3.2%20AI%E8%BF%90%E7%BB%B4%E7%89%B9%E7%82%B9)

[2.3.2 AI工具运维的解决方案](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3.2%20AI%E5%B7%A5%E5%85%B7%E8%BF%90%E7%BB%B4%E7%9A%84%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)

[三、Codex 实现服务迁移操作过程](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E4%B8%89%E3%80%81Codex%20%E5%AE%9E%E7%8E%B0%E6%9C%8D%E5%8A%A1%E8%BF%81%E7%A7%BB%E6%93%8D%E4%BD%9C%E8%BF%87%E7%A8%8B)

[3.1 前置说明](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.1%20%E5%89%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)

[3.2 服务器诊断情况](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2%C2%A0%E6%9C%8D%E5%8A%A1%E5%99%A8%E8%AF%8A%E6%96%AD%E6%83%85%E5%86%B5)

[3.2.1 列出待迁移的Java服务进程](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.1%20%E5%88%97%E5%87%BA%E5%BE%85%E8%BF%81%E7%A7%BB%E7%9A%84Java%E6%9C%8D%E5%8A%A1%E8%BF%9B%E7%A8%8B)

[3.2.2 弄清待迁移的Java服务进程目前的运行情况](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.2%20%E5%BC%84%E6%B8%85%E5%BE%85%E8%BF%81%E7%A7%BB%E7%9A%84Java%E6%9C%8D%E5%8A%A1%E8%BF%9B%E7%A8%8B%E7%9B%AE%E5%89%8D%E7%9A%84%E8%BF%90%E8%A1%8C%E6%83%85%E5%86%B5)

[3.2.3 给出详细的实施方案](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.3%20%E7%BB%99%E5%87%BA%E8%AF%A6%E7%BB%86%E7%9A%84%E5%AE%9E%E6%96%BD%E6%96%B9%E6%A1%88)

[3.2.4 实施方案审查与二次确认](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.4%20%E5%AE%9E%E6%96%BD%E6%96%B9%E6%A1%88%E5%AE%A1%E6%9F%A5%E4%B8%8E%E4%BA%8C%E6%AC%A1%E7%A1%AE%E8%AE%A4)

[3.3 迁移方案实施](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3%C2%A0%E8%BF%81%E7%A7%BB%E6%96%B9%E6%A1%88%E5%AE%9E%E6%96%BD)

[3.3.1 新服务器安装依赖环境](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.1%20%E6%96%B0%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%AE%89%E8%A3%85%E4%BE%9D%E8%B5%96%E7%8E%AF%E5%A2%83)

[3.3.2 迁移服务资源文件](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.2%20%E8%BF%81%E7%A7%BB%E6%9C%8D%E5%8A%A1%E8%B5%84%E6%BA%90%E6%96%87%E4%BB%B6)

[3.3.3 启动服务](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.3%20%E5%90%AF%E5%8A%A8%E6%9C%8D%E5%8A%A1)

[3.3.4 服务运维](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.4%20%E6%9C%8D%E5%8A%A1%E8%BF%90%E7%BB%B4)

[3.4 服务接口验证](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.4%C2%A0%E6%9C%8D%E5%8A%A1%E6%8E%A5%E5%8F%A3%E9%AA%8C%E8%AF%81)

[四、写在文末](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E5%9B%9B%E3%80%81%E5%86%99%E5%9C%A8%E6%96%87%E6%9C%AB)

---

## 一、背景

Codex 被誉为2026年最值得上手的 AI 工具，它不仅是一个编程 Agent，更是一个几乎可以替换掉任何对话工具的全能 AI。配合高性价比的定价机制和充足的 Token 额度，只要你能想到的场景，它都能帮你自动化完成。可以说，Codex 完美复刻了ChatGPT的模板，让普通的用户也能方便使用一款专属定制、性能强大的桌面版AI助手。

在实践应用中，有了AI之后，传统的部分运维工作可以借助AI来完成，比如服务器的管理，中间件的安装，服务运行环境额搭建等，本文以一个实际业务中的服务迁移为例进行说明，分享如何借助Codex完成一个一个旧的服务器上的服务迁移到新的服务器上的完整过程。

## 二、Codex 介绍

Codex 是 OpenAI 推出的一款AI 编程智能体。与简单的聊天机器人或代码补全工具不同，Codex 能够像一个真实的开发人员一样，独立理解复杂任务、操作你的电脑、编写并修改代码、运行终端命令，甚至自动修复bug。

![](https://i-blog.csdnimg.cn/direct/18907e2cb33741c0ac699b74bb5c0527.png)

### 2.1 Codex 是什么

简单来说，可以把 Codex 看作一个“能帮你干活的AI工程师”。

- 它是“目标驱动”而非“指令驱动”：你只需告诉它最终的目标（例如：“帮我搭建一个带用户登录功能的网站”），它会自动拆解任务，规划步骤并执行，而不需要你一步步告诉它该怎么做。
- 它不只是一个聊天框：虽然你可以在ChatGPT网页版找到它，但它真正的威力在于桌面应用和命令行工具（CLI）。在这些地方，它可以直接访问你的文件系统、运行终端命令，甚至操作其他软件。
- 它的用户远超程序员：官方数据显示，Codex每周有超过300万用户，其中近一半（50%）的使用场景并非编码。从写周报、整理文档到数据分析，它都足以胜任。

### 2.2 Codex 能做什么

近期的重大更新让Codex的能力大幅跃升，使其不再局限于编程领域：

- 动打开软件、运行模拟器、发现问题、修改代码，并再次测试验证，完成一整套开发闭环。
- 所见即所得的开发（内置浏览器）：Codex内置了一个浏览器。当你开发网页时，它可以直接在浏览器中展示效果。你可以直接在渲染出的网页上圈出问题，比如圈出一个标题并写上评论“字体太大，颜色改成蓝色”，Codex就能理解视觉和空间上下文，并精准地修改对应的代码。
- “心跳”机制与长期记忆：

  - 自动排班：你可以交付给它一个需要数小时甚至数周的长线任务。即使你关掉电脑，它也会在约定的时间点“自动醒来”，在后台继续工作。
  - 记忆功能：它会记住你的编码偏好和纠正过的错误，下次再合作时，就不需要从头开始解释了。
- 强大的工具生态：Codex已经接入了超过90个插件，可以无缝连接JIRA、GitLab、Microsoft Suite、Slack、Gmail等常用工具。你可以让它去Notion里读文档、去邮箱里看邮件、去项目管理工具里筛选Bug，再把所有信息汇总成一份报告给你。

### 2.3 AI 运维介绍

#### 2.3.1 AI 运维是什么

AI运维，全称是智能运维（AIOps，Artificial Intelligence for IT Operations）。简单来说，就是利用人工智能（AI）和机器学习（ML）来管理和维护复杂的IT系统，让运维工作从过去被动、低效的“救火队”模式，向主动、智能、自动化的方向演进。

> 为了更好地理解，可以把它看作是运维发展的高级阶段。IT运维大致经历了从早期依赖人工命令的手工运维，到利用脚本和工具的自动化运维，再到如今以AI为核心的智能运维（AIOps）。

#### 2.3.2 AI运维特点

AI运维的价值，体现在它将传统的、被动的IT运维，转变为一种主动、智能、高效的运营模式。其主要特点可以概括为以下四点：

- 从"被动救火"到"主动预防"：AI运维不仅能实时发现问题，更重要的是能基于历史数据学习，预测潜在风险，在故障影响用户之前就提前预警并处理。这从根本上改变了运维团队的工作节奏。
- 从"大海捞针"到"精准定位"：面对海量告警，AI能自动过滤噪音，进行事件关联，并迅速找到问题的根本原因。实践表明，这可以将故障定位时间从"小时级"缩短到"分钟级"。
- 从"人工操作"到"自动闭环"：除了发现问题，AI还能触发自动化修复流程，如重启服务、执行脚本，形成一个"监控-诊断-修复-验证"的闭环，减少对人工干预的依赖。
- 从"依赖专家"到"赋能全员"：AI通过自然语言交互和知识库，让不同水平的运维人员都能高效工作。生成式AI（GenAI）还能自动总结事件、给出修复建议，将专家经验固化为可复用的知识。

#### 2.3.2 AI工具运维的解决方案

在实际应用中，基于AI工具做日常的运维工作也有不同的方式，具体来说，主要有三种路径：

- **工具链集成法：用 AI 驱动已有运维工具** 这是最直接的方式，通过 MCP（模型上下文协议） 等机制，将 AI 与现有的运维工具连接起来。这样，当你对 AI 说"检查服务器负载"时，它就能理解并自动调用背后的 SSH 或监控工具去执行。

  - 举个实际例子：社区中有一个名为 `ops-automation-mcp-ts` 的开源项目，为 Codex 提供了一套标准的运维 MCP 服务器。配置后，你可以直接对 Codex 说"重启 87 上的 microfront-main 服务"或"看看测试服务器负载"，Codex 就会帮你完成。
  - 补充资料：为了更安全地在团队间交接任务，还有像 `handoff-relay` 这样的工具，支持在 AI 助手之间传递带有人工审批环节的"任务包"。
- **平台化配置法：为 AI 构建专属"操作手册"** 面对一套复杂的运维系统，直接让 AI 去操作容易出错。更稳妥的做法是，提前为 AI 准备好一份结构化的"说明书"。

  - 实践案例：一个叫 Licell 的项目，支持将高度结构化的命令说明注入到 Cursor 或 Claude 的技能（Skills）中。这样，AI 就知道 `licell deploy --target preview` 这个命令是干什么用的。你可以直接对它说："帮我把项目发布到生产环境，申请SSL证书"，AI 就会按步骤调用命令执行。这种模式对命令行操作尤其有效。
- **自动化工作流法：让 AI 处理重复性运维任务** Cursor 最新推出的 Automations 功能，允许你创建"始终在线"的 AI Agent，按计划或由事件（如收到告警、新 PR 合并）触发，自动执行运维任务。

  - 典型场景：

    - 事件响应：当 PagerDuty 触发告警时，AI Agent 可以自动拉起日志、分析变更，甚至在 Slack 中给值班工程师发来包含修复建议的 PR。
    - 代码审查：在每次代码提交时，AI Agent 自动进行安全检查，甚至根据风险等级自动批准或指派审查者。

## 三、Codex 实现服务迁移操作过程

### 3.1 前置说明

本次的需求是：在一台线上项目运行的服务器上有2个服务进程，这台服务器即将停用，需要将服务器上的服务迁移到新开的服务器上，新的服务器是干净的环境，老服务器上部署的服务版本比较旧，依赖环境比较复杂，团队没有专业的运维，因此借这个机会借助Codex 来完成此次的服务迁移。

**服务整体迁移思路：**

- 向AI提出本次的需求
- AI诊断老服务器上部署的待迁移的服务的整体情况

  - 服务运行环境，服务部署方式，发布服务范式等
- AI安装新服务器上需要的依赖环境
- AI将老服务器上的服务相关的资源包迁移到新服务器
- 在新服务器上启动服务
- 流量切换，在新服务器上测试功能
- 测试完成，完成服务的切换

接下来按照上面的整体思路开始实际操作演示整个过程。

### 3.2 服务器诊断情况

#### 3.2.1 列出待迁移的Java服务进程

老的服务器上部署的服务进程有哪些等，让AI先诊断清楚，即把要迁移的服务的详细情况搞清楚

```
`使用ssh的方式登录到 IP1（老服务器IP） 这台服务器上（参考本地xshell中使用的isa文件），登录上去之后，检查一下目前这台服务器上运行的java服务有哪些`
```

![](https://i-blog.csdnimg.cn/direct/e5f4415f27844b0489ce5f86e3807f0a.png)

进一步查清上面其他的服务进程

![](https://i-blog.csdnimg.cn/direct/ba7b4cd351264f2790eb0780394e43c3.png)

#### 3.2.2 弄清待迁移的Java服务进程目前的运行情况

这一点非常重要，需要了解当前这个服务器上这两个服务的资源包的位置，启停方式，资源占用情况，环境依赖等

```
`现在请弄清楚上面你说的这两个java服务的部署方式，服务启动方式，用到的包所在的路径，以及这两个服务运行依赖的外部环境信息，因为接下来我将把这个服务器上的2个java 服务迁移到其他服务器上，所以需要先弄清楚这些基本情况`
```

![](https://i-blog.csdnimg.cn/direct/25b0f7e0ea8e4587abe1c37c0c68f991.png)

![](https://i-blog.csdnimg.cn/direct/7831fde5033e46ac8f571a16c7971226.png)

![](https://i-blog.csdnimg.cn/direct/55fbe3decd1244db9782f0b81c9408c9.png)

通过这一步，就把这两个待迁移服务器上运行的Java服务的边边角角的情况详细的做了输出，不管是对AI还是对操作人来说，都能了然于胸，为后续做实施计划方案做准备。

#### 3.2.3 给出详细的实施方案

基于上面的情况，如果更完善一点，可以让AI再去诊断一下目标迁移的服务器情况，本次即将迁移过去的服务器是一个新的服务器，我在接下来的提示词中，一起融入进去

```
`接下来我需要把这个服务器上的2个Java服务迁到一台新的服务器（新服务器IP）上，这台服务器使用上述相同的ssh的方式登录，目前还是一台纯洁的服务器，你可以登上去查看，我的需求是需要在新服务器上运行这两个一样的服务，给我出一个实施计划方案`
```

输入给Codex之后，会先对新的服务器情况做深入的诊断，掌握新的服务器情况，然后就是给出具体详细的实施方案计划，包括每一步要做什么，实施过程中的注意事项，以及回滚方案

![](https://i-blog.csdnimg.cn/direct/2ae026727ce648b2ad884cea2640c705.png)

![](https://i-blog.csdnimg.cn/direct/90e57308d12f4641aca48db04f8fc35c.png)

![](https://i-blog.csdnimg.cn/direct/d65f3e6d38d64246af436b96763821c8.png)

![](https://i-blog.csdnimg.cn/direct/721d96dd72434ded874ba36518b3c963.png)

#### 3.2.4 实施方案审查与二次确认

AI给的实施方案一定需要做严格的审查，一方面可能存在AI考虑不全的地方，另一方面也可能AI做的计划中存在瑕疵甚至有明显错误的地方，上面的实施方案经过我自己审查后，我觉得还需要补充下面几点

```
`方案整体没问题了，现在我还需要补充几点以便你完善实施方案：
1、原服务器上现有的服务、资源文件等不做任何的调整，仅仅是作为迁移到新的服务器作为数据来源
2、在新服务器上先把启动java服务器需要的环境先安装完成，而后再迁移资源文件、启动服务、验证等
3、原服务器上的 AliyunJavaAgent 这个可以不用迁移，只要不影响新的服务器上java服务正常运行即可`
```

将补充的点给到AI完善当前的实施计划方案

![](https://i-blog.csdnimg.cn/direct/ad004d9baaa1411b86cf28e690212e49.png)

### 3.3 迁移方案实施

为了整个服务迁移的过程可控，稳妥起见在实际操作中建议使用分步骤执行，分步骤验证的方式去做，紧接着上述生成的实施计划，依次分步骤执行。

#### 3.3.1 新服务器安装依赖环境

即迁移过来之后，运行java服务需要的环境，比如JDK，tomcat等

![](https://i-blog.csdnimg.cn/direct/c25dfcc0fea94dc2b793e6a58a0ee96b.png)

可以登录服务器进一步确认下，服务启动主要依赖的JDK1.8的版本安装成功

![](https://i-blog.csdnimg.cn/direct/8099cb9fe762442ab859076bf2bf6bb6.png)

#### 3.3.2 迁移服务资源文件

紧接着开始执行第二步，拷贝原始的资源包文件到新的服务器，将原服务器上的java服务的文件拷贝到新的服务器

![](https://i-blog.csdnimg.cn/direct/201752db9411465eb7791b800e3a3783.png)

通过输出日志不难发现，通过这种分步骤的方式执行，可以有效的将实施过程中可能产生的影响降低到最低，以便每一步的变更都在可控范围内

![](https://i-blog.csdnimg.cn/direct/06ffc12e8b794ad4b2a9ce7fe22e23ac.png)

![](https://i-blog.csdnimg.cn/direct/2e66be8285a947d3baa4e4d60163f877.png)

#### 3.3.3 启动服务

接下来进入最关键的一步，在新服务器上启动上述迁移过来的服务资源文件，即把java服务运行起来

```
`接下来做服务启动前的检查，然后把这两个服务器启动起来`
```

![](https://i-blog.csdnimg.cn/direct/4533d4ede08046a9a7f250a3e892f7af.png)

任务下发后，经过一段实际响应后，两个服务成功启动了

![](https://i-blog.csdnimg.cn/direct/ae767dec5f004b318b64f6debd4a7a73.png)

可以登录到服务器进一步检查确认

![](https://i-blog.csdnimg.cn/direct/eac608d97e1f4fa99f4ea765001d6af0.png)

#### 3.3.4 服务运维

为了方便后续对新服务器上的服务运维，比如两个服务的启停命令，服务资源文件的位置等情况

```
`告诉我这两个java 服务的启动停止命令，以及这两个服务所在的资源目录，方便我后续维护`
```

![](https://i-blog.csdnimg.cn/direct/fc14c3a00ae3487e9356820691e96571.png)

![](https://i-blog.csdnimg.cn/direct/84f1fe6e56d8440db78c066aef64b1ef.png)

![](https://i-blog.csdnimg.cn/direct/eb7f55b1b8aa4f679238ef05fdfe6fb2.png)

### 3.4 服务接口验证

服务进程起来后，服务接口是否正常可用呢，正常的流程一般还需要修改前端资源文件的接口访问路径，指向新的服务器地址，时间和条件允许的情况下是可以这么做的，为了快速验证上面的流程，也可以直接提供已知的服务接口给到AI，让AI来完成这个过程的验证，如果你不知道接口的情况下，AI会根据服务的健康状态做基本的验证

- 服务验证这一步，需要提前开通新服务器上的相关访问端口

```
`验证一下tomcat 部署的那个服务接口是否正常可用`
```

这里我并不知道当前这个服务中有哪些可以使用的接口，AI会自动去根据相关的日志，或者服务资源包文件去查找，最终给出验证的结果，如下效果

![](https://i-blog.csdnimg.cn/direct/3814bbb375a04fc1a05d1bdacc8b52cc.png)

## 四、写在文末

本文通过案例操作实际演示了如何借助AI完成将2个Java服务从老服务器迁移到新服务器上的完整过程，其实做其他的运维也可以参考上面的思路进行，整体来说，让AI真正开始做之前，一定要让AI充分的了解情况，即提供充足的上下文信息，这与真人在实际操作的思维方式是一样的，掌握的情况足够多，才不会出错，希望对看到的同学有用，本篇到此结束，感谢观看。

    $(function() {
      setTimeout(function () {
        var mathcodeList = document.querySelectorAll('.htmledit_views img.mathcode');
        if (mathcodeList.length > 0) {
          for (let i = 0; i ');
                curSpan.text(alt);
                $(mathcodeList[i]).before(curSpan);
                $(mathcodeList[i]).remove();
              }
            } else {
              mathcodeList[i].onerror = function() {
                var alt = mathcodeList[i].alt;
                alt = '\\(' + alt + '\\)';
                var curSpan = $('');
                curSpan.text(alt);
                $(mathcodeList[i]).before(curSpan);
                $(mathcodeList[i]).remove();
              };
            }
          }
          MathJax.Hub.Queue(["Typeset",MathJax.Hub]);
        }
      }, 500)
    });

      标签

          [#Codex 服务迁移](https://so.csdn.net/so/search/s.do?q=Codex+%E6%9C%8D%E5%8A%A1%E8%BF%81%E7%A7%BB&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
          [#Codex 项目迁移](https://so.csdn.net/so/search/s.do?q=Codex+%E9%A1%B9%E7%9B%AE%E8%BF%81%E7%A7%BB&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
          [#Codex 运维](https://so.csdn.net/so/search/s.do?q=Codex+%E8%BF%90%E7%BB%B4&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
          [#AI 运维](https://so.csdn.net/so/search/s.do?q=AI+%E8%BF%90%E7%BB%B4&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
          [#AI 运维详解](https://so.csdn.net/so/search/s.do?q=AI+%E8%BF%90%E7%BB%B4%E8%AF%A6%E8%A7%A3&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)

              [#AI运维实战](https://so.csdn.net/so/search/s.do?q=AI%E8%BF%90%E7%BB%B4%E5%AE%9E%E6%88%98&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)
              [#AI 服务发布](https://so.csdn.net/so/search/s.do?q=AI+%E6%9C%8D%E5%8A%A1%E5%8F%91%E5%B8%83&t=all&o=vip&s=&l=&f=&viparticle=&from_tracking_code=tag_word&from_code=app_blog_art)

**目录**

[一、背景](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E4%B8%80%E3%80%81%E8%83%8C%E6%99%AF)

[二、Codex 介绍](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E4%BA%8C%E3%80%81Codex%20%E4%BB%8B%E7%BB%8D)

[2.1 Codex 是什么](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.1%20Codex%20%E6%98%AF%E4%BB%80%E4%B9%88)

[2.2 Codex 能做什么](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.2%20Codex%20%E8%83%BD%E5%81%9A%E4%BB%80%E4%B9%88)

[2.3 AI 运维介绍](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3%20AI%20%E8%BF%90%E7%BB%B4%E4%BB%8B%E7%BB%8D)

[2.3.1 AI 运维是什么](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3.1%20AI%20%E8%BF%90%E7%BB%B4%E6%98%AF%E4%BB%80%E4%B9%88)

[2.3.2 AI运维特点](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3.2%20AI%E8%BF%90%E7%BB%B4%E7%89%B9%E7%82%B9)

[2.3.2 AI工具运维的解决方案](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#2.3.2%20AI%E5%B7%A5%E5%85%B7%E8%BF%90%E7%BB%B4%E7%9A%84%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)

[三、Codex 实现服务迁移操作过程](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E4%B8%89%E3%80%81Codex%20%E5%AE%9E%E7%8E%B0%E6%9C%8D%E5%8A%A1%E8%BF%81%E7%A7%BB%E6%93%8D%E4%BD%9C%E8%BF%87%E7%A8%8B)

[3.1 前置说明](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.1%20%E5%89%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)

[3.2 服务器诊断情况](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2%C2%A0%E6%9C%8D%E5%8A%A1%E5%99%A8%E8%AF%8A%E6%96%AD%E6%83%85%E5%86%B5)

[3.2.1 列出待迁移的Java服务进程](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.1%20%E5%88%97%E5%87%BA%E5%BE%85%E8%BF%81%E7%A7%BB%E7%9A%84Java%E6%9C%8D%E5%8A%A1%E8%BF%9B%E7%A8%8B)

[3.2.2 弄清待迁移的Java服务进程目前的运行情况](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.2%20%E5%BC%84%E6%B8%85%E5%BE%85%E8%BF%81%E7%A7%BB%E7%9A%84Java%E6%9C%8D%E5%8A%A1%E8%BF%9B%E7%A8%8B%E7%9B%AE%E5%89%8D%E7%9A%84%E8%BF%90%E8%A1%8C%E6%83%85%E5%86%B5)

[3.2.3 给出详细的实施方案](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.3%20%E7%BB%99%E5%87%BA%E8%AF%A6%E7%BB%86%E7%9A%84%E5%AE%9E%E6%96%BD%E6%96%B9%E6%A1%88)

[3.2.4 实施方案审查与二次确认](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.2.4%20%E5%AE%9E%E6%96%BD%E6%96%B9%E6%A1%88%E5%AE%A1%E6%9F%A5%E4%B8%8E%E4%BA%8C%E6%AC%A1%E7%A1%AE%E8%AE%A4)

[3.3 迁移方案实施](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3%C2%A0%E8%BF%81%E7%A7%BB%E6%96%B9%E6%A1%88%E5%AE%9E%E6%96%BD)

[3.3.1 新服务器安装依赖环境](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.1%20%E6%96%B0%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%AE%89%E8%A3%85%E4%BE%9D%E8%B5%96%E7%8E%AF%E5%A2%83)

[3.3.2 迁移服务资源文件](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.2%20%E8%BF%81%E7%A7%BB%E6%9C%8D%E5%8A%A1%E8%B5%84%E6%BA%90%E6%96%87%E4%BB%B6)

[3.3.3 启动服务](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.3%20%E5%90%AF%E5%8A%A8%E6%9C%8D%E5%8A%A1)

[3.3.4 服务运维](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.3.4%20%E6%9C%8D%E5%8A%A1%E8%BF%90%E7%BB%B4)

[3.4 服务接口验证](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#3.4%C2%A0%E6%9C%8D%E5%8A%A1%E6%8E%A5%E5%8F%A3%E9%AA%8C%E8%AF%81)

[四、写在文末](https://blog.csdn.net/zhangcongyi420/article/details/169366438?spm=1001.2100.3001.7377&utm_medium=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase&depth_1-utm_source=distribute.pc_feed_blog.none-task-blog-hot-1-169366438-null-null.nonecase#%E5%9B%9B%E3%80%81%E5%86%99%E5%9C%A8%E6%96%87%E6%9C%AB)

### 目录

### 目录

### 目录

      ![](https://csdnimg.cn/release/blogv2/dist/pc/img/vip-limited-close-newWhite.png)

        确定要放弃本次机会？

      福利倒计时

        *:*

        *:*

          ![](https://csdnimg.cn/release/blogv2/dist/pc/img/vip-limited-close-roup.png)
          立减 ¥

        普通VIP年卡可用

      [立即使用](https://mall.csdn.net/vip)

              [![](https://profile-avatar.csdnimg.cn/2a38fa4448434cf9be6818697cdaf229_zhangcongyi420.jpg!1)

                  小码农叔叔

              ](https://blog.csdn.net/zhangcongyi420)

                [关注](javascript:;)
              [关注]()

- [
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/tobarThumbUpactive.png)
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/like-active.png)
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/like.png)

                    19

              ]()
              点赞

- [
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/unlike-active.png)
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/unlike.png)

              ]()
              踩

- [
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/collect-active.png)
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/collect.png)
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/newCollectActive.png)

                    18

              ](javascript:;)

                    收藏

                  觉得还不错?

                    一键收藏

                 ![](https://csdnimg.cn/release/blogv2/dist/pc/img/collectionCloseWhite.png)

- [
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/comment.png)

                    17

              ]()
              评论

- [
                ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/share.png)
                分享
              ](javascript:;)

                    [复制链接]()

                    [分享到 QQ]()

                    [分享到新浪微博]()

                      ![](https://csdnimg.cn/release/blogv2/dist/pc/img/share/icon-wechat.png)扫一扫

- [
                    ![打赏](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/reward.png)
                    打赏
                  ](javascript:;)
                  打赏

- [
              ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/more.png)

            ]()

                    [
                      ![打赏](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/reward.png)
                      打赏
                    ]()
                [
                  ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/report.png)
                  举报
                ]()

                [
                  ![](https://csdnimg.cn/release/blogv2/dist/pc/img/toolbar/report.png)
                  举报
                ]()

                [专栏目录]()

				[
					*Codex* MCP*服务*开发与配置*实战*：从零开始构建*AI*编码*智能体*
				](https://blog.csdn.net/weixin_29041767/article/details/170462266)

					[weixin_29041767的博客](https://blog.csdn.net/weixin_29041767)

					11-10
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					312

			[
				在*AI*应用开发中，模型上下文协议（MCP）正成为*智能体*与外部数据、工具交互的关键开放标准。它基于JSON-RPC定义客户端与*服务*端的通信规范，让*AI*应用能够以统一的发现和调用方式连接各类业务能力，避免反复手工拼接接口。MCP的核心优势在于解耦：工具提供方只需*实现*一次协议标准，即可被*Codex*、Claude等不同客户端复用。这一设计极大拓展了编码*智能体*的工作边界，尤其适用于需要查询数据库、读取文档或调用内部平台的开发场景。本文以*Codex*编码*智能体*为实例，从MCP协议原理出发，演示如何利用Python与Fas
			](https://blog.csdn.net/weixin_29041767/article/details/170462266)

				[
					从行*级*补全到任务*级*执行：*Codex* 团队如何打磨 *AI* 编码*智能体*
				](https://blog.csdn.net/weixin_29038303/article/details/168604648)

					[weixin_29038303的博客](https://blog.csdn.net/weixin_29038303)

					10-20
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					222

			[
				*AI* 编程助手正在从代码补全工具进化为独立承担任务的编码*智能体*。其核心原理是通过 agentic loop 让模型在真实环境中执行动作、获取反馈并自我修正。技术价值在于任务*级*执行与自动化验证的结合：模型不仅要生成文本，更要对一个完整 issue 的成功率负责。在工程实践中，沙盒验证提供了安全的试错空间，上下文工程确保模型精准聚焦关键代码，而评测回归则成为持续迭代的隐形主线。这些方法被用于真实场景中的 bug 修复、跨文件重构和测试补全。Open*AI* *Codex* 团队正是以这种*生产*即评测的模式，把 *AI* 本身
			](https://blog.csdn.net/weixin_29038303/article/details/168604648)

[]()

          17 条评论

        [写评论]()

				[
					个体*生产*力*操作*系统：*Codex**智能体**实战*开发指南
				](https://blog.csdn.net/weixin_29061531/article/details/167443692)

					[weixin_29061531的博客](https://blog.csdn.net/weixin_29061531)

					10-09
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					202

			[
				*智能体*（Agent）是大模型时代*实现*自动化工作的核心范式，其本质是将*AI*作为决策中枢，协同Excel、邮箱、CRM等工具完成多步骤业务闭环。相比微调大模型，*智能体*编排更轻量、可控、易*迁移*，特别适合算力有限、需快速落地的个体从业者。它通过规则外置保障业务确定性，借助状态机与人机协作界面提升可用性，并依托工具链契约设计规避数据格式、频率限制等物理约束。典型应用场景包括电商客服工单处理、跨模态发票报销、动态策略路由等&lsquo;信息输入&rarr;规则判断&rarr;多步骤输出&rsquo;型任务。本文聚焦*Codex*类*智能体*的工程化落地，覆盖从场景定义、
			](https://blog.csdn.net/weixin_29061531/article/details/167443692)

				[
					【*AI**智能体*】*Codex* 高*级*进阶使用技巧*项目**实战**操作**详解*
					热门推荐
				](https://blog.csdn.net/zhangcongyi420/article/details/161695315)

					[congge](https://blog.csdn.net/zhangcongyi420)

					06-08
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					1万+

			[
				*Codex* 高*级*进阶使用技巧*项目**实战**操作**详解*
			](https://blog.csdn.net/zhangcongyi420/article/details/161695315)

				[
					从*Codex*到超*级*个体：*智能体*多场景自动化*生产**实战*指南
				](https://blog.csdn.net/weixin_33212799/article/details/167328688)

					[weixin_33212799的博客](https://blog.csdn.net/weixin_33212799)

					10-08
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					300

			[
				*AI* Agent（*智能体*）正在重塑个人与机器协作的边界。其核心不同于普通对话式*AI*，在于具备计划&mdash;执行&mdash;验证的闭环能力，能自主调用工具、读写文件、运行命令并基于结果调整策略。这种工作流极大地降低了自动化的门槛，使代码*迁移*、测试补全、数据清洗与报表生成等重复劳动可被自然语言调度，为超*级*个体*实现*一人团队的自动化*生产*提供了可行路径。*Codex*作为代表性工具，结合沙箱隔离、最小权限和人工确认闸门，能在可控风险下释放工程效能。掌握任务拆解与验收标准，是让*智能体*真正成为*生产*力的关键。
			](https://blog.csdn.net/weixin_33212799/article/details/167328688)

				[
					【*AI**智能体*】*Codex* 基于Git *实现**项目*管理*实战**操作**详解*
				](https://blog.csdn.net/2601_96493715/article/details/162637883)

					[2601_96493715的博客](https://blog.csdn.net/2601_96493715)

					07-06
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					364

			[
				基于Git的*AI**智能体*是一种专门为软件开发流程设计的*AI*助手，它深度集成在Git工作流中，能够理解代码库的上下文、提交历史、分支结构以及团队协作模式。代码感知：理解多种编程语言的语法、语义和*项目*结构版本控制智能：精通Git命令和工作流，能自动执行分支管理、合并冲突检测等*操作*上下文感知：基于整个代码库的历史和当前状态提供智能建议自动化执行：在授权范围内自动执行Git*操作*和代码修改基于Git的*AI**智能体**Codex*为*项目*管理带来了革命性的变化。
			](https://blog.csdn.net/2601_96493715/article/details/162637883)

				[
					*AI*办公自动化与代码生成*实战*：WorkBuddy与*Codex*从入门到*生产**级*应用
				](https://blog.csdn.net/weixin_34268753/article/details/91695013)

					[weixin_34268753的博客](https://blog.csdn.net/weixin_34268753)

					07-01
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					468

			[
				在实际企业开发和个人效率提升场景中，*AI* 辅助编程和办公自动化正从概念走向日常实践。面对海量的重复性编码任务、文档处理、会议纪要整理和跨应用*操作*，开发者们不再满足于手动&ldquo;搬砖&rdquo;，而是寻求能够理解意图、自动执行复杂流程的智能助手。WorkBuddy 和 *Codex* 正是这一趋势下的代表性工具，它们通过集成大语言模型的能力，将自然语言指令转化为具体的代码、脚本或自动化动作，从而显著提升开发与办公效率。本文旨在为希望系统掌握这两款工具，并构建稳定、可复用自动化流程的开发者提供一个从零到一的实践指南。我们将不涉及任
			](https://blog.csdn.net/weixin_34268753/article/details/91695013)

				[
					*AI*编程工具*迁移*：从*Codex*到WorkBuddy的*智能体*实践
				](https://blog.csdn.net/weixin_30694389/article/details/165894771)

					[weixin_30694389的博客](https://blog.csdn.net/weixin_30694389)

					09-18
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					165

			[
				*AI*编程正从代码补全迈向任务执行闭环，其核心是*智能体*（Agent）架构对环境状态的感知与技能编排能力。相比传统大模型驱动的*Codex*，WorkBuddy通过状态感知层、技能（Skill）编排层和环境闭环层，*实现*HDFS路径校验、MapReduce作业生成、Spark参数自适应等强环境依赖场景的端到端保障。这种范式转移显著提升ETL任务成功率与*运维*自动化水平，尤其适用于大数据开发、风控系统交付及定时巡检类*智能体*搭建。本文基于7天真实*生产**迁移*记录，*详解*环境初始化、技能调用、*智能体*配置与企业*级*部署避坑要点。
			](https://blog.csdn.net/weixin_30694389/article/details/165894771)

				[
					【*AI*Z*智能体*】*Codex* 全能*AI*助手从部署到使用*实战**操作**详解*
				](https://blog.csdn.net/zhangcongyi420/article/details/161534861)

					[congge](https://blog.csdn.net/zhangcongyi420)

					06-04
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					2998

			[
				*Codex* 全能*AI*助手从部署到使用*实战**操作**详解*
			](https://blog.csdn.net/zhangcongyi420/article/details/161534861)

				[
					*AI*编码*智能体**实战*：基于Hermes与DeepSeek-Coder*实现**项目**级*自动化编程
				](https://blog.csdn.net/csxc65837/article/details/100271676)

					[csxc65837的博客](https://blog.csdn.net/csxc65837)

					07-07
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					662

			[
				如果你是一名开发者，最近可能被各种&ldquo;*AI* 编程助手&rdquo;刷屏了。从 Copilot 到 Cursor，再到各种本地部署的代码模型，它们都在承诺一件事：帮你写代码。但一个更尖锐的问题是： 这些工具真的能理解你的*项目*上下文，并像一个不知疲倦的&ldquo;赛博同事&rdquo;一样，帮你完成从需求到代码的完整闭环吗？ 很多人体验过 Copilot 的代码补全，也试过让 ChatGPT 生成一个函数。但当你面对一个庞大的、有复杂依赖的现有*项目*时，往往发现 *AI* 要么&ldquo;失忆&rdquo;（忘记之前的对话），要么&ldquo;失明&rdquo;（看不到*项目*里的其他文件）。你不得不
			](https://blog.csdn.net/csxc65837/article/details/100271676)

				[
					*AI* *CodeX*深度解析：重塑开发效率的全能*AI*编程*智能体*
				](https://blog.csdn.net/Amumu12138/article/details/161583704)

					[Amumu12138的博客](https://blog.csdn.net/Amumu12138)

					06-01
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					2239

			[
				Open*AI* *AI**CodeX*：重塑软件开发流程的全能*AI*编程助手 Open*AI*推出的*AI**CodeX*是基于GPT架构深度优化、专为软件开发设计的*AI**智能体*，它突破了传统*AI*编程工具的局限，提供覆盖完整开发流程的智能化解决方案。其核心优势包括：全工程*级*代码理解能力、四种运行模式适配多场景需求、企业*级*稳定性和持久记忆迭代功能。该工具支持自然语言转代码、智能调试修复、代码重构优化、规范审查及自动化任务处理五大核心功能，适用于编程新手、在职工程师、技术团队和非技术人员等不同用户群体。
			](https://blog.csdn.net/Amumu12138/article/details/161583704)

				[
					从*Codex*到Pi：*AI*编程*智能体**迁移**实战*与踩坑全记录
				](https://blog.csdn.net/weixin_34254848/article/details/166196067)

					[weixin_34254848的博客](https://blog.csdn.net/weixin_34254848)

					09-20
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					299

			[
				*AI*编程*智能体*正成为开发者日常编码的重要助手，其核心原理在于通过可配置的模型*服务*与上下文管理机制，*实现*灵活的自动化编程支持。与传统封闭式工具不同，开放型*智能体*允许自定义模型接入、明文配置管理，并以skills机制沉淀复用工作流，具备更高的技术自由度与工程可扩展性。在实际开发中，这类工具适用于多模型对比、复杂重构、流程自动化等场景，能显著降低重复劳动成本。然而，自由也伴随代价&mdash;&mdash;环境依赖、API Key管理、本地转发配置等问题频发。本文以*Codex*与Pi的对比为主线，记录从安装配置、模型接入到使用习惯*迁移*的完
			](https://blog.csdn.net/weixin_34254848/article/details/166196067)

				[
					从Cursor到GPT-5-*Codex*：*AI*编程Agent的技术与商业全解析
				](https://blog.csdn.net/aidoudoulong/article/details/151755070)

					[aidoudoulong的博客](https://blog.csdn.net/aidoudoulong)

					09-16
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					1630

			[
				2025年*AI*编程Agent已成为炙手可热的商业现实，Cursor、Replit等公司年收入突破数亿美元，证明*AI*辅助开发成为*AI*GC最成功的商业化场景之一。新一代*AI*编程Agent如GPT-5-*Codex*推动辅助向协同进化，具备仓库*级*上下文理解、自动代码审查等功能，显著提升开发效率和质量。这一趋势为开发者带来创业机遇，但也面临模型整合、数据隐私等挑战。*AI*编程Agent正深刻改变软件开发行业，创造真实商业价值。
			](https://blog.csdn.net/aidoudoulong/article/details/151755070)

				[
					从ChatGPT到*AI**智能体*：基于Open*AI* *Codex*的自动化编程*实战*指南
				](https://blog.csdn.net/weixin_30607029/article/details/97383229)

					[weixin_30607029的博客](https://blog.csdn.net/weixin_30607029)

					06-29
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					388

			[
				大语言模型（LLM）作为人工智能的核心技术，通过理解自然语言指令生成代码、文本等内容，其原理基于海量数据训练的深度神经网络。这项技术的核心价值在于将人类意图转化为可执行*操作*，极大提升了信息处理和任务自动化效率。在软件工程领域，LLM的应用已从基础的代码补全和文档查询，演进到构建能够自主规划、执行复杂任务的*AI**智能体*系统。*AI**智能体*通过集成规划、记忆、工具调用等模块，*实现*从目标拆解到任务执行的完整闭环，特别适用于代码生成、测试、部署等重复性开发流程。本文以Open*AI* *Codex*模型和LangCh*ai*n框架为
			](https://blog.csdn.net/weixin_30607029/article/details/97383229)

				[
					零基础构建*AI**智能体*：Agent开发与*Codex*集成*实战*指南
				](https://blog.csdn.net/weixin_30735745/article/details/95927036)

					[weixin_30735745的博客](https://blog.csdn.net/weixin_30735745)

					08-03
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					402

			[
				*AI**智能体*（Agent）是一种能够感知环境、自主决策并执行任务以达成目标的软件实体，其核心原理在于将大型语言模型（LLM）的推理能力与外部工具（如计算器、API、数据库）相结合。这种技术架构的价值在于，它使得*AI*应用不再局限于简单的问答，而是能够自动化处理复杂、多步骤的实际业务流程。在工程实践中，开发者常通过集成如*Codex*这样的API管理与路由工具，来统一、安全地接入和管理多个大模型（如DeepSeek、GPT等），从而构建出功能强大且易于维护的*智能体*系统。本教程正是基于这一技术脉络，聚焦于【*Codex*接
			](https://blog.csdn.net/weixin_30735745/article/details/95927036)

				[
					*Codex*开始&ldquo;反杀&rdquo;Claude Code了吗？*AI*编程*智能体*的演进与*实战*指南
				](https://blog.csdn.net/2601_94912102/article/details/164126020)

					[2601_94912102的博客](https://blog.csdn.net/2601_94912102)

					08-27
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					416

			[
				告别通宵改代码！🔥 本文实测*Codex* CLI，教你用*AI*编程*智能体*将4-5小时的重构压缩至12分钟。从安装配置到*实战*重构，手把手带你让*AI*理解*项目*全局、自主改代码并输出审查报告。效率提升指数*级*，但如何规避&ldquo;祖传代码&rdquo;陷阱？一文说透！
			](https://blog.csdn.net/2601_94912102/article/details/164126020)

				[
					*Codex*双轨架构：云端*智能体*+本地CLI的*AI*编程实操指南
				](https://blog.csdn.net/weixin_33509203/article/details/162253819)

					[weixin_33509203的博客](https://blog.csdn.net/weixin_33509203)

					06-23
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					382

			[
				*AI*编程正从代码补全迈向工程*级**智能体*协作，其核心在于理解&lsquo;*智能体*&rsquo;与&lsquo;工具链&rsquo;的本质区别&mdash;&mdash;前者专注长程推理与安全沙箱内的闭环交付，后者负责环境感知与原子化执行。Open*AI* *Codex*通过云端*codex*-1模型*实现*跨文件语义理解与离线深度推理，再由本地Rust CLI完成路径探测、patch应用与Git*操作*，形成人机分工新范式。这种架构不仅支撑自然语言驱动MVP开发，更在微信小程序、Python数据流水线、嵌入式固件等真实场景中验证了65%编码时间下降与3倍交付稳定性提升。本文聚焦可落地的双轨协同机制、A
			](https://blog.csdn.net/weixin_33509203/article/details/162253819)

				[
					【*AI**智能体*】*Codex* *AI* 辅助编程高*级*技能*实战**操作**详解*
				](https://blog.csdn.net/zhangcongyi420/article/details/161601561)

					[congge](https://blog.csdn.net/zhangcongyi420)

					06-14
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					6776

			[
				*Codex* *AI* 辅助编程高*级*技能*实战**操作**详解*
			](https://blog.csdn.net/zhangcongyi420/article/details/161601561)

				[
					*Codex* Harness 开源*实战*：用 SDK 接入代码*智能体**服务*
					最新发布
				](https://blog.csdn.net/weixin_29039773/article/details/170535696)

					[weixin_29039773的博客](https://blog.csdn.net/weixin_29039773)

					11-10
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					262

			[
				在工程实践中，通过标准化接口将代码生成与理解能力嵌入业务系统，已成为提升研发效率的重要方向。开源框架 *Codex* Harness 将代码*智能体*的运行过程封装为可独立部署的 App Server，并提供简洁的 SDK 供上层应用调用。其核心原理是：业务端通过 HTTP 或客户端初始化完成会话与工具调度，*服务*端统一管理模型后端通信与任务队列，从而让程序化调用代码*智能体*变得像调用普通 API 一样简单。这种设计不仅降低了集成门槛，还为数据分析 Agent *迁移*、自动化脚本生成、代码审查等场景提供了可复用的工程底座
			](https://blog.csdn.net/weixin_29039773/article/details/170535696)

				[
					STM32F4三重ADC+DMA双缓冲*实战*：用CubeMX搞定同步采样，告别数据覆盖烦恼
				](https://blog.csdn.net/weixin_30627341/article/details/97181607)

					[weixin_30627341的博客](https://blog.csdn.net/weixin_30627341)

					06-04
					![](https://csdnimg.cn/release/blogv2/dist/pc/img/readCountWhite.png)
					365

			[
				本文详细介绍了STM32F4三重ADC与DMA双缓冲技术的*实战*应用，通过CubeMX配置*实现*同步采样，解决数据覆盖问题。内容涵盖硬件架构解析、CubeMX工程配置、双缓冲*实现*技巧及调试优化方法，适用于电机控制、电力监测等需要高精度多通道信号采集的场景。
			](https://blog.csdn.net/weixin_30627341/article/details/97181607)
