* [简介](#简介)
* [方法](#方法)
  * [创建对象](#创建对象)
  * [获取对象](#获取对象)
  * [保存对象](#保存对象)
  * [删除对象](#删除对象)
  * [设置对象权限](#设置对象权限)

## 简介
**Storage** 接口提供简单的方法对 [StorableObject](StorableObject) 进行存取与管理。

## 方法
### 创建对象
> 创建一个对象。
```java
StorableObject create(String key, int permission) throws IOException;
```
参数说明：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| key | String | 对象的Key。（对于LocalStorage而言为文件路径） |
| permission | int | 对象的权限，详情参考 [Permission](Permission)。 |

### 获取对象

### 保存对象

### 删除对象

### 设置对象权限

### 检查对象是否存在

