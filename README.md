# 基于SpringBoot+Vue的素质教育机构排课与消课系统

**项目编号** `NEW-013`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-013，基于SpringBoot+Vue的素质教育机构排课与消课系统」。具体材料以回复为准。

## 项目简介

把教师档期、教室资源、学员课时包统一到一张课表上，排课自动避冲突，上课扫码签到自动消课，家长随时可见剩余课时与上课记录。

钢琴、美术、编程这类一对一或小班课，排课靠教务在微信里和老师、家长三方对时间。课时包卖出去后剩几节、谁没来、该不该扣课，经常扯皮。

#### 适用角色

- **家长**　查看课表、请假调课、查看剩余课时与上课反馈。
- **教师**　维护可授课时间、查看课表、课后填写反馈。
- **教务**　排课调课、处理请假、课时核销与续费提醒。

#### 核心功能

**排课管理**

- 教务的核心工作，冲突校验是重点。
- **可视化课表**　按周展示教师与教室占用。
- **自动校验**　教师、学员、教室三者冲突即时提示。
- **批量排课**　固定班按周批量生成。

**课时账户**

- **购课开卡**　按科目与课时数生成账户。
- **自动消课**　签到即扣，缺勤按规则扣或不扣。
- **剩余提醒**　不足 3 节推送续费。

**家校互动**

- **课表查看**　家长端按日查看 upcoming 课程。
- **请假**　提前 24 小时可自助请假，不扣课时。
- **课堂反馈**　每次课后可见表现与作品。

#### 业务流程与规则

**核心业务流程**

教务维护教师可授课时段与教室资源。学员报名购买课时包，生成课时账户。教务按师生时间排课，系统校验冲突后发布。家长收到课表，可提前 24 小时请假。上课签到，系统按出勤自动消课或标记缺勤。课后教师填写反馈，课时不足时提醒续费。

**关键业务规则**

排课时教师、学员、教室任一冲突则拒绝创建。提前 24 小时请假不扣课时，之后请假照扣。课时包过期后不可再排课，续费可激活。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **教师可授课时段**　相关记录包括教师、星期、开始、结束、可用、停用。
- **课时包**　相关记录包括学员、科目、总课时、已用、金额、有效期、有效、用完、过期。
- **课程安排**　相关记录包括学员、教师、扣课课时包、上课日期、开始、结束、教室。
- **请假调课**　相关记录包括课程、原因、申请时间、待处理、同意、拒绝、补课安排。
- **课后反馈**　相关记录包括课程、课堂表现、课后练习、作品照片。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用教师可授课时段、课时包、课程安排定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-013/10.jpg)

### 功能要点

- 排课管理

- 课时账户

- 家校互动

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-013」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
