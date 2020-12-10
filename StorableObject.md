* [简介](#简介)
* [方法](#方法)
  * [获取Key](#获取Key)
  * [获取输入流](#获取输入流])
  * [获取输出流](#获取输出流])
  * [获取对象权限](#获取对象权限])

## 简介
**StorableObject** 是被存储与被管理的对象，由 [Storage](Storage) 的实现类所创建，它提供输入流与输出流的获取等。

## 方法
### 获取Key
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

