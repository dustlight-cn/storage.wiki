## 简介
Storage 是一个基于Java语言开发的Maven项目，它为Spring Boot项目提供了便于使用的存储服务，包含本地存储和各种云存储。该项目正在维护中，欢迎提交Issue和代码。😀

## 目录
* [简介](#简介)
* [目录](#目录)
* [核心组件](#核心组件)
* [实现模块](#实现模块)
  * [本地存储](#本地存储)
  * [腾讯云对象存储](#腾讯云对象存储)
  * [阿里云对象存储](#阿里云对象存储)
* [获取帮助](#获取帮助)

## 核心组件
### Storage 接口
* [Storage](Storage)
* [UrlStorage](UrlStorage)
* [RestfulStorage](RestfulStorage)
### StorableObject 接口
* [StorableObject](StorableObject)
### 权限
* [Permission](Permission)

## 实现模块
### 本地存储
* [LocalStorage](LocalStorage)

### 腾讯云对象存储
* [TencentCloudObjectStorage](TencentCloudObjectStorage)

### 阿里云对象存储
* [AlibabaCloudObjectStorage](AlibabaCloudObjectStorage)
