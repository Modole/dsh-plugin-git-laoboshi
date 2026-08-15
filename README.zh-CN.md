# Git 版本中心 · 劳博士 DSH 插件

为 DSH 提供受约束的 Git Agent 工具和劳博士桌面版本中心。

## 安装

```bash
dsh plugin --profile web add https://github.com/Modole/dsh-plugin-git-laoboshi.git
```

安装后重启 `dsh web`。DSH 会读取 `dsh.bundle` manifest，并自动把本插件加入当前 profile。

## 来源与作者

本插件从 [劳博士 Agent Studio](https://github.com/Modole/laobos-agent-studio) 的内置能力独立整理而来。作者：Modole。

## 安全

插件代码以当前用户权限运行。安装前请审阅源码；不要把密钥、SSH 私钥或本机运行数据库提交到 Issue。

## 许可证

MIT
