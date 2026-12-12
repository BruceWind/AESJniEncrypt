<div align="center">

# AESJniEncrypt — Android NDK / JNI 原生加密与安全加固方案

**基于 [libsodium](https://github.com/jedisct1/libsodium)（ChaCha20-Poly1305）的 Android JNI 高安全加密库，集成 APK 签名校验、OLLVM Native 代码混淆、反动态调试与模拟器检测。**

[![Platform](https://img.shields.io/badge/Platform-Android%20NDK%20%2F%20JNI-3DDC84?logo=android&logoColor=white)](https://developer.android.com/ndk)
[![Algorithm](https://img.shields.io/badge/Cipher-ChaCha20--Poly1305%20(libsodium)-blue)](https://doc.libsodium.org/)
[![GitHub Stars](https://img.shields.io/github/stars/BruceWind/AESJniEncrypt?style=social)](https://github.com/BruceWind/AESJniEncrypt/stargazers)
[![GitHub Issues](https://img.shields.io/github/issues/BruceWind/AESJniEncrypt)](https://github.com/BruceWind/AESJniEncrypt/issues)
[![License](https://img.shields.io/badge/License-996.ICU-red)](./LICENSE_CN)

[English](./README.md) | **简体中文**

</div>

---

> **关于 AES 算法的说明：** 本项目已弃用早期 NDK AES 实现，全面迁移至基于 `libsodium` 的 **ChaCha20-Poly1305** 认证加密（AEAD），在移动端 ARM 架构下性能更佳。如果您仍需要 **Android JNI AES 加密**版本，请检出 tag：[v2.2](https://github.com/BruceWind/AESJniEncrypt/releases/tag/v2.2)。

## 目录

- [为什么选择 AESJniEncrypt？](#为什么选择-aesjniencrypt)
- [核心安全特性](#核心安全特性)
- [快速开始：编译与运行](#快速开始编译与运行)
- [项目集成指南](#项目集成指南)
- [SO 代码混淆（OLLVM）与包体积影响](#so-代码混淆ollvm与包体积影响)
- [安全建议与常见问题（FAQ）](#安全建议与常见问题faq)
- [隐私与合规说明](#隐私与合规说明)
- [参与贡献与贡献者](#参与贡献与贡献者)
- [鸣谢与开源协议](#鸣谢与开源协议)

---

## 为什么选择 AESJniEncrypt？

在 Android 应用中，直接将加密算法或密钥写在 Java/Kotlin 层极易被反编译（如 JADX、Apktool）破解。**AESJniEncrypt** 将核心加解密逻辑与安全校验下沉至 **Android NDK / JNI**（C/C++ `.so` 动态库），通过多层防护显著提升静态逆向、动态调试与二次打包的攻击成本：

- **更适合移动端的加密算法：** 采用 **ChaCha20-Poly1305 AEAD**（与移动端 **TLS 1.3** 协议一致），在 ARM CPU 上具备卓越的软件加解密性能。
- **纵深防御体系：** 结合 `JNI_OnLoad` 动态注册、APK 签名校验、Obfuscator-LLVM（OLLVM）指令混淆、反调试以及运行时模拟器拦截，提供完整的 Native 层安全防护实践。

---

## 核心安全特性

- [x] **ChaCha20-Poly1305 加密（libsodium）：** 使用 `crypto_aead_chacha20poly1305` 替代性能较差的 NDK AES 实现，对移动端 ARM 架构 CPU 性能更友好。
- [x] **JNI_OnLoad 隐藏原生函数：** 通过 `JNI_OnLoad` 动态注册 JNI 方法，避免在 `.so` 符号表中直接暴露 `Java_*` 函数名。
- [x] **APK 签名校验（防二次打包）：** 在 Native 层校验当前应用的包名与签名 Hash，防止攻击者重打包 APK 或直接抽取 `.so` 调用你的 JNI 加密方法。
- [x] **Native 层密钥隐藏：** 通过 C 函数动态组装获取密钥，增加逆向分析难度。（*注：早期将 Key 存放在自定义符号表并隐藏字符表的方案已废弃，详见 [Issue #5](https://github.com/BruceWind/AESJniEncrypt/issues/5)。生产环境建议将密钥拆分为多段分散在多个 C 文件中，运行时再拼接还原。*）
- [x] **Obfuscator-LLVM（OLLVM）代码混淆：** 对 C/C++ 原生代码进行控制流平坦化与指令混淆，支持 **ARM** 与 **x86** 架构。（延伸阅读：[关于反混淆与破解 OLLVM](https://blog.quarkslab.com/deobfuscation-recovering-an-ollvm-protected-program.html)）
- [x] **反动态调试（ptrace）：** 内置基础反调试检测。如需更高强度防护，建议在 Fork 后的每次加解密调用前加入更完善的 `TracerPid` / `ptrace` 检测逻辑。
- [x] **运行时屏蔽模拟器：** 在 Native 层检测并拦截 Android 模拟器运行（核心检测逻辑来自作者的另一个仓库 [Check_Emulator_In_NDK](https://github.com/Scavenges/Check_Emulator_In_NDK)）。
- [ ] **TODO（计划中）：** 防止 `.so` 动态库代码注入（Code Injection）与 Hook 攻击。

---

## 快速开始：编译与运行

### 1. 编译各架构的 `libsodium` 静态库

执行构建脚本，为所有 Android ABI 编译 `libsodium`：

```bash
cd aesjni/src/main/jni
./build_libsodium_for_all_android_abi.sh
```

> **常见问题排查：** 初次运行脚本时可能会遇到类似 `env: python: No such file or directory` 或 `See "config.log" for more details` 的报错，这通常是本机缺少基础构建依赖所致，请根据报错信息安装对应依赖后重新执行。

编译成功后，生成的头文件与静态库（`.a` / `.so`）会自动复制到 `aesjni/src/main/jni/sodium_include/`，终端会输出 `All of static libs has been moved into ...`。

### 2. 运行示例 App

使用 **Android Studio** 打开工程，在 `local.properties` 中配置好 `ndk.dir`，连接真机运行 `app` 模块，并在 **Logcat**（过滤 `CHACHA20-Test`）中查看加解密执行日志。

---

## 项目集成指南

### 第一步：配置 NDK 环境

在 `local.properties` 中配置 `ndk.dir`。建议使用经测试兼容的 NDK 版本（原项目在 NDK r11–r13b / r16 下测试通过；新版 NDK 可能需要按需微调 `.mk` 或 `CMakeLists.txt`）。

### 第二步：生成 ChaCha20 密钥（Key & Nonce）

运行密钥生成脚本并在 Logcat 中查看 C 语言随机生成的 `key` 与 `nonce`：

```bash
cd aesjni/src/main/jni
./test_in_executing.sh
```

将生成的 `key_hex` 和 `nonce_hex` 填入 [`aesjni/src/main/jni/JNIEncrypt.c`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/JNIEncrypt.c#L21-L22)。

### 第三步：修改类名、方法名与密钥存储逻辑

集成到正式项目时，请务必：
- 修改 Java 包名、类名（`EncryptEntry`）与方法名，避免直接暴露加密算法特征。
- 改造 [`JNIEncrypt.c`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/JNIEncrypt.c#L56-L70) 中的 `getNonce()` 与 `getKey()` 逻辑，采用多段拆分与混淆拼接方案来隐藏密钥。

### 第四步：配置 APK 签名校验

1. **生成 Keystore**（*如已有正式签名文件可跳过此步*）：

   ```bash
   mkdir keystore && cd keystore
   keytool -genkey -alias client1 -keypass 123456 -keyalg RSA -keysize 1024 -validity 365 -storetype PKCS12 -keystore ./androidyuan.keystore
   ```

2. **获取当前 Keystore 的签名 Hash：**

   在 Java 层调用 [`SignatureTool.getSignature(context)`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/java/com/androidyuan/aesjni/SignatureTool.java#L26) 打印出签名 Hash 值。

3. **写入 Native 校验配置：**

   将你的包名（`app_pkg_name`）和签名 Hash（`app_signature_hash_code`）更新至 [`aesjni/src/main/jni/check_signature.h`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/check_signature.h#L8-L10)，然后重新编译项目。

### 第五步：Java 层调用示例

```java
import com.androidyuan.aesjni.EncryptEntry;

// 使用 JNI ChaCha20-Poly1305 加密
String cipherText = EncryptEntry.encode(context.getApplicationContext(), "Hello Android JNI");

// 解密（若 APK 签名校验失败或运行在模拟器中，将返回 "WRONG_SIGNATURE"）
String plainText = EncryptEntry.decode(context.getApplicationContext(), cipherText);
```

---

## SO 代码混淆（OLLVM）与包体积影响

如需对 Native 代码开启 **Obfuscator-LLVM（OLLVM）** 混淆：
1. 在 [`aesjni/build.gradle`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/build.gradle#L39) 中将 `USING_NDK` 设为 `true`，并在 `externalNativeBuild` 中指定对应的 `Android.mk`。
2. 在 NDK 中配置 Obfuscator-LLVM 工具链：
   - NDK 配置混淆器详细教程：[Obfuscator-LLVM-4.0-BUILD-NDK](https://github.com/weizongwei5/Obfuscator-LLVM-4.0-BUILD-NDK)
   - Docker 一键构建方案（推荐，省去繁琐环境配置）：[nickdiego/docker-ollvm](https://github.com/nickdiego/docker-ollvm)

### 注意：混淆后 `.so` 文件体积会增大

开启 OLLVM 混淆后，编译产出的 `.so` 文件大小约为混淆前的 **3 倍**：

| 未混淆的 `.so` 体积 | 开启 OLLVM 混淆后的 `.so` 体积 |
| :---: | :---: |
| ![未混淆的 Android JNI SO 文件体积](./img/unobfscator_debugapk.png) | ![已开启 OLLVM 混淆的 Android JNI SO 文件体积](./img/obfscator_screen.png) |

如果包体积对您的项目非常敏感，可以选择停用 OLLVM 代码混淆（在 `aesjni/build.gradle` 中保持 `USING_NDK = false` 使用 CMake 构建），项目依然保留 ChaCha20-Poly1305 加密、`JNI_OnLoad` 隐藏、签名校验、反调试与模拟器拦截等安全机制。

---

## 安全建议与常见问题（FAQ）

### 为什么不提供 Maven / JCenter / JitPack 远程依赖？
因为本项目在 Native 层强绑定了您自己应用的包名与 Keystore 签名 Hash（`check_signature.h`），必须由开发者本地修改并编译出专属的 `.so` 文件，因此无法提供通用的远程二进制依赖，敬请谅解。

### 把密钥藏在 JNI / `.so` 里就绝对安全了吗？
**无论代码保护强度有多高，我依然反对在客户端硬编码静态密钥。** 更安全的做法是使用动态临时密钥，并借鉴 SSL/TLS 机制通过非对称加密安全交换密钥。如果您想了解非对称加密原理，推荐阅读：[Cloudflare：什么是非对称加密？](https://www.cloudflare.com/zh-cn/learning/ssl/what-is-asymmetric-encryption/)

### 后端或其他语言（iOS、Java、Python、Go、PHP）如何配合加解密？
本项目底层使用标准的 **libsodium ChaCha20-Poly1305 AEAD** 算法，各大主流语言均有官方或社区维护的 `libsodium` 绑定库。具体跨端加解密方案请参考：[Issue #8：其他语言怎么配合加解密？](https://github.com/BruceWind/AESJniEncrypt/issues/8)

### 运行时遇到 JNI / `.so` 崩溃如何排查？
请参考仓库内置的 Native 崩溃定位教程：[FigureOutJNICrash.md](./FigureOutJNICrash.md)。

---

## 隐私与合规说明

如果您的应用在中国大陆地区发布，请留意 [工信部关于开展 APP 侵害用户权益专项整治工作的通知（八项违规）](http://www.miit.gov.cn/n1146295/n7281315/c7507241/part/7507297.docx)。

本项目在 [`aesjni/src/main/jni/check_signature.c`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/check_signature.c#L18-L26) 中通过 `PackageManager.getPackageInfo()` **读取当前应用自身的签名信息**。从合规规定上讲，仅读取自身信息并非“收集已安装应用列表”，但在部分应用商店的自动化合规检测中，调用 `PackageManager` 可能会被误报为收集应用列表，请在提审前做好隐私说明与自检。

---

## 参与贡献与贡献者

欢迎提交问题反馈或改进建议：
- [提交 Issue](https://github.com/BruceWind/AESJniEncrypt/issues/new)
- 提交 Pull Request

### 贡献者

- [@larry19840909](https://github.com/larry19840909)
- [@zxp0505](https://github.com/zxp0505)
- [@baoyongzhang](https://github.com/baoyongzhang)

---

## 鸣谢与开源协议

- 加密算法库：[jedisct1/libsodium](https://github.com/jedisct1/libsodium)
- Native 代码混淆参考：[obfuscation-o-llvm-ndk](https://fuzion24.github.io/android/obfuscation/ndk/llvm/o-llvm/2014/07/27/android-obfuscation-o-llvm-ndk)
- 开源协议：详见 [LICENSE_CN](./LICENSE_CN)（[English](./LICENSE)）
