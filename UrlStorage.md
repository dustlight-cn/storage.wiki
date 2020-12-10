* [简介](#简介)
* [方法](#方法)
  * [生成上传URL](#生成上传URL)
  * [生成下载URL](#生成下载URL)
  * [生成删除URL](#生成删除URL)

## 简介
**UrlStorage** 接口负责生成访问、上传与删除等操作的 URL 。

## 方法
### 生成上传URL
> 生成一个用于上传对象的 URL 。
```java
String generatePutUrl(String key, int permission, Long expiration) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。 |
| permission | int | 对象的[权限](Permission)。 |
| expiration | Long | URL有效时间。（单位毫秒） |

### 生成下载URL
> 生成一个用于下载对象的 URL 。
```java
String generateGetUrl(String key, Long expiration) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。 |
| expiration | Long | URL有效时间。（单位毫秒） |

### 生成删除URL
> 生成一个用于删除对象的 URL 。
```java
String generateRemoveUrl(String key, Long expiration) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。 |
| expiration | Long | URL有效时间。（单位毫秒） |
