# 注安刷题器（iOS 壳）

中级注册安全工程师离线题库，2162 题，内嵌于单页应用，装到手机后完全离线刷题。

- 公共课 1985 题：法规 570 / 管理 374 / 技术基础 1041（源自 GitHub 开源项目 `wsgsc/CertifiedSafetyEngineer`）
- 专业实务 177 题：金属冶炼安全 116 / 其他安全 61（2019—2026 年公开真题，逐题校对带解析）

## 两种产物

| 方式 | 说明 |
| --- | --- |
| 未签名 IPA | 由本仓库的 GitHub Actions 在 macOS runner 上编译，产物在 Actions 的 Artifacts 里，用 TrollStore 安装 |
| PWA | 由 Pages 部署成网页，iPhone Safari 里「添加到主屏幕」，同样离线可用 |

## 构建

推送到 `main` 分支后自动触发，也可在 Actions 页面手动 Run workflow：

1. `Build iOS IPA` → 约 8 分钟 → 下载 `zhuan-quiz-ipa` → 解压得 `ZhuanQuiz-unsigned.ipa`
2. `Deploy PWA` → 部署 `www/` 到 GitHub Pages

未签名 IPA 仅 TrollStore（iOS 14.0–16.6.1 或 17.0）可直接安装，其余版本需自行重签名（免费 Apple ID 签 7 天）。

## 目录

```
.github/workflows/ios.yml     macOS 编译未签名 ipa
.github/workflows/pages.yml   PWA 部署
www/                          单页应用（题库内嵌于 index.html）
resources/icon.png            1024 应用图标
capacitor.config.json         appId / appName
```

## 改题库

题库在 `www/index.html` 的 `<script id="bank" type="application/json">` 内，替换该段 JSON 即可，字段见 `打包说明.md`。