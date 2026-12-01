<p align="center">
  <a href="https://holtdroid.dev/"><img src="https://github.com/holtdroid/.github/raw/main/profile/assets/banner.png" alt="Holtdroid — a cozy holt for your test Androids"></a>
</p>

<p align="center">
  <a href="https://holtdroid.dev/"><b>Documentation</b></a> ·
  <a href="https://holtdroid.dev/start/introduction/">Introduction</a> ·
  <a href="https://holtdroid.dev/start/installation/">Installation</a> ·
  <a href="https://holtdroid.dev/concepts/architecture/">Architecture</a>
</p>

Holtdroid is a self-hosted, browser-based Android sandbox for testing APKs. Pick a build that
your CI or a sync job dropped into a folder or S3 bucket, launch an Android device on demand,
and get the device screen, Chrome DevTools for the app's WebViews, clipboard sync and a VPN
location switcher in one browser tab. It runs on Kubernetes, is infrastructure-agnostic and
Apache-2.0.

## Repositories

<table>
  <tr>
    <td width="88" align="center"><img src="https://github.com/holtdroid/.github/raw/main/profile/assets/icon-holtdroid.png" width="64" alt=""></td>
    <td>
      <a href="https://github.com/holtdroid/holtdroid"><b>holtdroid</b></a> — the portal<br>
      The api, the web UI, device providers (redroid containers and USB phones), the device agent, the SSH gateway, the <code>holtdroid</code> client and the Helm chart.<br>
      <sub><a href="https://holtdroid.dev/start/introduction/">Docs</a> · Go, React</sub>
    </td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/holtdroid/.github/raw/main/profile/assets/icon-holtdroid-redroid.png" width="64" alt=""></td>
    <td>
      <a href="https://github.com/holtdroid/holtdroid-redroid"><b>holtdroid-redroid</b></a> — Android images<br>
      redroid (Android in a container) prepared for sessions: one image per Android version, 11 to 15, with ARM64 translation.<br>
      <sub><a href="https://holtdroid.dev/configuration/emulator/">Docs</a> · <code>ghcr.io/holtdroid/holtdroid-redroid</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/holtdroid/.github/raw/main/profile/assets/icon-holtdroid-sync.png" width="64" alt=""></td>
    <td>
      <a href="https://github.com/holtdroid/holtdroid-sync"><b>holtdroid-sync</b></a> — where builds come from<br>
      Jobs that copy APKs from Slack channels, S3 buckets and GitHub releases into Holtdroid's sources.<br>
      <sub><a href="https://holtdroid.dev/sources/overview/">Docs</a> · <a href="https://holtdroid.dev/sources/slack/">Slack</a> · <a href="https://holtdroid.dev/sources/s3/">S3</a> · <a href="https://holtdroid.dev/sources/github/">GitHub</a> · Go</sub>
    </td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/holtdroid/.github/raw/main/profile/assets/icon-holtdroid-tunnel.png" width="64" alt=""></td>
    <td>
      <a href="https://github.com/holtdroid/holtdroid-tunnel"><b>holtdroid-tunnel</b></a> — network for real phones<br>
      A VpnService that sends all of a phone's traffic over USB to the host, so the session's VPN location applies. No root needed.<br>
      <sub><a href="https://holtdroid.dev/configuration/phones/">Docs</a> · Kotlin</sub>
    </td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/holtdroid/.github/raw/main/profile/assets/icon-holtdroid-webview.png" width="64" alt=""></td>
    <td>
      <a href="https://github.com/holtdroid/holtdroid-webview"><b>holtdroid-webview</b></a> — test browser<br>
      An Android WebView playground with DevTools unlocked, presets and adb control. Works without Holtdroid too.<br>
      <sub><a href="https://holtdroid.dev/tools/webview/">Docs</a> · <a href="https://github.com/holtdroid/holtdroid-webview/releases">APK</a> · Kotlin</sub>
    </td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/holtdroid/.github/raw/main/profile/assets/icon-chromium-builds.png" width="64" alt=""></td>
    <td>
      <a href="https://github.com/holtdroid/chromium-builds"><b>chromium-builds</b></a> — browser versions on demand<br>
      Chromium and WebView for Android built from release tags with proprietary codecs, for x86_64 and arm64.<br>
      <sub><a href="https://holtdroid.dev/sources/chromium/">Docs</a> · <a href="https://github.com/holtdroid/chromium-builds/releases">APKs</a></sub>
    </td>
  </tr>
</table>

<sub>Status: pre-alpha. Everything here changes freely until the first tagged release.</sub>

---

> [!NOTE]
> I ([@kriakiku](https://github.com/kriakiku)) originally built Holtdroid for myself, delegating most of the coding to AI agents while making the architecture and security decisions myself. Teammates eventually started using it as well, and it grew into a production tool.
>
> Even though session containers are tightly locked down (unprivileged containers, NRI device scoping, seccomp, egress policies), running Android containers on a shared Linux kernel alongside Frida, ADB, and MITM tooling still carries a meaningful attack surface. Run Holtdroid on dedicated, isolated infrastructure rather than alongside sensitive workloads.
