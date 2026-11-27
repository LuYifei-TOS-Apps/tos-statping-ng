# Statping-ng for TOS

Statping-ng periodically checks services and displays availability on a status page. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. In Docker Manager, open a terminal in the Statping-ng container. The administrator name is `admin`. The generated password is in `/app/.admin-password`, accessible to the service user and NAS administrators with Docker access.
2. Open the app or visit `http://NAS_IP:19179/` from a trusted network. Sign in to the administration dashboard and add an HTTP or TCP service you can monitor. The initial status page starts without sample external monitors.
3. Check that the service appears in the dashboard and that its expected response is reported. Carefully choose which services to list on a public status page. Use TLS for administrator access outside the trusted network.
4. Back up the TOS app data directory mounted at `/app`, which stores configuration, local credentials, SQLite data and logs. Docker Manager shows its NAS path. Review TOS data removal options before uninstalling or reinstalling.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。在 Docker 管理器的容器终端读取 `/app/.admin-password`，使用 `admin` 登录。在可信网络内从桌面打开应用，或访问 `http://NAS_IP:19179/`。

在管理面板添加获授权监测的 HTTP 或 TCP 服务，查看检测结果。初装状态页不加载示例外部监测项目。公开状态页时请确认哪些服务适合展示，对受信网络之外的管理员访问请使用 TLS。

卸载或重装前请备份挂载到 `/app` 的 TOS 应用数据目录并核对 TOS 数据选项。Docker 管理器会显示其 NAS 路径。配置、凭据、SQLite 数据及日志均保存在该目录。

[Upstream / 上游项目](https://github.com/statping-ng/statping-ng) · [Documentation / 使用文档](https://github.com/statping-ng/statping-ng/wiki) · [License / 许可证](https://github.com/statping-ng/statping-ng/blob/v0.93.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
