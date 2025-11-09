# AliuHook（基于 LSPlant 的 Java Xposed API）

> 仅实现 Xposed 的“方法 Hook”能力，旨在为 LSPlant 提供熟悉的 XposedBridge 风格 API。

- **项目名称**：AliuHook（仓库名：JavaXposedApiforLSPlant）
- **核心能力**：方法/构造函数 Hook、调用原始方法、分发回调；并提供若干增强的运行时工具
- **支持平台**：Android 5–15（API 21–35），ABI：armeabi-v7a / arm64-v8a / x86 / x86_64

---

## 1. 背景与特性

本项目将 LSPlant 的底层能力以 XposedAPI 的形式暴露给 Java 层使用，方便以 XposedBridge 的编程范式进行 Hook。

与原版 Xposed 相比：
- 仅实现“方法 Hook”相关 API，体量更小、依赖更简单
- 如需其它 Xposed API，可从原项目拷贝，通常只需极少改动即可兼容

在 `XposedBridge` 中提供了若干实用增强（native 实现）：
- `allocateInstance(Class<T>)`：在不调用构造函数的情况下分配实例
- `invokeConstructor(T instance, Constructor<S> ctor, Object... args)`：对已分配实例调用构造函数（与上者配合）
- `makeClassInheritable(Class<?>)`：移除 `final`，使类可被继承，并开放构造器可见性
- `deoptimizeMethod(Member)`：取消方法的内联优化，避免因 ART/R8 内联而无法 Hook
- `disableProfileSaver()`：禁用 Profile Saver，降低预编译导致的激进内联风险
- `disableHiddenApiRestrictions()`：解除 Hidden API 限制，方便访问内部接口

> ART/优化说明：如遇因为内联导致的 Hook 失效，可以先对调用方使用 `deoptimizeMethod`，或通过 `disableProfileSaver` 降低内联几率。

---

## 2. 目录结构

- `core/`：Android Library 模块
  - Java 层：`de.robv.android.xposed.*`（`XposedBridge`、`XC_MethodHook`、`XC_MethodReplacement` 等）
  - Native 层（JNI/CMake）：与 LSPlant / Dobby 交互，完成底层 Hook 与增强功能
- `example/`：演示 App 模块，展示 API 的基本用法

典型结构（截断展示）：

```
core/
  src/main/java/de/robv/android/xposed/
    XposedBridge.java
    XC_MethodHook.java
    XC_MethodReplacement.java
    callbacks/
      XCallback.java
      IXUnhook.java
  src/main/cpp/
    aliuhook.cpp, aliuhook.h
    invoke_constructor.*  hidden_api.*  profile_saver.*
    elf_img.*  CMakeLists.txt
example/
  src/main/java/com/aliucord/hook/example/MainActivity.java
```

---

## 3. 快速开始（以远程依赖方式集成）

添加仓库与依赖：

```gradle
repositories {
    maven("https://maven.aliucord.com/releases")
}

dependencies {
    // 可选：改为 main-SNAPSHOT 追随最新构建；或短 Git 提交哈希定版
    implementation "com.aliucord:Aliuhook:1.1.4"
}
```

开始 Hook（无需初始化）：

```java
XposedBridge.hookMethod(
    Activity.class.getDeclaredMethod("onCreate", Bundle.class),
    new XC_MethodHook() {
        @Override
        protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
            Log.d("TAG", "Activity " + param.thisObject + " 即将 onCreate");
        }
    }
);
```

更多便捷方法：
- `XposedBridge.hookAllMethods(Class<?>, String, XC_MethodHook)`：按名称批量 Hook 指定类声明的方法
- `XposedBridge.hookAllConstructors(Class<?>, XC_MethodHook)`：批量 Hook 构造函数
- `XposedBridge.invokeOriginalMethod(Member, Object thisObj, Object[] args)`：调用原始实现

---

## 4. 示例应用（example 模块）

`example` 中的 `MainActivity` 展示了基本用法：
- 点击按钮后，对 `getContent()` 先 `beforeHookedMethod` 篡改返回值，再在 `afterHookedMethod` 进行二次拼接
- 通过 `XposedBridge.invokeOriginalMethod(...)` 获取原始实现结果

运行示例：

```bash
# Windows PowerShell
./gradlew.bat :example:assembleDebug
```

