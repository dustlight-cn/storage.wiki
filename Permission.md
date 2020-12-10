* [简介](#简介)
* [常量](#常量)
* [静态方法](#静态方法)
  * [是否可读](#是否可读)
  * [是否可写](#是否可读)
  * [生成权限](#生成权限)

## 简介
**Permission** 类提供一些静态常量与静态方法来帮助权限的生成与判断。

## 常量
| 常量名 | 值 | 描述 |
| ---- | ---- | ---- |
| READABLE | 1 | 只读 |
| WRITABLE | 2 | 只写 |
| PRIVATE | 0 | 不可读写 |
| PUBLIC | 3 | 可读可写 |
> 注意：权限值的意义对于不同 [Storage](Storage) 的实现可能有不同的意义。

## 方法
### 是否可读
> 判断一个权限数值是否可读。
```java
boolean isReadable(int value)
```
参数解释：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| value | int | 权限数值 |

### 是否可写
> 判断一个权限数值是否可写。
```java
boolean isWritable(int value)
```
参数解释：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| value | int | 权限数值 |

### 生成权限
> 根据参数生成一个权限数值。
```java
int compute(boolean readable, boolean writable)
```
参数解释：
| 参数名 | 类型 | 描述 |
| ---- | ---- | ---- |
| readable | boolean | 是否可读 |
| writable| boolean | 是否可写 |
