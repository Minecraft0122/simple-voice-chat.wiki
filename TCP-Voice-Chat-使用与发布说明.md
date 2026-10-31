# TCP Voice Chat 使用与发布说明

本仓库的 TCP 分支把客户端与服务端 Release 分开发布。客户端包只包含 Fabric、NeoForge、Forge、Quilt 模组；服务端包只包含 Paper、Bukkit、Velocity、BungeeCord 插件或代理包。

## UDP 与 TCP

客户端在登录后通过游戏通道协商语音传输协议。服务端配置项 **transport_preference** 控制首选顺序，例如：

- `udp,tcp`：优先 UDP，UDP 不可用时回退 TCP。
- `tcp,udp`：优先 TCP，TCP 不可用时回退 UDP。

客户端只会在收到服务端的可用状态和 SecretPacket 后启动麦克风；语音服务未启用或状态不可用时不会发送语音数据。

## 明文语音缓存

此分支默认启用服务器端语音审核缓存。服务器在网络层解密后把 Opus 音频帧以未加密文件写入缓存目录，默认保留 12 小时；可用 `voice_moderation_cache_enabled=false` 关闭，用 `voice_moderation_cache_hours` 调整保留时间。

缓存文件包含玩家 UUID、时间戳和音频帧，必须限制服务器文件权限。若不需要审核，建议关闭缓存。

## 代理与分布式部署

代理和后端必须同时允许所选协议的端口。代理会转发协商出的 UDP 或 TCP 模式，并校验 UUID 与路由元数据。使用外部语音服务时，客户端应从游戏服务端获得受信任的服务来源，后端负责向外部语音服务转发数据。

## Release

客户端和服务端使用不同的 Release 标签：

- `v2.6.24-tcp.3.1-client-<版本>`
- `v2.6.24-tcp.3.1-server-<版本>`

请让客户端与对应 Minecraft 版本和服务端包配套使用。1.21.4 上游分支没有 Paper、Bukkit、Velocity 或 BungeeCord 服务端模块，因此该版本的服务端 Release 仅用于明确说明不可用状态。

## 配置顺序建议

配置文件按“启用开关 → 传输选择 → 端口与代理 → 限流与审核 → 缓存保留时间”的顺序组织。修改传输协议或代理模式后，重启客户端和服务端以重新协商。