<div align="center">

# AESJniEncrypt — Android Native Encryption & JNI Security Library

**High-security Android NDK/JNI encryption powered by [libsodium](https://github.com/jedisct1/libsodium) (ChaCha20-Poly1305), APK signature verification, OLLVM native code obfuscation, anti-debugging, and emulator detection.**

[![Platform](https://img.shields.io/badge/Platform-Android%20NDK%20%2F%20JNI-3DDC84?logo=android&logoColor=white)](https://developer.android.com/ndk)
[![Algorithm](https://img.shields.io/badge/Cipher-ChaCha20--Poly1305%20(libsodium)-blue)](https://doc.libsodium.org/)
[![GitHub Stars](https://img.shields.io/github/stars/BruceWind/AESJniEncrypt?style=social)](https://github.com/BruceWind/AESJniEncrypt/stargazers)
[![GitHub Issues](https://img.shields.io/github/issues/BruceWind/AESJniEncrypt)](https://github.com/BruceWind/AESJniEncrypt/issues)
[![License](https://img.shields.io/badge/License-996.ICU-red)](./LICENSE)

**English** | [简体中文](./README_zh.md)

</div>

---

> **Note on AES Support:** This project has migrated from **AES** to **ChaCha20-Poly1305** via `libsodium` for better mobile ARM performance and stronger authenticated encryption (AEAD). If you still need the legacy **Android JNI AES encryption** implementation, please check out tag [v2.2](https://github.com/BruceWind/AESJniEncrypt/releases/tag/v2.2).

## Table of Contents

- [Why AESJniEncrypt?](#why-aesjniencrypt)
- [Core Security Features](#core-security-features)
- [Quick Start: Build & Run](#quick-start-build--run)
- [Integration Guide](#integration-guide)
- [Native Code Obfuscation (OLLVM) & SO Size](#native-code-obfuscation-ollvm--so-size)
- [Security Best Practices & FAQ](#security-best-practices--faq)
- [Privacy & Compliance Notice](#privacy--compliance-notice)
- [Contributing & Contributors](#contributing--contributors)
- [Acknowledgments & License](#acknowledgments--license)

---

## Why AESJniEncrypt?

Storing cryptographic logic or keys in Java/Kotlin on Android makes them easy to reverse-engineer with tools like JADX or Apktool. **AESJniEncrypt** moves sensitive encryption, decryption, and runtime integrity checks into native C/C++ (`.so`) libraries via **Android NDK / JNI**, layering multiple defenses to raise the bar against static analysis, dynamic debugging, and APK repackaging.

- **Modern Mobile Cipher:** Uses **ChaCha20-Poly1305 AEAD** (also adopted by **TLS 1.3** on mobile devices), delivering high performance on ARM CPUs without requiring hardware AES acceleration.
- **Defense in Depth:** Combines native cryptography with `JNI_OnLoad` dynamic registration, APK signature validation, Obfuscator-LLVM (OLLVM), anti-debugging, and emulator detection.

---

## Core Security Features

- [x] **ChaCha20-Poly1305 (libsodium):** Replaces legacy AES with `crypto_aead_chacha20poly1305`, offering fast, constant-time authenticated encryption on ARM architectures.
- [x] **Hidden Native Methods (`JNI_OnLoad`):** Dynamically registers JNI functions inside `JNI_OnLoad` instead of exporting standard `Java_*` symbol names.
- [x] **APK Signature Verification (Anti-Repackaging):** Verifies the app's package name and keystore signature hash in native code before encrypting/decrypting, preventing attackers from repackaging your APK or directly invoking your `.so` library.
- [x] **Key Obfuscation in Native Code:** Retrieves keys via C functions instead of plain string constants. *(Note: Storing keys in custom `.mytext` symbol sections was deprecated — see [Issue #5](https://github.com/BruceWind/AESJniEncrypt/issues/5). For production, split keys across multiple C files and reconstruct them dynamically at runtime.)*
- [x] **Obfuscator-LLVM (OLLVM) Support:** Obfuscates C/C++ control flow and instructions in the compiled `.so` binary, supporting both **ARM** and **x86** ABIs. (Learn more about [deobfuscating OLLVM](https://blog.quarkslab.com/deobfuscation-recovering-an-ollvm-protected-program.html).)
- [x] **Anti-Debugging (`ptrace`):** Includes baseline anti-debugging checks to deter dynamic analysis. For higher security, consider adding `ptrace`/TracerPid checks inside every encrypt/decrypt call in your fork.
- [x] **Runtime Emulator Detection:** Blocks execution on Android emulators at runtime (powered by [Check_Emulator_In_NDK](https://github.com/Scavenges/Check_Emulator_In_NDK)).
- [ ] **Roadmap:** Prevent `.so` library injection and hooking attacks.

---

## Quick Start: Build & Run

### 1. Build `libsodium` for Android ABIs

Run the build script to compile `libsodium` static libraries for all supported Android architectures:

```bash
cd aesjni/src/main/jni
./build_libsodium_for_all_android_abi.sh
```

> **Troubleshooting:** On first run, you may encounter environment errors such as `env: python: No such file or directory` or `See "config.log" for more details`. Install the missing local build dependencies and re-run the script.

When the build succeeds, the generated headers and static libraries (`.a` / `.so`) are copied into `aesjni/src/main/jni/sodium_include/`, and the terminal prints `All of static libs has been moved into ...`.

### 2. Run the Demo App

Open the project in **Android Studio**, configure `ndk.dir` in `local.properties`, run the `app` module on a real Android device, and inspect **Logcat** (`CHACHA20-Test`) to see the ChaCha20-Poly1305 encryption and decryption output.

---

## Integration Guide

Follow these steps to integrate **AESJniEncrypt** into your own Android project:

### Step 1: Configure Android NDK

Set `ndk.dir` in your project's `local.properties`. Note that newer NDK versions may require adjusting the `.mk` or `CMakeLists.txt` configuration depending on your build setup.

### Step 2: Generate a ChaCha20 Key & Nonce

Run the key generation script and check Logcat for the randomly generated `key` and `nonce`:

```bash
cd aesjni/src/main/jni
./test_in_executing.sh
```

Paste the generated `key_hex` and `nonce_hex` into [`aesjni/src/main/jni/JNIEncrypt.c`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/JNIEncrypt.c#L21-L22).

### Step 3: Rename Classes, Methods, and Customize Key Storage

Before shipping to production:
- Rename Java package, class (`EncryptEntry`), and method names so you do not expose encryption algorithm details.
- Replace the default key-loading functions ([`getNonce()` / `getKey()` in `JNIEncrypt.c`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/JNIEncrypt.c#L56-L70)) with a custom multi-part assembly routine to increase reverse-engineering difficulty.

### Step 4: Configure APK Signature Verification

1. **Generate a Keystore** *(skip if you already have a release keystore)*:

   ```bash
   mkdir keystore && cd keystore
   keytool -genkey -alias client1 -keypass 123456 -keyalg RSA -keysize 1024 -validity 365 -storetype PKCS12 -keystore ./androidyuan.keystore
   ```

2. **Obtain Your Keystore Signature Hash:**

   Call [`SignatureTool.getSignature(context)`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/java/com/androidyuan/aesjni/SignatureTool.java#L26) in your app and log the returned hash code.

3. **Update Native Verification Constants:**

   Replace `app_pkg_name` and `app_signature_hash_code` in [`aesjni/src/main/jni/check_signature.h`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/check_signature.h#L8-L10), then rebuild the native library.

### Step 5: Call Native Encryption / Decryption in Java

```java
import com.androidyuan.aesjni.EncryptEntry;

// Encrypt plaintext using ChaCha20-Poly1305 in JNI
String cipherText = EncryptEntry.encode(context.getApplicationContext(), "Hello Android JNI");

// Decrypt ciphertext (returns "WRONG_SIGNATURE" if APK signature or emulator check fails)
String plainText = EncryptEntry.decode(context.getApplicationContext(), cipherText);
```

---

## Native Code Obfuscation (OLLVM) & SO Size

To enable native C/C++ obfuscation with **Obfuscator-LLVM (OLLVM)**:
1. Switch `USING_NDK = true` inside [`aesjni/build.gradle`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/build.gradle#L39) and select the matching `Android.mk` file under `externalNativeBuild`.
2. Configure Obfuscator-LLVM in your NDK toolchain:
   - Step-by-step guide: [Obfuscator-LLVM-4.0-BUILD-NDK](https://github.com/weizongwei5/Obfuscator-LLVM-4.0-BUILD-NDK)
   - Docker alternative (recommended for quick setup): [nickdiego/docker-ollvm](https://github.com/nickdiego/docker-ollvm)

### Impact on `.so` Binary Size

OLLVM control-flow flattening and bogus control flow increase the compiled `.so` size by roughly **3x**:

| Unobfuscated `.so` | OLLVM-Obfuscated `.so` |
| :---: | :---: |
| ![Unobfuscated Android JNI SO file size](./img/unobfscator_debugapk.png) | ![OLLVM obfuscated Android JNI SO file size](./img/obfscator_screen.png) |

If APK size is a strict constraint, you can disable OLLVM obfuscation (`USING_NDK = false` with CMake) while retaining `libsodium` ChaCha20-Poly1305, `JNI_OnLoad` hiding, signature verification, anti-debugging, and emulator detection.

---

## Security Best Practices & FAQ

### Why is there no Maven Central / JCenter / JitPack dependency?
Because APK signature verification requires compiling your own package name and keystore hash directly into the native `.so` binary (`check_signature.h`). A pre-built remote AAR cannot securely bind to your app's signature.

### Should I hardcode encryption keys in JNI / `.so` files?
**No — even with strong native obfuscation, avoid hardcoding static keys whenever possible.** Keys should ideally be ephemeral and exchanged dynamically using asymmetric cryptography (similar to TLS/SSL key exchange). For background on how asymmetric encryption works, see [Cloudflare: What is Asymmetric Encryption?](https://www.cloudflare.com/learning/ssl/what-is-asymmetric-encryption/).

### How can other platforms (iOS, Python, Java, Go, PHP) decrypt data encrypted by this library?
Because this library uses standard **libsodium ChaCha20-Poly1305 AEAD**, any backend or client language with a `libsodium` binding can interoperate with it. See [Issue #8: Cross-language encryption and decryption](https://github.com/BruceWind/AESJniEncrypt/issues/8) for details.

### How do I debug a JNI / `.so` native crash?
Refer to [FigureOutJNICrash.md](./FigureOutJNICrash.md) for a step-by-step guide on symbolizing and locating Android NDK native crashes.

---

## Privacy & Compliance Notice

If you distribute your Android app in mainland China, please review the [MIIT Regulations on App Privacy Compliance](http://www.miit.gov.cn/n1146295/n7281315/c7507241/part/7507297.docx).

In [`aesjni/src/main/jni/check_signature.c`](https://github.com/BruceWind/AESJniEncrypt/blob/master/aesjni/src/main/jni/check_signature.c#L18-L26), the native signature check invokes Android's `PackageManager.getPackageInfo()` to read the current app's own signature. Automated app-store scanners may occasionally flag `PackageManager` calls as querying installed apps — ensure your privacy policy and compliance review account for this behavior.

---

## Contributing & Contributors

Contributions, bug reports, and security improvement ideas are always welcome:
- [Open an Issue](https://github.com/BruceWind/AESJniEncrypt/issues/new)
- Submit a Pull Request

### Contributors

- [@larry19840909](https://github.com/larry19840909)
- [@zxp0505](https://github.com/zxp0505)
- [@baoyongzhang](https://github.com/baoyongzhang)

---

## Acknowledgments & License

- Cryptographic library: [jedisct1/libsodium](https://github.com/jedisct1/libsodium)
- Native code obfuscation reference: [Android NDK Obfuscation with O-LLVM](https://fuzion24.github.io/android/obfuscation/ndk/llvm/o-llvm/2014/07/27/android-obfuscation-o-llvm-ndk)
- License: See [LICENSE](./LICENSE) ([中文版](./LICENSE_CN))
