# Welcome to the VmOps wiki!

VmOps 是基于 PowerCLI / PowerShell 开发的 Windows 平台 vSphere 运维工具。
仅支持 Windows，用于虚拟机日常运维管理，拉起 VMRC 控制台（不自动填充系统账号密码），凭据使用 Windows DPAPI 加密。

## ✨ 功能清单
- 虚拟机列表查看、开关机、重启、克隆
- 磁盘增删、快照管理
- ISO 挂载、VMRC 控制台唤起
- 高危操作二次确认，自带审计记录

## 📖 文档导航
- [快速上手](Getting-Started)
- [配置说明](Configuration)
- [安全说明](Security)
- [FAQ](FAQ)

## ⚠️ 重要提示
- 仅 Windows 平台运行，依赖 PowerCLI
- 不支持免密登录，控制台需要手动输入虚拟机系统密码
- 加密凭据绑定当前 Windows 用户，换用户无法解密

## 📦 仓库地址
https://github.com/hack003/VmOps
