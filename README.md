# FlowStudio 更新通道

这里只放 **版本信息** 和 **更新包**，不含任何源码。

- ersion.json：当前最新版本号、更新包地址、大小、SHA256、更新说明
- FlowStudio-update-x.y.z.zip：更新包（解压后覆盖到 FlowStudio 程序目录）

FlowStudio 启动器每次打开会读 ersion.json，发现版本更高就问一句要不要更新。

## 自己发一个新版

1. 在源码仓库把 package.json 版本号 +1，构建并替换成品程序文件
2. 把 FlowStudio.exe、pp\server\flowstudio.mjs、pp\dist\**、VERSION.txt 打包成 zip（保持这个层级）
3. 算 SHA256，更新 ersion.json（version / url / size / sha256 / notes）
4. 提交推送，客户端下次打开就会提示更新

> 更新包不能超过 20 MB（走 jsDelivr 镜像通道时的单文件上限）。