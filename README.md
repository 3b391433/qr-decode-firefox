# 二维码解码 · QR Decode

[![build](https://github.com/3b391433/qr-decode-firefox/actions/workflows/build.yml/badge.svg)](https://github.com/3b391433/qr-decode-firefox/actions/workflows/build.yml)

一个 Firefox 扩展：**右键任意图片 → 「解码二维码 (QR Decode)」**，即可识别图片里的二维码内容。结果以页面浮层展示，可一键复制、若是网址可直接打开。

**完全在本地解码**（基于 [ZXing](https://github.com/zxing-js/library)）——图片不上传到任何服务器，可离线使用。

## 安装

### 方式一：安装已签名的 `.xpi`（推荐，可永久安装）

Release 里的 `.xpi` 已由 Mozilla (AMO) 签名，可在**普通版 Firefox** 永久安装：

1. 到 [Releases](https://github.com/3b391433/qr-decode-firefox/releases) 下载最新的 `.xpi`
2. Firefox 打开 `about:addons` → 右上角齿轮 ⚙ → **「从文件安装附加组件…」(Install Add-on From File…)** → 选中该 `.xpi`
   （或直接把 `.xpi` 文件拖进 Firefox 窗口）

### 方式二：临时加载（自用 / 调试，无需签名）

1. 地址栏打开 `about:debugging#/runtime/this-firefox`
2. 点 **「临时载入附加组件…」(Load Temporary Add-on…)**
3. 选择本仓库 `src/manifest.json`

> 临时加载在浏览器重启后失效。

## 使用

在网页上任意图片 **右键** → **「解码二维码 (QR Decode)」**：

- 成功：右上角浮层显示内容；点 **复制** 复制文本；若内容是网址，点 **打开链接**。
- 失败：浮层显示错误原因（如「未能识别出二维码」）。
- 在无法注入脚本的受限页面（`about:`、附加组件商店等），结果会以**系统通知**弹出。

## 工作原理

全程在浏览器内完成，**大多数情况不产生任何网络请求**——浏览器已经把图渲染出来了，直接复用它的像素：

1. **页面侧直读**（`grab.js`）：`menus.getTargetElement` 定位被右键的 `<img>`，画到 `canvas` 直接 `getImageData`（零网络；同源图、直接打开的图片页、`data:`、页面自建 `blob:` 都走这条路）
2. **页面身份 fetch**：跨域图片的像素受同源策略保护（canvas 污染），退而由内容脚本以页面身份 `fetch`——请求特征与页面自身加载一致，防盗链 / WAF 风控通常不拦
3. **特权 fetch 兜底**：无法注入脚本的页面等场景，background 特权 `fetch` 原图字节 → `createImageBitmap` → `canvas` → `getImageData`
4. **本地解码**使用 [ZXing](https://github.com/zxing-js/library) 的 `QRCodeReader`，依次尝试自适应二值化、反色和全局直方图。若仍未识别出二维码，再取每个像素的 RGB 最小值作为灰度，增强浅色背景上彩色码点的对比度，再分别用自适应二值化和全局直方图重试。每种二值图在常规识别失败后，还会按正放的单个二维码直接采样。

## 开发

依赖 [`web-ext`](https://github.com/mozilla/web-ext)（Mozilla 官方工具）。

```bash
npm install
npm run start   # 启动一个临时 Firefox 并自动加载/热重载扩展
npm run lint    # 校验扩展
npm run build   # 打包到 web-ext-artifacts/*.zip
```

ZXing 以 UMD 形式随扩展一起分发（`src/vendor/zxing.min.js`），在 background 页注册为全局 `ZXing`，无需构建步骤。

## 打包与发布 (CI)

普通推送和 PR 会运行检查并打包未签名的测试版。正式版由 [Firefox 附加组件商店](https://addons.mozilla.org/zh-CN/firefox/addon/b4f4ae19839a4a4fab7e/) 和 GitHub Releases 分发同一个签名包。

1. 同步更新 `src/manifest.json`、`package.json` 和 `package-lock.json` 的版本号，提交并推送代码。
2. 在发布提交上创建并推送匹配版本号的标签，例如 `git tag v1.2.5 && git push origin v1.2.5`。build 工作流使用 `amo.json` 提交商店审核，并将 `amo-icon.png` 上传为商店图标。签名凭据来自仓库 Secrets 中的 `WEB_EXT_API_KEY` 和 `WEB_EXT_API_SECRET`。
3. Publish signed Firefox release 工作流每小时检查一次商店公开版本，也可手动运行。若有对应标签且尚未发布，工作流下载商店签名包，校验 SHA-256、扩展 ID 和版本号后创建 GitHub Release。

## 隐私说明

✅ **图片不会离开你的浏览器**——解码完全在本地进行，不上传、不联网（抓取图片除外，那只是浏览器本来就要做的加载）。

## 已知限制

- 图片**没有渲染在页面里**（或处于无法注入脚本的受限页面）时，只能靠特权 `fetch` 抓原图，需要登录态 / 防盗链严格 / 对非页面请求有风控的图床可能抓取失败（HTTP 403 等）。
- 极端**美化 / 残损**的二维码可能识别失败（受本地解码库能力所限）。

## 第三方

- [ZXing (zxing-js/library)](https://github.com/zxing-js/library) —— 二维码解码，Apache-2.0，见 `src/vendor/zxing-LICENSE.txt`。

## 文件结构

```
qr-decode-firefox/
├── src/
│   ├── manifest.json          扩展清单 (Manifest V2)
│   ├── background.js          右键菜单 + 解码编排（页面侧优先，特权 fetch 兜底）+ ZXing 本地解码
│   ├── grab.js                按需注入：页面侧取像素（canvas 直读 / 页面身份 fetch）
│   ├── overlay.js             按需注入的页面浮层 (Shadow DOM)
│   ├── icons/icon.svg         图标
│   └── vendor/
│       ├── zxing.min.js       ZXing UMD 库
│       └── zxing-LICENSE.txt  ZXing 许可证 (Apache-2.0)
├── .github/workflows/            CI：检查、商店提交与签名包同步
├── amo.json                      商店资料与审核说明
├── amo-icon.png                  商店图标
├── package.json               web-ext 脚本
├── LICENSE                    MIT
└── README.md
```

## License

本项目 [MIT](LICENSE)；内置的 ZXing 为 Apache-2.0。
