# Android 项目现代化迁移指南

## 📋 概述

本指南记录了从 Eclipse/Ant 构建系统迁移到 Gradle 构建系统，以及从旧版 Android API 升级到现代 Android 平台的过程。

## ✅ 已完成的更新

### 1. 构建系统迁移

#### 新增文件
- ✅ `build.gradle` (项目根目录)
- ✅ `settings.gradle`
- ✅ `gradle.properties`
- ✅ `baby/build.gradle` (应用模块)
- ✅ `baby/proguard-rules.pro`
- ✅ `.gitignore`

#### Android 版本升级
- **minSdkVersion**: 8 (Android 2.2) → **21 (Android 5.0)**
- **targetSdkVersion**: 8 → **33 (Android 13)**
- **compileSdkVersion**: **33**

✨ 现在符合 Google Play 的最低要求！

### 2. 依赖库更新

#### 已移除的过时 JAR 包
以下库不再需要手动管理，已由 Gradle 依赖替代：

| 旧库 | 新库 | 版本 |
|------|------|------|
| commons-httpclient-3.1.jar | httpclient-android | 4.3.5.1 |
| httpmime-4.1.3.jar | httpmime | 4.5.14 |
| commons-logging-1.1.jar | 已移除（使用 Android Log） | - |
| commons-codec.jar | commons-codec | 1.16.0 |

#### 新增依赖
```gradle
// AndroidX 核心库
implementation 'androidx.appcompat:appcompat:1.6.1'

// OkHttp - 现代化的 HTTP 客户端
implementation 'com.squareup.okhttp3:okhttp:4.12.0'

// Apache HttpClient 4.x (兼容方案)
implementation 'org.apache.httpcomponents:httpclient-android:4.3.5.1'
implementation 'org.apache.httpcomponents:httpmime:4.5.14'

// Commons Codec
implementation 'commons-codec:commons-codec:1.16.0'
```

### 3. AndroidManifest.xml 更新

#### 权限变更
- ❌ **移除**: `READ_LOGS` 权限（API 16+ 已废弃）
- ✅ **保留**: 其他权限（需要适配运行时权限）

#### 应用配置新增
```xml
android:usesCleartextTraffic="true"           <!-- 允许 HTTP 流量 -->
android:requestLegacyExternalStorage="true"   <!-- 兼容存储访问 -->
android:networkSecurityConfig="@xml/network_security_config"  <!-- 网络安全配置 -->
```

### 4. 网络安全配置
新增 `baby/res/xml/network_security_config.xml` 文件，配置了网络安全策略。

---

## ⚠️ 需要手动处理的代码迁移

### 🔧 关键文件: `baby/src/com/keju/baby/internet/HttpClient.java`

该文件混合使用了：
1. **Apache Commons HttpClient 3.x** (第 17-22 行) - 用于文件上传
2. **标准 HttpURLConnection** - 用于普通 GET/POST 请求

#### 需要更新的方法

##### 1. `multPartURL()` 方法（第 115-149 行和 151-189 行）

**当前实现**：使用 Apache Commons HttpClient 3.x 的 `PostMethod` 和 `MultipartRequestEntity`

**迁移选项 A - 使用 OkHttp（推荐）**：

```java
import okhttp3.MediaType;
import okhttp3.MultipartBody;
import okhttp3.OkHttpClient;
import okhttp3.Request;
import okhttp3.RequestBody;

public Response multPartURL(String url, PostParameter[] params, ImageItem item) throws SystemException {
    try {
        OkHttpClient client = new OkHttpClient.Builder()
            .connectTimeout(connectionTimeout, TimeUnit.MILLISECONDS)
            .readTimeout(readTimeout, TimeUnit.MILLISECONDS)
            .build();

        MultipartBody.Builder builder = new MultipartBody.Builder()
            .setType(MultipartBody.FORM);

        // 添加文本参数
        if (params != null) {
            for (PostParameter param : params) {
                builder.addFormDataPart(param.getName(), param.getValue());
            }
        }

        // 添加图片
        RequestBody fileBody = RequestBody.create(
            MediaType.parse(item.getImageType()),
            item.getContent()
        );
        builder.addFormDataPart("file", item.getName(), fileBody);

        Request request = new Request.Builder()
            .url(url)
            .post(builder.build())
            .build();

        okhttp3.Response okResponse = client.newCall(request).execute();

        Response response = new Response();
        response.setResponseAsString(okResponse.body().string());
        response.setStatusCode(okResponse.code());

        return response;
    } catch (Exception ex) {
        throw new SystemException(ex.getMessage(), ex, -1);
    }
}
```

