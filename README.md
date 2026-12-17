# dove-note

## 项目介绍
**dove-note** 是一个模仿小红书的基于微服务架构开发的项目。主要包括笔记发布、点赞、收藏、关注等功能。平台需要满足海量用户的高并发读写和数据一致性要求，确保用户操作的实时响应，并通过分布式架构实现高可用和高扩展性。

小红书对自己的介绍：

> 小红书是一个年轻生活方式分享平台，由毛文超和瞿芳创立于2013年。
>
> 截止2019年1月，小红书用户数超过2亿，其中90后和95后是最活跃的用户群体。
>
> 在小红书，用户通过短视频、图文等形式记录生活的点滴。
>
> 社区每天产生数十亿次的笔记曝光，内容覆盖时尚、护肤、彩妆、美食、旅行、影视、读书、健身等各个生活方式领域。

dove-note 是基于 Spring Cloud 的微服务架构，旨在提供一套完整的微服务解决方案。该项目包括用户认证、权限管理、服务注册与发现、配置中心、消息队列、分布式事务、分布式锁、分布式定时任务等功能。通过使用 Spring Cloud、Spring Cloud Alibaba 等组件，dove-note 能够实现微服务的快速开发、部署和运维。



## 项目架构

微服务分布式架构 + Maven 多模块 + Spring Boot Starter 组件 + 前后端分离



## 技术栈

Spring Cloud Alibaba + Nacos + Gateway + Feign + Mybatis + MySQL + Redis + RocketMQ + SaToken + Minio + Cassandra + Zookeeper



## 目录结构

```text
.
├── backend/   # 后端服务（Spring Cloud Maven 多模块工程）
├── frontend/  # 前端工程
├── api/       # 接口定义与接口文档
├── docs/      # 项目文档
└── scripts/   # 运维与开发脚本
    └── db/    # 数据库脚本
```

后端为独立的 Maven 工程，构建与运行请在 `backend` 目录下执行：

```bash
cd backend
mvn clean package
```
