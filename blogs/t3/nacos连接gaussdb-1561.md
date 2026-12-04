---
title: "nacos连接gaussdb"
url: "https://blog.csdn.net/xiaozhizzzzzzz/article/details/145566691"
bookmark_id: "1561"
captured_at: "2026-12-04T12:58:21.817Z"
---

# nacos连接gaussdb

AI摘要

本文介绍了如何在Nacos中配置连接GaussDB数据库。首先需要将nacosplugin-all2.0.9.jar和gsjdbc200-200.jar放入plugins文件夹，然后修改application.properties文件以设置正确的数据库平台和连接参数。特别注意在Linux环境下连接时，需要添加sslmode=disable以解决连接异常问题。

展开全部 ![](https://csdnimg.cn/release/blogv2/dist/pc/img/arrowup-line-bot-White.png)

收起 ![](https://csdnimg.cn/release/blogv2/dist/pc/img/arrowup-line-top-White.png)

plugins文件夹下放入nacosplugin-all2.0.9.jar和gsjdbc200-200.jar

修改application.properties

spring.database.platform=opengauss

db.url.0=jdbc:gaussdb://

db.pool.config.driverClassName=com.huawei.gauss200.jdbc.Driver

db.sql.compatibility.type=oracle

(踩坑postgresql-42.2.19.jar，在Linux端连接异常，Received fatal alet ：illegal_parameter

经过仔细研究，是因为win版本的jdk拥有SunMSCAPI安全提供者，而Linux并没有，

Java跨平台就是个lj，华为的高斯库也是lj

Linux需要在url上添加sslmode=disable)
