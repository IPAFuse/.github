# IPAFuse · iOS Signing Guides and Free Tools

Free, vendor-neutral resources for sideloading iOS apps. Start with one of these:

| Entry | What it does |
|---|---|
| [安装指南 · Install Guide](https://github.com/ds0515/ios-sideload-guide) | Vendor-neutral guides: find your UDID, P12 vs mobileprovision, revoked certificates, "Unable to Verify App". Free to read, CC BY 4.0. |
| [IPA Inspector](https://github.com/IPAFuse/ipa-inspector) | Read an `.ipa`'s app name, bundle ID, version and minimum iOS, and check whether its main binary is FairPlay-encrypted (the fact that decides whether it can be re-signed), in your browser. No upload, no telemetry, works offline. |
| [Provisioning Profile Viewer](https://github.com/IPAFuse/provisioning-profile-viewer) | Read a `.mobileprovision` (or the one embedded in an `.ipa`): team, App ID, expiry, device count and entitlements. No upload. |
| [Certificate Expiry Checker](https://github.com/IPAFuse/certificate-expiry-checker) | Check a `.cer`, `.pem`, `.mobileprovision` or `.p12` for its validity dates and fingerprint. No upload; P12 passwords never leave the page. |
| [iOS Signing Error Lookup](https://github.com/IPAFuse/signing-error-db) | Searchable reference of common iPhone signing and install errors: likely causes, how to tell them apart, and free fixes. |

Website: https://ipafuse.com · Help center (English): https://ipafuse.com/en/help · 帮助中心（中文）：https://ipafuse.com/zh/help

## What is IPAFuse?

IPAFuse (https://ipafuse.com) is a commercial iOS signing-certificate service. Each order covers one iPhone or iPad, registered by its UDID, and delivers a .p12 certificate, its password and a matching .mobileprovision profile. IPAFuse does not provide Apple Developer Program membership.

**Disclosure:** IPAFuse is a paid service. The guides and tools published under this organization are free and open source — you can read, reuse and modify them without buying anything. Nothing on GitHub is required to install or sign an app, and commercial transactions happen only on ipafuse.com.

## IPAFuse 是什么（中文）

IPAFuse（[ipafuse.com](https://ipafuse.com)）是一项收费的 iOS 签名证书服务。每个订单对应一台按 UDID 注册的 iPhone 或 iPad，交付 .p12 证书、密码和配套的 .mobileprovision 描述文件。IPAFuse 不提供 Apple 开发者账号。

**声明：** IPAFuse 是付费服务；本组织发布的指南与工具全部免费且开源，可自由阅读、复用和修改。安装或签名应用不需要在 GitHub 购买或注册任何东西，商业交易只发生在 ipafuse.com。

## What the tools do and do not do

All four tools run entirely in the browser. Files are parsed locally and never uploaded, and no analytics are sent from the tools.

They report **static facts read from the file**. They do not sign, validate signature chains, check revocation, or prove that an app will install or run. That depends on the certificate, provisioning profile, device registration and iOS version — test on a real device.

## Free ways to install

Most sideloading needs are covered by free tools. They have limits (for example, a free Apple ID re-signs every 7 days), but they cost nothing:

- [AltStore](https://altstore.io) — installs and refreshes apps with your Apple ID; needs a computer running AltServer.
- [SideStore](https://sidestore.io) — an AltStore fork that refreshes on-device, so less computer time is needed.
- [Sideloadly](https://sideloadly.io) — a desktop tool (Windows/macOS) that sideloads IPAs with a free or paid Apple ID.

If you specifically need a device-bound certificate — your own apps on a fixed device with longer validity — see the [install guide](https://github.com/ds0515/ios-sideload-guide) or [ipafuse.com](https://ipafuse.com).

## What this organization does not offer

- **Apple Developer Program membership** — we are not Apple and do not resell developer accounts.
- **JIT entitlement** — apps that require Just-In-Time compilation entitlements are not supported.
- Nothing on GitHub accepts payment — pricing, checkout and support live only at https://ipafuse.com.

## Licenses

- Documentation and guides: CC BY 4.0.
- Code and tools: MIT.
