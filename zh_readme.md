# Nitrox Linux 本地启动与重建说明

本文记录当前仓库在 Linux x64 下的本地构建、重建和启动方式。

## 结论

不要从 `Nitrox.Launcher/bin/Release/net10.0/linux-x64/publish` 启动，也不要用 `dotnet publish` 产物作为本地运行目录。

该仓库的 `Nitrox.Shared.targets` 明确不支持 publish 流程。正确的运行目录是：

```bash
Nitrox.Launcher/bin/Release/net10.0/linux-x64
```

这个目录的预期布局是：

```text
Nitrox.Launcher/bin/Release/net10.0/linux-x64/
├── Nitrox.Launcher
├── Nitrox.Launcher.dll
├── Nitrox.Server.Subnautica
├── Nitrox.Server.Subnautica.dll
├── Resources/
└── lib/
```

服务器的自定义程序集解析器会从同级 `lib/` 目录加载依赖。如果从 `publish/` 子目录启动，常见错误是：

```text
Could not load file or assembly 'Microsoft.Extensions.Configuration'
```

或后续类似的 `Microsoft.Extensions.*` 缺失错误。

## 重建方法

在仓库根目录执行：

```bash
cd /home/hao/Nitrox
dotnet build Nitrox.Launcher/Nitrox.Launcher.csproj -c Release -r linux-x64
```

如果本机 .NET 10 SDK 因 NuGet 审计告警导致构建失败，可以先尝试关闭这类告警：

```bash
dotnet build Nitrox.Launcher/Nitrox.Launcher.csproj -c Release -r linux-x64 -p:NoWarn=NU1903
```

如果需要单独刷新服务器项目的 RID restore：

```bash
dotnet restore Nitrox.Server.Subnautica/Nitrox.Server.Subnautica.csproj -r linux-x64 -p:NoWarn=NU1903
```

构建完成后，确认 launcher 输出目录的 `lib/` 里存在服务器需要的依赖：

```bash
find Nitrox.Launcher/bin/Release/net10.0/linux-x64/lib -maxdepth 1 -name 'Microsoft.Extensions.Configuration.dll' -print
find Nitrox.Launcher/bin/Release/net10.0/linux-x64/lib -maxdepth 1 -name 'Microsoft.Extensions.Hosting.dll' -print
find Nitrox.Launcher/bin/Release/net10.0/linux-x64/lib -maxdepth 1 -name 'Microsoft.Extensions.Configuration.CommandLine.dll' -print
```

如果这些文件缺失，说明输出布局不完整，启动时会在服务器进程中报程序集加载错误。

## 启动方法

推荐直接启动 launcher：

```bash
cd /home/hao/Nitrox/Nitrox.Launcher/bin/Release/net10.0/linux-x64
dotnet Nitrox.Launcher.dll
```

或者启动 apphost：

```bash
cd /home/hao/Nitrox/Nitrox.Launcher/bin/Release/net10.0/linux-x64
./Nitrox.Launcher
```

不要进入 `publish/` 子目录启动：

```bash
# 不推荐
cd /home/hao/Nitrox/Nitrox.Launcher/bin/Release/net10.0/linux-x64/publish
dotnet Nitrox.Launcher.dll
```

## 直接启动服务器用于排查

通常不需要手动启动服务器，launcher 会负责传参和管理服务器进程。

如果只想排查服务器启动，可以从正确输出目录执行：

```bash
cd /home/hao/Nitrox/Nitrox.Launcher/bin/Release/net10.0/linux-x64
dotnet Nitrox.Server.Subnautica.dll \
  --save jxzh2020 \
  --game-path /home/hao/.local/share/Steam/steamapps/common/Subnautica \
  --embedded
```

如果需要指定 Nitrox 数据目录，`--data-path` 要放在 `--embedded` 前面：

```bash
dotnet Nitrox.Server.Subnautica.dll \
  --save jxzh2020 \
  --game-path /home/hao/.local/share/Steam/steamapps/common/Subnautica \
  --data-path /tmp/nitrox-startup-check \
  --embedded
```

`--embedded` 是布尔参数，放在中间时可能把后面的参数名当成它的值，导致类似错误：

```text
Failed to convert configuration value '--data-path' at 'embedded' to type 'System.Boolean'
```

## 常见问题

### zsh 提示 no matches found

在 zsh 里执行类似命令时：

```bash
cp Microsoft.Extensions.Configuration*.dll lib/
```

如果当前目录没有匹配文件，zsh 会直接报：

```text
zsh: no matches found
```

这不是 Nitrox 自身错误，而是 shell 通配符行为。正确做法是不要从 `publish/` 手动拼目录，重新执行推荐的 `dotnet build`。

### save 文件位置迁移提示

如果启动时看到：

```text
It looks like you have save files in the previous location at '~/.config/Nitrox/saves'
```

说明 Nitrox 现在遵循 XDG 目录规范，需要把旧存档移动到：

```bash
~/.local/share/Nitrox/saves
```

### sandbox 或受限环境中的 Permission denied

在受限沙箱中直接启动服务器可能会遇到日志目录只读或 socket 创建被拒绝，例如：

```text
Read-only file system : '~/.local/state/Nitrox/logs/...'
System.Net.Sockets.SocketException (13): Permission denied
```

这些是运行环境限制，不是前面的 `Microsoft.Extensions.*` 程序集缺失问题。正常桌面 shell 下运行 launcher 时通常不会触发这些沙箱限制。
