# Third-Party Open-Source Software Notices — LMPlayer TV车机版 (Android TV / Automotive)

**Application**: LMPlayer TV车机版 (`com.lm.player.tv`) — Version `2.0.0`
**Copyright**: Copyright (c) 2026 Zhou (zyhub). All Rights Reserved.

LMPlayer TV车机版 v2.0.0 is proprietary closed-source software. It incorporates the following third-party open-source libraries, whose copyrights, attributions, and license terms are acknowledged below.

---

## 1. Audited Runtime & Build-Linked Dependency Inventory (138 Resolved Artifacts)

| Component / Group | Version(s) | Copyright / Maintainer | License | Notes / Source |
| :--- | :--- | :--- | :--- | :--- |
| **AndroidX Core / AppCompat / Activity / Lifecycle / Palette / Room / Collection / Annotations / ProfileInstaller** | `1.12.0` / `1.6.1` / `1.8.2` / `2.7.0` / `1.0.0` / `2.6.1` | The Android Open Source Project | Apache-2.0 | https://source.android.com |
| **Jetpack Compose & Material3** (`androidx.compose.*`) | BOM `2024.04.00` | The Android Open Source Project | Apache-2.0 | https://developer.android.com/jetpack/compose |
| **AndroidX Media3** (`exoplayer`, `exoplayer-hls`, `session`, `datasource-okhttp`, `ui`, `common`) | `1.3.1` | The Android Open Source Project | Apache-2.0 | https://github.com/androidx/media |
| **Kotlin Stdlib & Coroutines** | `1.9.23` / `1.8.0` | JetBrains s.r.o. | Apache-2.0 | https://github.com/JetBrains/kotlin |
| **OkHttp / OkHttp Logging Interceptor / Okio** | `4.12.0` / `3.8.0` | Square, Inc. | Apache-2.0 | https://github.com/square/okhttp |
| **Retrofit & Gson Converter** | `2.11.0` | Square, Inc. | Apache-2.0 | https://github.com/square/retrofit |
| **Gson** | `2.10.1` | Google LLC | Apache-2.0 | https://github.com/google/gson |
| **Guava Android** | `32.1.3-android` | The Guava Authors / Google LLC | Apache-2.0 | https://github.com/google/guava |
| **Coil Compose** (`io.coil-kt:coil-compose`) | `2.6.0` | Coil Contributors | Apache-2.0 | https://github.com/coil-kt/coil |
| **Conscrypt Android** (`org.conscrypt:conscrypt-android`, includes `libconscrypt_jni.so`) | `2.5.2` | The Android Open Source Project | Apache-2.0 | https://github.com/google/conscrypt (bundles BoringSSL / OpenSSL-derived crypto; see Conscrypt NOTICE) |
| **Accompanist Drawable Painter** | `0.32.0` | Google LLC | Apache-2.0 | https://github.com/google/accompanist |
| **Core Library Desugaring (`com.android.tools:desugar_jdk_libs`)** | `2.0.4` | Google LLC & Oracle | GPL-2.0 with Classpath Exception | https://github.com/google/desugar_jdk_libs |
| **Core Library Desugaring Config (`com.android.tools:desugar_jdk_libs_configuration`)** | `2.0.4` | Google LLC | BSD-3-Clause | https://github.com/google/desugar_jdk_libs |

---

## 2. Specific Attribution Notices

### 2.1 Conscrypt / BoringSSL
- `org.conscrypt:conscrypt-android:2.5.2` (packaging `libconscrypt_jni.so`) is licensed under Apache-2.0 and incorporates cryptographic routines from BoringSSL (derived from OpenSSL, originally developed by Eric Young and the OpenSSL Project).

### 2.2 Core Library Desugaring (`desugar_jdk_libs`)
- `com.android.tools:desugar_jdk_libs:2.0.4` is distributed under **GNU General Public License v2.0 with the Classpath Exception** (`GPL-2.0-only WITH Classpath-exception-2.0`).
- Per the Classpath Exception, linking this library as an independent module to execute Java standard-library APIs on older Android runtimes does not impose copyleft source-disclosure requirements on LMPlayer TV车机版.
- Upstream source code is publicly available at: `https://github.com/google/desugar_jdk_libs`.
- `com.android.tools:desugar_jdk_libs_configuration:2.0.4` is licensed under the **BSD 3-Clause License**.

### 2.3 Protocol Specification
- **Subsonic 1.16.1 / OpenSubsonic API**: Community open specification (`https://opensubsonic.org`).

---

## 3. Official License Text References

- **Apache License, Version 2.0**: https://www.apache.org/licenses/LICENSE-2.0
- **BSD 3-Clause License**: https://opensource.org/license/bsd-3-clause
- **GNU General Public License, Version 2.0**: https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html
- **Classpath Exception (OpenJDK)**: https://openjdk.org/legal/gplv2+ce.html
