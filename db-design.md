# 数据库设计

### 相关讨论

- https://github.com/happypeter/onestep/issues/675
- https://github.com/happypeter/onestep/issues/643

### 最终接口

- contracts 表
  - 用户每次付费就会生成一个 contract
  - 里面有 userId ，有服务内容
    - 购买的服务可以是一门课程
    - 也可以以是一段时间的会员服务

- users 表
  - user 记录中不记录任何购买过的服务，完全由 contract 记录。