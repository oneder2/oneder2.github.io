# 构建和发布

使用 Node 22 安装依赖并运行测试。

```sh
npm ci
npm test
npm run build
latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=build build/resume-en.tex
latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=build build/resume-zh.tex
npm run package
```

config/resume-client.json 指向 Gladrassil 的公开渠道。仅隔离测试允许改用本机模拟接口。构建前后检查 publication-state，校验渠道、Schema、图片类型和内容摘要。生成 PDF 需要 XeLaTeX 及 CJK 字体。package 使用本次构建的快照，避免混用不同发布版本。

GitHub Pages 的部署由 main 分支推送、手工触发或定时版本检查驱动。release.json 表示已构建的版本。dist 下的 JSON、图片、项目列表和 PDF 均为衍生文件。构建失败时保留上次成功发布的版本。
