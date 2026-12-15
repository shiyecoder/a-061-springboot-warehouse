# 基于SpringBoot+Vue的仓储管理系统WMS的设计与实现

**项目编号** `A-061`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-061，基于SpringBoot+Vue的仓储管理系统WMS的设计与实现」。具体材料以回复为准。

## 项目简介

**项目名称**　仓储管理系统WMS的设计与实现。

为管理员提供库存、订单、区域、位置、菜单、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

在部署上只依赖 JDK 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

后端由 WmsInboundOrderController、WmsOutboundOrderController 承载，对应前端页面 1 个。

#### 适用角色

- **系统管理员**　系统最高权限，管理用户、角色、菜单等。
- **仓库管理员**　管理仓库基础数据、入库、出库、盘点等。
- **普通操作员**　执行日常入库、出库、盘点等操作。

#### 核心功能

**系统管理模块**

- **用户管理**　用户增删改查、状态启用/禁用、角色分配、头像上传。
- **角色管理**　角色增删改查、为角色分配菜单权限。
- **菜单管理**　菜单增删改查、树形结构展示、支持目录/菜单/按钮三种类型。

**基础数据管理模块**

- **仓库管理**　仓库信息的增删改查，包含仓库编码、名称、类型、地址、面积等。
- **库区管理**　管理仓库下属库区，支持按仓库筛选。
- **库位管理**　管理库区下属库位，记录容量使用情况。
- **商品管理**　商品SKU管理，含图片上传、条码、规格、保质期等。
- **供应商管理**　供应商信息维护。

**入库管理模块**

- **入库单管理**　创建入库单、审核、收货、完成等状态流转。
- **入库单明细**　记录每个入库商品的预计数量、实收数量、库位、批次号等。
- **入库类型**　支持采购入库、退货入库、调拨入库。

**库存管理模块**

- **库存查询**　按仓库、商品、库位等多维度查询实时库存。
- **移库管理**　库存在不同库位间的移动记录。
- **盘点管理**　创建盘点单，记录系统数量与实盘数量差异。
- **库存调整**　根据盘点结果进行库存校正。

**出库管理模块**

- **出库单明细**　记录每个出库商品的预计数量、实出数量等。
- **出库类型**　支持销售出库、调拨出库、退货出库。

**首页数据统计（Dashboard）**

- **图表1**　库存总量统计（柱状图，按仓库分组）。
- **图表2**　近7天入库趋势（折线图）。
- **图表3**　近7天出库趋势（折线图）。
- **图表4**　商品分类库存占比（饼图）。
- **图表5**　仓库容量使用率（进度条/仪表盘）。
- **图表6**　入库/出库单状态分布（环形图）。
- **图表7**　库存预警TOP10（横向柱状图）。

- **展示列**　入库单号 / 供应商ID / 仓库ID / 入库类型 1采购入库 2退货入库 3调拨入库 / 状态 0待审核 1已审核 2收货中 3已完成 4已取消 / 总数量 / 总金额 / 预计到货时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

**数据库表设计**

sys_user_role - 用户角色关联表。sys_role_menu - 角色菜单关联表。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/01.jpg)
[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/02.jpg)

[![演示视频 01:38](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-061/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-061」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