**迁移选项 B - 使用 Apache HttpClient 4.x**：

```java
import org.apache.http.client.methods.CloseableHttpResponse;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.entity.mime.MultipartEntityBuilder;
import org.apache.http.entity.mime.content.ByteArrayBody;
import org.apache.http.entity.mime.content.StringBody;
import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.impl.client.HttpClients;
import org.apache.http.util.EntityUtils;

public Response multPartURL(String url, PostParameter[] params, ImageItem item) throws SystemException {
    CloseableHttpClient client = HttpClients.createDefault();
    HttpPost httpPost = new HttpPost(url);

    try {
        MultipartEntityBuilder builder = MultipartEntityBuilder.create();

        // 添加文本参数
        if (params != null) {
            for (PostParameter param : params) {
                builder.addPart(param.getName(),
                    new StringBody(param.getValue(), ContentType.TEXT_PLAIN));
            }
        }

        // 添加文件
        builder.addPart("file",
            new ByteArrayBody(item.getContent(),
                ContentType.create(item.getImageType()),
                item.getName()));

        httpPost.setEntity(builder.build());

        CloseableHttpResponse httpResponse = client.execute(httpPost);

        Response response = new Response();
        response.setResponseAsString(EntityUtils.toString(httpResponse.getEntity()));
        response.setStatusCode(httpResponse.getStatusLine().getStatusCode());

        return response;
    } catch (Exception ex) {
        throw new SystemException(ex.getMessage(), ex, -1);
    } finally {
        try {
            client.close();
        } catch (IOException e) {
            // ignore
        }
    }
}
```

##### 2. 更新导入语句

**删除**：
```java
import org.apache.commons.httpclient.methods.PostMethod;
import org.apache.commons.httpclient.methods.multipart.FilePart;
import org.apache.commons.httpclient.methods.multipart.MultipartRequestEntity;
import org.apache.commons.httpclient.methods.multipart.Part;
import org.apache.commons.httpclient.methods.multipart.PartBase;
import org.apache.commons.httpclient.methods.multipart.StringPart;
import org.apache.http.Header;
```

**添加**（根据选择的方案）：
- 方案 A (OkHttp): 见上方代码示例
- 方案 B (HttpClient 4.x): 见上方代码示例

---

## 🚀 如何使用新的构建系统

### 1. 安装 Gradle Wrapper（推荐）

```bash
# 在项目根目录运行
gradle wrapper --gradle-version 8.0
```

或者手动创建 wrapper：
```bash
# 确保你已安装 Gradle
gradle wrapper
```

### 2. 构建项目

```bash
# 清理项目
./gradlew clean

# 编译 Debug 版本
./gradlew assembleDebug

# 编译 Release 版本
./gradlew assembleRelease

# 安装到设备
./gradlew installDebug
```

### 3. Android Studio 导入

1. 打开 Android Studio
2. 选择 "Open an Existing Project"
3. 选择项目根目录（包含 `build.gradle` 的目录）
4. 等待 Gradle 同步完成

---

## 📱 运行时权限适配

由于 minSdkVersion 提升到 21，但 targetSdkVersion 是 33，需要处理以下**运行时权限**：

### 需要适配的权限（API 23+）

```java
// 示例代码：请求权限
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
    if (checkSelfPermission(Manifest.permission.READ_PHONE_STATE)
            != PackageManager.PERMISSION_GRANTED) {
        requestPermissions(
            new String[]{Manifest.permission.READ_PHONE_STATE},
            REQUEST_CODE_PHONE_STATE
        );
    }
}
```

