* [简介](#简介)
* [方法](#方法)
  * [创建对象](#创建对象)
  * [获取对象](#获取对象)
  * [保存对象](#保存对象)
  * [删除对象](#删除对象)
  * [设置对象权限](#设置对象权限)

## 简介
**Storage** 接口是存储业务的核心接口，提供简单的方法对 [StorableObject](StorableObject) 进行存取与管理等。

## 方法
### 创建对象
> 创建一个[对象](StorableObject)。
```java
StorableObject create(String key, int permission) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |
| permission | int | 对象的[权限](Permission)。 |

### 获取对象
> 获取一个[对象](StorableObject)。
```java
StorableObject get(String key) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |

### 保存对象
> 1. 保存一个[对象](StorableObject)并保留原对象的[权限](Permission)，返回新的[对象](StorableObject)。
```java
StorableObject put(String key, StorableObject source) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |
| source | [StorableObject ](StorableObject) | 被保存的对象。 |

> 2. 保存一个[对象](StorableObject)并设置新的[权限](Permission)，返回新的[对象](StorableObject)。
```java
StorableObject put(String key, StorableObject source, int permission) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |
| source | [StorableObject ](StorableObject) | 被保存的对象。 |
| permission | int | 新的[权限](Permission)。|

### 删除对象
> 删除一个对象。
```java
void remove(String key) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |

### 设置对象权限
> 设置对象的[权限](Permission)。
```java
void setPermission(String key, int permission) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |
| permission | int | 新的[权限](Permission)。|

### 检查对象是否存在
> 检查对象是否存在，返回 true 或 false。
```java
boolean isExist(String key) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |

