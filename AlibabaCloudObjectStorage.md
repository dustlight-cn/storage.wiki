## 简介
**Alibaba-Cloud-Object-Storage**是**Storage**项目的云存储实现，基于 [阿里云对象储存服务(OSS)](https://www.aliyun.com/product/oss) 。
它为Spring Boot项目提供方便的数据存储服务，并且可以生成上传，下载以及删除URL以提供客户端访问来避免本地IO。

## 集成
将依赖添加到Maven项目中：
```xml
<dependency>
    <groupId>cn.dustlight.storage</groupId>
    <artifactId>alibaba-cloud-object-storage</artifactId>
    <version>0.0.4</version>
</dependency>
```

## 配置
application.yaml:
```yaml
dustlight:
  storage:
    alibaba:
      oss:
        access-key-id: YOUR_ACCESS_KEY_ID
        secret-access-key: YOUR_SECRET_ACCESS_KEY
        bucket: YOUR_BUCKET_NAME
        endpoint: YOUR_BUCKET_ENDPOINT
```

或者

application.properties: 
```properties
dustlight.storage.alibaba.oss.access-key-id=YOUR_ACCESS_KEY_ID
dustlight.storage.alibaba.oss.secret-access-key=YOUR_SECRET_ACCESS_KEY
dustlight.storage.alibaba.oss.bucket=YOUR_BUCKET_NAME
dustlight.storage.alibaba.oss.endpoint=YOUR_BUCKET_ENDPOINT
```

## 使用方法

AlibabaCloudObjectStorage 与 TencentCloudObjectStorage 类似，请参考 [腾讯云对象储存使用方法](TencentCloudObjectStorage#使用方法)。