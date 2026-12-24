# Gladrassil Resume

[线上简历](https://resume.gellaronline.cc/) 的网页和双语 PDF 使用 Gladrassil 的两个独立发布渠道。个人信息、项目、头像、封面和联系方式均由 Gladrassil 管理。在仓库中修改排版和交互。

网页直接读取 resume-web。网络中断或服务端暂时不可用时，显示 GitHub Pages 上次成功构建的网页快照与图片。收到撤回响应时停止展示。PDF 从 resume-pdf 生成，实时渠道版本与构建产物一致时显示下载按钮。静态副本会保留至下一次成功部署，紧急撤回后需要立即运行发布工作流。

本地构建与上线流程见 [DEVELOPMENT.md](DEVELOPMENT.md)。
