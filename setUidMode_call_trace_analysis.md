# setUidMode 调用路径分析

## 完整调用链

```
Handler.dispatchMessage()
  ↓
PooledLambda.run()
  ↓
PermissionPolicyService.resetAppOpPermissionsIfNotRequestedForUid(uid)  
  ↓ (第767行附近)
AppOpsManagerInternal.setUidModeFromPermissionPolicy(appOpCode, uid, defaultAppOpMode, mAppOpsCallback)
  ↓
AppOpsService$AppOpsManagerInternalImpl.setUidModeFromPermissionPolicy()
  ↓
AppOpsService.setUidMode(code, uid, mode, permissionPolicyCallback)
```

## 关键代码位置

### 1. 触发入口（3个触发点）

#### 触发点1：App Ops 变化监听
**文件位置**: PermissionPolicyService.java (约第223-232行)
```java
mAppOpsCallback = new IAppOpsCallback.Stub() {
    public void opChanged(int op, int uid, String packageName, String persistentDeviceId) {
        if (!Objects.equals(persistentDeviceId,
                VirtualDeviceManager.PERSISTENT_DEVICE_ID_DEFAULT) || uid < 0) {
            return;
        }
        synchronizeUidPermissionsAndAppOpsAsync(uid);
        resetAppOpPermissionsIfNotRequestedForUidAsync(uid);  // ← 触发点
    }
};
```

#### 触发点2：包变化监听 - onPackageChanged
**文件位置**: PermissionPolicyService.java (约第206-215行)
```java
@Override
public void onPackageChanged(String packageName, int appId) {
    final int[] userIds = LocalServices.getService(UserManagerInternal.class)
            .getUserIds();
    for (final int userId : userIds) {
        if (isStarted(userId)) {
            final int uid = UserHandle.getUid(userId, appId);
            synchronizeUidPermissionsAndAppOps(uid);
            resetAppOpPermissionsIfNotRequestedForUid(uid);  // ← 触发点
        }
    }
}
```

#### 触发点3：包移除监听 - onPackageRemoved
**文件位置**: PermissionPolicyService.java (约第218-227行)
```java
@Override
public void onPackageRemoved(String packageName, int appId) {
    final int[] userIds = LocalServices.getService(UserManagerInternal.class)
            .getUserIds();
    for (final int userId : userIds) {
        if (isStarted(userId)) {
            final int uid = UserHandle.getUid(userId, appId);
            resetAppOpPermissionsIfNotRequestedForUid(uid);  // ← 触发点
        }
    }
}
```

### 2. 异步调度层
**文件位置**: PermissionPolicyService.java (约第726-737行)
```java
private void resetAppOpPermissionsIfNotRequestedForUidAsync(int uid) {
    Slog.i(LOG_TAG, "resetAppOpPermissionsIfNotRequestedForUidAsync：uid=" + uid);
    if (isStarted(UserHandle.getUserId(uid))) {
        synchronized (mLock) {
            if (!mIsUidResetScheduled.get(uid)) {
                mIsUidResetScheduled.put(uid, true);
                // 通过 PermissionThread 的 Handler 异步执行
                PermissionThread.getHandler().sendMessage(PooledLambda.obtainMessage(
                        PermissionPolicyService::resetAppOpPermissionsIfNotRequestedForUid,
                        this, uid));  // ← 发送异步消息
            }
        }
    }
}
```

### 3. 核心执行方法（**第767行就在这里**）
**文件位置**: PermissionPolicyService.java (约第739-782行)
```java
private void resetAppOpPermissionsIfNotRequestedForUid(int uid) {
    synchronized (mLock) {
        mIsUidResetScheduled.delete(uid);
    }

    final Context context = getContext();
    final PackageManager userPackageManager = getUserContext(context,
            UserHandle.getUserHandleForUid(uid)).getPackageManager();
    final String[] packageNames = userPackageManager.getPackagesForUid(uid);
    if (packageNames == null || packageNames.length == 0) {
        return;
    }

    // 收集该 UID 下所有包请求的权限
    final ArraySet<String> requestedPermissions = new ArraySet<>();
    for (String packageName : packageNames) {
        final PackageInfo packageInfo;
        try {
            packageInfo = userPackageManager.getPackageInfo(packageName, GET_PERMISSIONS);
        } catch (NameNotFoundException e) {
            continue;
        }
        if (packageInfo == null || packageInfo.requestedPermissions == null) {
            continue;
        }
        Collections.addAll(requestedPermissions, packageInfo.requestedPermissions);
    }

    final AppOpsManager appOpsManager = context.getSystemService(AppOpsManager.class);
    final AppOpsManagerInternal appOpsManagerInternal = LocalServices.getService(
            AppOpsManagerInternal.class);
    final int appOpPermissionsSize = mAppOpPermissions.size();
    
    // 遍历所有需要检查的 AppOp 权限
    for (int i = 0; i < appOpPermissionsSize; i++) {
        final String appOpPermission = mAppOpPermissions.get(i);

        // 如果该权限未被请求，则重置对应的 AppOp
        if (!requestedPermissions.contains(appOpPermission)) {
            final int appOpCode = AppOpsManager.permissionToOpCode(appOpPermission);
            final int defaultAppOpMode = AppOpsManager.opToDefaultMode(appOpCode);
            for (String packageName : packageNames) {
                final int appOpMode = appOpsManager.unsafeCheckOpRawNoThrow(appOpCode, uid,
                        packageName);
                if (appOpMode != defaultAppOpMode) {
                    // ← ← ← 第767行：调用 setUidModeFromPermissionPolicy
                    appOpsManagerInternal.setUidModeFromPermissionPolicy(appOpCode, uid,
                            defaultAppOpMode, mAppOpsCallback);
                    appOpsManagerInternal.setModeFromPermissionPolicy(appOpCode, uid,
                            packageName, defaultAppOpMode, mAppOpsCallback);
                }
            }
        }
    }
}
```

