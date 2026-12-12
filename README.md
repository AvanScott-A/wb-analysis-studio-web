# WB Analysis Studio 网页版

**[打开 WB Analysis Studio](https://avanscott-a.github.io/wb-analysis-studio-web/)**

在浏览器中导入单页 TIFF、PNG 或 JPEG，框选一排条带即可启动识别和定量。也可以点击「打开模拟示例」试用。首次访问需要下载 GelGenie 模型和计算组件。图像、分析和导出均在浏览器本地完成。

表达图可导出 Prism 项目（`.pzfx`），条带排版可导出可编辑的 PowerPoint（`.pptx`）。

## 发布与更新

[网页版 V0.2 发布包](https://github.com/AvanScott-A/wb-analysis-studio-web/releases/tag/web-v0.2)包含 `site.zip` 和 `SHA256SUMS.txt`。更新时，在 GitHub Release 发布同名附件，再从 `main` 分支手动运行 [Deploy WB Analysis Studio](https://github.com/AvanScott-A/wb-analysis-studio-web/actions/workflows/pages.yml)，填写对应的版本标签。工作流通过 SHA-256 校验后部署到 GitHub Pages。