需要在代码中添加运行时权限请求的权限：
- ✅ `READ_PHONE_STATE`
- ✅ `WRITE_EXTERNAL_STORAGE` (API 29+ 需要特殊处理)
- ✅ `ACCESS_FINE_LOCATION`/`ACCESS_COARSE_LOCATION` (如果使用)

---

## 🔒 安全性改进建议

### 1. 网络通信安全
- ⚠️ 当前配置允许 HTTP 流量 (`cleartextTrafficPermitted="true"`)
- 📝 **建议**: 尽快迁移到 HTTPS
- 📝 **生产环境**: 修改 `network_security_config.xml`，禁用 HTTP

### 2. 存储权限
- ⚠️ 当前使用 `requestLegacyExternalStorage="true"` (兼容模式)
- 📝 **建议**: 迁移到 Scoped Storage (API 30+)

### 3. 友盟 SDK 更新
- ⚠️ 当前使用旧版本 JAR 包
- 📝 **建议**: 访问 [友盟官网](https://www.umeng.com/) 获取最新版本
- 📝 **建议**: 使用 Maven 依赖方式集成

---

## 📦 清理旧文件

完成迁移后，可以删除以下文件：

```bash
# Eclipse 相关
baby/.settings/
baby/project.properties

# 旧的 JAR 包（已由 Gradle 管理）
baby/libs/commons-httpclient-3.1.jar
baby/libs/httpmime-4.1.3.jar
baby/libs/commons-logging-1.1.jar
baby/libs/commons-codec.jar
# baby/libs/umeng_sdk.jar  # 保留，等待更新到最新版
```

⚠️ **注意**: 删除前请确保已完成代码迁移并测试通过！

---

## ✅ 迁移检查清单

- [x] 创建 Gradle 构建文件
- [x] 更新 Android SDK 版本
- [x] 更新依赖库
- [x] 更新 AndroidManifest.xml
- [x] 创建网络安全配置
- [ ] 更新 HttpClient.java 的文件上传方法
- [ ] 适配运行时权限
- [ ] 测试所有网络请求功能
- [ ] 测试文件上传功能
- [ ] 更新友盟 SDK
- [ ] 完整的回归测试
- [ ] 清理旧文件

---

## 🆘 常见问题

### Q1: 编译时找不到 Apache HttpClient 类？
**A**: 确保 `baby/build.gradle` 中包含了 `httpclient-android` 和 `httpmime` 依赖。

### Q2: 运行时崩溃，提示权限错误？
**A**: 需要在代码中添加运行时权限请求逻辑（参见"运行时权限适配"章节）。

### Q3: 网络请求失败，提示 CLEARTEXT communication not permitted？
**A**: 检查 `network_security_config.xml` 配置是否正确，确保 `cleartextTrafficPermitted="true"`。

### Q4: Gradle 同步失败？
**A**:
- 检查网络连接
- 尝试使用国内镜像（在 `build.gradle` 中配置）
- 清理 Gradle 缓存：`./gradlew clean --refresh-dependencies`

---

## 📚 参考资源

- [Android 开发者文档 - Gradle 构建](https://developer.android.com/studio/build)
- [OkHttp 官方文档](https://square.github.io/okhttp/)
- [Apache HttpClient 4.x 文档](https://hc.apache.org/httpcomponents-client-4.5.x/)
- [Android 运行时权限指南](https://developer.android.com/training/permissions/requesting)
- [网络安全配置](https://developer.android.com/training/articles/security-config)

---

## 📝 版本历史

- **2025-11-05**: 初始迁移完成
  - 创建 Gradle 构建系统
  - 更新 Android API 版本
  - 更新依赖库配置
  - 更新 AndroidManifest.xml
  - 创建网络安全配置

---

## 👥 需要帮助？

如果在迁移过程中遇到问题，可以：
1. 查看本文档的"常见问题"章节
2. 参考 Android 官方文档
3. 在项目仓库提交 Issue

---

**祝迁移顺利！** 🎉