## 方法功能说明

### resetAppOpPermissionsIfNotRequestedForUid 的作用

这个方法的核心逻辑是：
1. 获取指定 UID 下所有包请求的权限列表
2. 遍历预定义的 AppOp 权限列表（`mAppOpPermissions`）
3. **对于未被请求的 AppOp 权限，将其对应的 AppOp 重置为默认模式**
4. 这是一种权限清理机制，确保应用只能使用它在 manifest 中声明的权限

### mAppOpPermissions 列表的来源

**文件位置**: PermissionPolicyService.java (约第243-272行)
```java
final List<PermissionInfo> appOpPermissionInfos =
        mPermissionManagerInternal.getAllPermissionsWithProtectionFlags(
                PermissionInfo.PROTECTION_FLAG_APPOP);
mAppOpPermissions = new ArrayList<>();
final int appOpPermissionInfosSize = appOpPermissionInfos.size();
for (int i = 0; i < appOpPermissionInfosSize; i++) {
    final PermissionInfo appOpPermissionInfo = appOpPermissionInfos.get(i);

    switch (appOpPermissionInfo.name) {
        case Manifest.permission.ACCESS_NOTIFICATIONS:
        case Manifest.permission.MANAGE_IPSEC_TUNNELS:
            continue;
        case Manifest.permission.REQUEST_INSTALL_PACKAGES:
            // Settings 允许用户控制，不重置
            continue;
        default:
            final int appOpCode = AppOpsManager.permissionToOpCode(
                    appOpPermissionInfo.name);
            if (appOpCode != OP_NONE) {
                mAppOpPermissions.add(appOpPermissionInfo.name);
                try {
                    appOpsService.startWatchingMode(appOpCode, null, mAppOpsCallback);
                } catch (RemoteException e) {
                    Slog.wtf(LOG_TAG, "Cannot set up app-ops listener", e);
                }
            }
    }
}
```

## 实际触发场景分析

根据你的堆栈信息，这次调用很可能是由以下场景触发的：

### 场景1：AppOp 模式变化（最可能）
- 某个应用的 AppOp 模式被修改（通过设置、adb 命令或系统服务）
- `mAppOpsCallback.opChanged()` 被回调
- 触发 `resetAppOpPermissionsIfNotRequestedForUidAsync()`

### 场景2：应用安装/更新
- 应用被安装或更新
- `PackageListObserver.onPackageChanged()` 被回调
- 触发 `resetAppOpPermissionsIfNotRequestedForUid()`

### 场景3：应用卸载
- 应用被卸载
- `PackageListObserver.onPackageRemoved()` 被回调
- 触发 `resetAppOpPermissionsIfNotRequestedForUid()`

## 调试建议

### 1. 添加更详细的日志
在 `resetAppOpPermissionsIfNotRequestedForUid` 方法开头添加：

```java
private void resetAppOpPermissionsIfNotRequestedForUid(int uid) {
    synchronized (mLock) {
        mIsUidResetScheduled.delete(uid);
    }
    
    // 添加调试日志
    Slog.i(LOG_TAG, "resetAppOpPermissionsIfNotRequestedForUid called for uid=" + uid);
    Slog.i(LOG_TAG, "Stack trace caller info:");
    for (StackTraceElement element : Thread.currentThread().getStackTrace()) {
        Slog.i(LOG_TAG, "  at " + element.toString());
    }
    
    // ... 原有代码
}
```

### 2. 在第767行前添加详细日志
```java
if (appOpMode != defaultAppOpMode) {
    Slog.i(LOG_TAG, "Resetting appOp for uid=" + uid 
            + ", packageName=" + packageName
            + ", permission=" + appOpPermission
            + ", appOpCode=" + appOpCode
            + ", currentMode=" + appOpMode
            + ", defaultMode=" + defaultAppOpMode);
    
    appOpsManagerInternal.setUidModeFromPermissionPolicy(appOpCode, uid,
            defaultAppOpMode, mAppOpsCallback);
    // ...
}
```

### 3. 监控触发源
在三个触发点添加日志，标记触发来源：

```java
// 在 mAppOpsCallback.opChanged 中
Slog.i(LOG_TAG, "Trigger source: AppOps changed, op=" + op + ", uid=" + uid 
        + ", pkg=" + packageName);

// 在 onPackageChanged 中
Slog.i(LOG_TAG, "Trigger source: Package changed, pkg=" + packageName 
        + ", uid=" + uid);

// 在 onPackageRemoved 中  
Slog.i(LOG_TAG, "Trigger source: Package removed, pkg=" + packageName 
        + ", uid=" + uid);
```

## 总结

**第767行的精确位置**是在 `resetAppOpPermissionsIfNotRequestedForUid()` 方法中的双重 for 循环内部，调用：
```java
appOpsManagerInternal.setUidModeFromPermissionPolicy(appOpCode, uid,
        defaultAppOpMode, mAppOpsCallback);
```

这行代码的作用是：**当检测到某个 UID 的应用没有在 manifest 中请求某个 AppOp 权限时，将该权限的 AppOp 模式重置为默认值**。

这是 Android 权限策略服务的一个重要安全机制，防止应用在未声明权限的情况下仍然保持非默认的 AppOp 状态。
