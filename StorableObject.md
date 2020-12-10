* [简介](#简介)
* [方法](#方法)
  * [获取 Key](#获取 Key)
  * [获取输入流](#获取输入流])
  * [获取输出流](#获取输出流])
  * [获取对象权限](#获取对象权限])

## 简介
**StorableObject** 由 [Storage](Storage) 的实现类所创建，提供输入输出流。

## 方法
### 获取 Key
> 创建对象的 Key 。
```java
String getKey();
```

### 获取输入流
> 创建对象的输入流。
```java
InputStream getInputStream() throws IOException;
```

### 获取输出流
> 创建对象的输出流。
```java
OutputStream getOutputStream() throws IOException;
```

### 获取对象权限
> 创建对象的[权限](Permission)。
```java
int getPermission();
```

