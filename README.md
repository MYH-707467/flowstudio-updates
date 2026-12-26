# FlowStudio 更新通道

这里只放 **版本信息** 和 **更新包**，不含任何源码。

- `version.json`：当前最新版本号、更新包地址、大小、SHA256、更新说明
- `FlowStudio-update-x.y.z.zip`：更新包（解压后覆盖到 FlowStudio 程序目录）

FlowStudio 启动器每次打开会读 `version.json`，发现版本更高就问一句要不要更新。

## 两个镜像（同一份内容）

| 通道 | 地址 | 定位 |
| --- | --- | --- |
| Gitee（国内主通道） | `https://gitee.com/mhy707467/flowstudio-updates/raw/master/` | 客户默认先走这里，不用翻墙 |
| GitHub（兜底） | `https://raw.githubusercontent.com/MYH-707467/flowstudio-updates/main/` | Gitee 拉不到时自动回退 |
| GitHub 加速镜像 | `https://ghfast.top/https://raw.githubusercontent.com/MYH-707467/flowstudio-updates/main/` | 再兜一层 |
| jsDelivr | `https://cdn.jsdelivr.net/gh/MYH-707467/flowstudio-updates@main/` | 最后兜底（有 12 小时缓存） |

Gitee 仓库用 `master` 分支，GitHub 用 `main`，内容保持一致。

## 自己发一个新版

三条命令搞定（会自动推 Gitee 与 GitHub）：

```powershell
cd F:\豆包文件\代码\2026-12-25_FlowStudio绿色版
.\build-inplace.ps1 -Version 1.4.3
.\publish-channel.ps1 -Version 1.4.3 -Notes "第一行|第二行"
.\make-full-package.ps1 -Version 1.4.3
```

推送凭据放在 Windows 凭据管理器（`git:https://gitee.com`），Gitee 私人令牌只勾了 `projects` 权限，任何文件里都没有明文。

> 更新包不要超过 20 MB（jsDelivr 单文件上限）。
