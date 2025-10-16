# Android 13 vs 16 权限差异分析

## PACKAGE_USAGE_STATS 权限定义对比

### 可能的差异点

#### 1. ProtectionLevel 变化
```xml
<!-- 假设的 Android 13 -->
<permission android:name="android.permission.PACKAGE_USAGE_STATS"
    android:protectionLevel="signature|privileged|development|appop" />

<!-- 假设的 Android 16（可能新增标志）-->
<permission android:name="android.permission.PACKAGE_USAGE_STATS"
    android:protectionLevel="signature|privileged|development|appop|role" />
```

如果Android 16新增了`role`或其他标志，可能改变了权限行为。

#### 2. 排除列表的差异

需要检查Android 13和16的PermissionPolicyService中switch语句是否有差异：

**Android 13:**
```java
switch (appOpPermissionInfo.name) {
    case Manifest.permission.ACCESS_NOTIFICATIONS:
    case Manifest.permission.MANAGE_IPSEC_TUNNELS:
        continue;
    case Manifest.permission.REQUEST_INSTALL_PACKAGES:
        continue;
    case Manifest.permission.PACKAGE_USAGE_STATS:  // ← 可能存在？
        continue;
    default:
        // 监听
}
```

**Android 16:**
```java
switch (appOpPermissionInfo.name) {
    case Manifest.permission.ACCESS_NOTIFICATIONS:
    case Manifest.permission.MANAGE_IPSEC_TUNNELS:
        continue;
    case Manifest.permission.REQUEST_INSTALL_PACKAGES:
        continue;
    // PACKAGE_USAGE_STATS 不在这里！
    default:
        // 监听
}
```

## 验证方法

### 方法 1：查看 AndroidManifest.xml
```bash
# Android 13
cd android-13.0.0_r1
cat frameworks/base/core/res/AndroidManifest.xml | grep -A2 "PACKAGE_USAGE_STATS"

# Android 16
cd android-16.0.0_r1
cat frameworks/base/core/res/AndroidManifest.xml | grep -A2 "PACKAGE_USAGE_STATS"
```

### 方法 2：查看完整的 PermissionPolicyService
比对两个版本中 `onStart()` 方法的完整代码，特别是switch语句部分。

### 方法 3：运行时检查
```java
// 在设备上运行
PermissionInfo info = context.getPackageManager()
    .getPermissionInfo("android.permission.PACKAGE_USAGE_STATS", 0);
Log.d("Test", "protectionLevel=" + info.protectionLevel);
Log.d("Test", "flags=" + Integer.toBinaryString(info.protectionLevel));
```

## 结论

如果Android 13的switch中包含了对PACKAGE_USAGE_STATS的排除，
那么：
1. ✅ Android 13不会监听OP_GET_USAGE_STATS的变化
2. ✅ 直接setMode不会触发回调
3. ✅ 权限不会被同步改回DEFAULT

这完美解释了您观察到的现象！
