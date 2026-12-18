# License and provenance

## Desktop 1.0.3

The free build-only package contains the project recipes, public certificates and two authorized project APKs. Qt and PySide 6.12.1 are dynamically loaded. See RUNTIME.txt, licenses/Qt-notices.zip, licenses/source-index.txt and the accompanying source archives. Third-party terms remain in force. Obtain official inputs independently. Local processing does not grant redistribution rights.

This repository publishes Project Revival documentation and project-created branding. No blanket open-source license is asserted for proprietary firmware, third-party applications, private project code or screenshots of third-party software. Existing notices and individual component terms remain applicable.

| Component | Origin and distribution status |
| --- | --- |
| ColorOS India 17.0.1.201 system | OnePlus/OPPO firmware. Public redistribution permission has not been established. |
| OxygenOS 16 .1302 hardware stack | Official OnePlus 11R firmware, including vendor and hardware components. Distribution permission is pending. |
| Google Mobile Services and other bundled apps | Third-party packages. Public redistribution permission is unresolved. |
| Audio controller, Revival Updater and RevCore | Project-developed components. Included in the free build-only preview with author authorization; zero private signing keys are bundled. The five `com.oplus.audio.effectcenter` Binder interface classes (`IEffectServiceCallback`, `Stub`, `Stub$Proxy`, `IOplusEffectService`, `Stub`) are clean-room hand-written Android `Binder`/`IInterface` IPC stubs matching the OEM AIDL transaction contract, with zero copied proprietary OEM implementation code. |
| Stock Linux kernel and relevant modules | The local release contains the unmodified stock 11R kernel `5.10.246-android12-9-o-g21d44ecba6e6`. Exact corresponding source and build materials have not been confirmed. |

The OnePlusOSS [kernel](https://github.com/OnePlusOSS/android_kernel_oneplus_sm8475), [common kernel](https://github.com/OnePlusOSS/android_kernel_common_oneplus_sm8475), [modules and device tree](https://github.com/OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_sm8475), and [kernel manifests](https://github.com/OnePlusOSS/kernel_manifest) are upstream references. Their existence does not identify the exact .1302 source or settle corresponding-source obligations. Preserve applicable notices and resolve those obligations before distributing covered binaries.

RevCore verifies user-supplied official firmware locally. The preview excludes OEM images, GMS packages, binary deltas and private signing keys. Third-party build tools are obtained from upstream and checked against pinned SHA-256 values. See the [local build guide](INSTALLATION.md).
