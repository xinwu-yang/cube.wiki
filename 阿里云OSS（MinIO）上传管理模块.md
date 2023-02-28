### 引入依赖

```xml
<dependency>
    <groupId>com.tievd.cube</groupId>
    <artifactId>cube-system-oss</artifactId>
</dependency>
```

### 配置参数

```yaml
#阿里云oss存储配置
cube:
  oss:
    endpoint: oss-cn-beijing.aliyuncs.com
    accessKey: ??
    secretKey: ??
    bucketName: jeecgos
    staticDomain: ??
  # minio文件上传
  minio:
    url: http://25.30.9.158:9011
    name: minioadmin
    password: minioadmin
    bucket: test
```

### 导入数据库表

> 克隆 [cube-db](http://125.71.201.11:9004/cube/cube-db)

```
├─cube-db
│  ├─cube-system-modules (业务模块脚本)
│  │  ├─cube-system-oss.sql (quartz定时任务相关表)
```

### 授权菜单

菜单路径：【常见案例】-》【对象存储】