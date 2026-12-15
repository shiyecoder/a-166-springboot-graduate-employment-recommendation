# 基于SpringBoot+Vue的毕业生就业推荐信息管理系统（二）

**项目编号** `A-166`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-166，基于SpringBoot+Vue的毕业生就业推荐信息管理系统（二）」。具体材料以回复为准。

## 项目简介

本系统是一个面向高校毕业生、企业和学校管理员的就业推荐信息管理平台，旨在解决传统就业管理中的效率与信息匹配问题，为毕业生求职、企业招聘与学校就业服务工作提供一体化解决方案。

为管理员提供用户、就业、毕业、企业、角色、面试等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　毕业生简历、实习经历记录、企业职位发布、投递与申请、面试安排与结果、职位收藏。

#### 适用角色

- **毕业生**　求职者，可填写个人信息、浏览岗位、投递简历。
- **企业**　招聘方，可发布岗位、查看简历、发送面试邀请。
- **学校管理员**　系统管理者，负责信息审核和整体管理。

#### 核心功能

**用户注册登录模块**

- **用户注册**　毕业生、企业、学校管理员三类角色的注册功能。
- **用户登录**　根据角色类型进行身份验证和登录。
- **密码重置**　用户可通过验证方式重置密码。
- **权限控制**　确保不同角色只能访问各自权限范围内的功能。

填写求职意向（想找的工作类型）。

填写岗位要求（专业要求、技能要求等）。

**岗位推荐模块**

- **智能推荐**　根据毕业生的专业、技能和求职意向，推荐匹配的企业岗位。
- **推荐算法**　基于关键词匹配算法，实现岗位与毕业生精准推送。
- **推荐展示**　按匹配度排序展示推荐岗位列表。

**查询搜索模块**

- **毕业生**　按关键词搜索岗位（如地区、岗位名称等）。
- **企业**　按关键词搜索学生（如专业、技能等）。
- **毕业生搜索**　"深圳"、"工程师"、"Java开发"。
- **企业搜索**　"计算机专业"、"Python技能"。

**功能优先级**

- **P0-核心**　用户注册登录、信息填写、岗位发布、简历投递。
- **P1-重要**　岗位推荐、关键词搜索、面试邀请。
- **P2-一般**　数据统计、信息审核、系统管理。

**创新点**

- **功能实用化**　只保留核心功能，去除冗余，开发快速、使用方便。
- **轻量化匹配算法**　基于专业、技能、求职意向等核心维度构建关键词匹配算法。
- **精准对接**　实现毕业生与岗位的双向精准推送，提升求职与招聘效率。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 user、graduate、company）建立索引，9 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

- **前端技术**　待定（建议Vue.js或传统JSP）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 01:47](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/01.jpg)
[![演示视频 02:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-166/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-166」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