---

## 5. 进阶能力与注意事项

- **禁用 Hidden API 限制**：`XposedBridge.disableHiddenApiRestrictions()`
- **禁用 Profile Saver**：`XposedBridge.disableProfileSaver()`，降低 AOT/内联对 Hook 的影响
- **去 final 便于继承**：`XposedBridge.makeClassInheritable(Foo.class)`
- **避免内联导致不可 Hook**：对调用方使用 `XposedBridge.deoptimizeMethod(member)`
- **无构造分配与延迟调用构造**：`allocateInstance` + `invokeConstructor`

提示：若仍遇到因优化导致的 Hook 失效，可清理 `/data/misc/profiles/cur/0/<package>/primary.prof` 后重试（需相应环境权限）。

---

## 6. 构建与开发环境

- Android Gradle Plugin：8.11.0
- compileSdk/targetSdk：36
- Java：JDK 11
- CMake：3.28.0+
- NDK：29.0.13599879（r28+ 默认 16KiB 页面对齐）

常用命令：

```bash
# 构建核心库（AAR）
./gradlew.bat :core:assembleRelease

# 构建示例 App
./gradlew.bat :example:assembleDebug
```

说明：
- `core` 模块在打包 `release` AAR 时，已自动将 `buildDexRelease` 产物（D8 dex）并入，便于外部消费
- 本仓库默认使用 `maven.aliucord.com` 作为发布/消费仓库

---

## 7. 作为本地模块集成（可选）

若将本仓库作为子工程引入：

1) 在根 `settings.gradle.kts` 中 `include(":core")`
2) 在你的 App `build.gradle.kts` 中：

```gradle
dependencies {
    implementation(project(":core"))
}
```

---

## 8. 发布（维护者）

`core/build.gradle.kts` 已配置发布到 releases 与 snapshots 仓库：
- Releases：`MAVEN_RELEASE_USERNAME` / `MAVEN_RELEASE_PASSWORD`
- Snapshots：`MAVEN_USERNAME` / `MAVEN_PASSWORD`

发布命令（示例）：

```bash
./gradlew.bat :core:publish
```

---

## 9. 兼容性与限制

- 仅提供 Xposed 的“方法 Hook”相关能力；其它 API 可按需从原 Xposed 拷贝
- 在经常被内联/折叠的关键路径上使用 Hook 时，建议：
  - 先 `deoptimizeMethod` 调用方；或
  - `disableProfileSaver`，并在必要时清理 profile 文件
- 避免在极早期/多进程初始化路径中注入可能产生的副作用

---

## 10. 致谢

- [LSPlant](https://github.com/LSPosed/LSPlant)
- [Dobby](https://github.com/LSPosed/Dobby)（轻量多平台多架构 Hook 框架）
- [Pine](https://github.com/canyie/Pine)（ElfImg 解析参考）
- [Original Xposed API](https://github.com/rovo89/XposedBridge)

---

## 11. 许可证

- 本仓库采用开源许可证，详见根目录 `LICENSE`
- 源于 Xposed 的内容遵循其原始许可（Apache-2.0）

---

## 12. 参考 API（快速索引）

- `de.robv.android.xposed.XposedBridge`
  - `hookMethod(Member, XC_MethodHook)`
  - `hookAllMethods(Class<?>, String, XC_MethodHook)`
  - `hookAllConstructors(Class<?>, XC_MethodHook)`
  - `invokeOriginalMethod(Member, Object, Object[])`
  - `allocateInstance(Class<T>)`
  - `invokeConstructor(T, Constructor<S>, Object...)`
  - `makeClassInheritable(Class<?>)`
  - `deoptimizeMethod(Member)`
  - `disableProfileSaver()` / `disableHiddenApiRestrictions()`
- `de.robv.android.xposed.XC_MethodHook`
  - `beforeHookedMethod(...)` / `afterHookedMethod(...)`
  - `MethodHookParam`：`thisObject`、`args`、`setResult`、`setThrowable`、`getResultOrThrowable`
- `de.robv.android.xposed.XC_MethodReplacement`
  - 完全替换原方法的便捷基类

如需更多上下文，可直接阅读 `core/src/main/java/de/robv/android/xposed/` 及 `core/src/main/cpp/` 源码。


