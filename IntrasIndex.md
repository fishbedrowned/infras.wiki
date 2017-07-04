# 项目简介

## 主要功能模块

### Admin

- 提供项目后台管理维护界面
- 需要独立的登陆、权限校验

### Mobile

- 提供给移动端使用的api
- 需要有自己的权限校验
- url定义必须以API开始，例如：/api/your address

### Web

- 提供给pc端或者APP中访问的web
- 只是微信访问，以wx开始，其他page，如果是ajax请求，需要ajax标注

## 技术选型

### 开发工具

- [Intellij Idea](https://www.jetbrains.com/idea/)

### jar管理工具

- [gradle](https://gradle.org/)

### 数据库

- mysql

### 基本框架

- springBoot

### ORM

- mybatis

### 前端框架

- [Bootstrap](http://getbootstrap.com/) 
- [vue](http://cn.vuejs.org/)

### 后台管理框架

- easyUi(待确定)