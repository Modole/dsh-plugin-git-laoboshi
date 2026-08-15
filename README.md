# Git 版本中心 · Laoboshi DSH Plugin

为 DSH 提供受约束的 Git Agent 工具和劳博士桌面版本中心。

## Install

```bash
dsh plugin --profile web add https://github.com/Modole/dsh-plugin-git-laoboshi.git
```

Restart `dsh web` after installation. DSH reads the `dsh.bundle` manifest and adds this package to the selected profile.

## Origin and author

Extracted from the built-in capability in [Laoboshi Agent Studio](https://github.com/Modole/laobos-agent-studio). Author: Modole.

## Security

Plugins execute with the current user's permissions. Review the source before installation and never post credentials, SSH private keys, or local runtime databases in issues.

## License

MIT
