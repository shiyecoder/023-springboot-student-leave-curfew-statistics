# 学生请销假与晚归统计管理系统

**项目编号** `023`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 023，学生请销假与晚归统计管理系统」。具体材料以回复为准。

## 项目简介

系统聚焦高校学生请假、外出、返校销假、晚归登记、夜不归核查和异常关怀，不替代完整宿舍管理系统。通过分级审批、返校码和辅导员核销形成安全管理闭环。

#### 适用角色

- **学生**　提交请假、上传证明、查看审批、申请延期和返校销假。
- **班主任/辅导员**　审批、核实联系人、处理超期未归和关怀记录。
- **院系学工负责人**　审批长假、跨省或特殊类型请假，查看院系统计。
- **宿管值班员**　录入晚归、夜不归核查和返校码验证。

#### 核心功能

- **规则管理**　按请假类型、时长、年级、外出范围配置审批层级和必需材料。
- **请假申请**　原因、类型、开始结束时间、目的地、紧急联系人、交通方式和证明。
- **自动校验**　检查时间重叠、请假天数、材料、已有超期未销假和联系方式。
- **分级审批**　短假辅导员审批，长假或特殊假追加院系审批，驳回时说明理由。
- **取消/延期**　离校前可取消，请假中可提交延期，延期按新总时长重新匹配审批。
- **销假管理**　学生返校提交销假，宿管验证返校码或辅导员人工核销。
- **晚归登记**　宿管录入学生、返寝时间、原因、是否有有效请假和现场说明。
- **关怀记录**　辅导员记录电话核查、家长联系、学生情况和后续处置。

销假与晚归记录列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

关联区域展示学生请假申请与销假与晚归记录的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统按照请假频次、连续天数、夜间返校、未按时销假和历史晚归次数形成关注等级，辅导员可查看构成原因并添加人工关注记录。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **返校销假页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **晚归登记页**　单独呈现“请假行为风险分层”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态与规则**

结束时间过后未销假自动标记超期，存在超期时不可新建普通外出假。有效请假期间的晚归不计入违规，但仍保留验证记录。销假后只能追加备注，不得修改原审批时间和材料。

- **主流程**　草稿→辅导员审批→院系审批→请假中→待销假→已完成。

#### 系统设计

**技术要求**

病假证明等使用上传组件，仅审批人和学生本人可查看。生成限时返校码，移动端支持请假、审批和验证。

#### 可演示的业务场景

**统计与验收**

统计请假类型、时长、院系趋势、审批时效、超期未归、晚归时段、重复异常学生和核查完成率。验收覆盖时间冲突、动态审批、延期重审、返校码、超期预警、有假晚归、异常核查和隐私权限。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/023/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 023」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
