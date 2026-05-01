# 节点与 Agent

J-Board 的节点能力分为 3x-ui 兼容模式和 Pro Agent 直管模式。两种模式可以共存，适合从 3x-ui 逐步迁移到 Agent。

## 3x-ui 兼容模式

3x-ui 兼容模式下：

- 3x-ui 负责 Xray 入站、协议参数、客户端真实配置和 Xray 进程。
- J-Board 保存节点连接信息。
- J-Board 通过 3x-ui API 同步入站。
- 用户购买代理套餐后，J-Board 调用 3x-ui 添加 client。
- 订阅暂停、恢复、删除会调用 3x-ui 更新或删除 client。
- Agent 只作为旁路探针，不修改 3x-ui。

适合已经有成熟 3x-ui 节点的部署。

## Pro Agent 直管模式

Pro Agent 模式下：

- Agent 安装 Xray Core。
- Agent 暴露带 Token 的控制 API。
- J-Board 后台创建、编辑、删除入站。
- Agent 写入 Xray 配置并监督 Xray 进程。
- 用户购买套餐时，J-Board 直接通过 Agent 添加 client。
- 暂停、恢复、删除、重置访问都会同步到 Agent。

适合希望减少 3x-ui 依赖、让 J-Board 成为节点控制面的部署。

## Agent 两种运行模式

| 模式 | 名称 | 行为 |
| --- | --- | --- |
| `probe` | 旁路探测 | 上报心跳、三网延迟、三网路由、Xray access log；不管理 Xray。 |
| `managed` | Pro 接管 | 在 probe 能力基础上管理 Xray Core、入站、客户端和配置重载。 |

3x-ui 节点应使用 `probe`，避免同一台机器运行两个控制面争夺 Xray。Pro Agent 节点使用 `managed`。

## Agent 上报内容

Agent 会向面板上报：

- 心跳：版本、主机名、系统、架构、模式、控制地址、Xray 日志可读状态。
- 三网延迟：电信、联通、移动 TCP connect 延迟。
- 三网路由：调用 nexttrace 采集路径，服务端再归一化线路分类。
- Xray access log：聚合真实来源 IP、client email、目标、连接数、不同目标数。

这些数据会用于：

- 前台线路体验。
- 线路推荐。
- 节点详情页。
- 订阅风控证据。
- 风险报告。

## Pro 入站模板

Pro Agent 入站后台采用可视化表单，不要求管理员手写 Xray JSON。

内置模板包括：

- VLESS Reality Vision。
- VLESS XHTTP Reality。
- VLESS gRPC Reality。
- VLESS WS TLS。
- VMess WS TLS。
- VMess TCP。
- Trojan TCP TLS。
- Trojan gRPC TLS。
- Shadowsocks AEAD TCP/UDP。
- Hysteria2 TLS H3。

Reality 模板会自动生成 X25519 私钥、公钥、目标站点、Server Names 和 Short IDs。目标站点会优先选择可在中国大陆访问的海外大厂域名，例如 Apple、Microsoft、NVIDIA 等。

## 节点创建流程

3x-ui 节点：

1. 后台添加节点，类型选择 3x-ui。
2. 填写面板地址、用户名和密码。
3. 测试连接。
4. 同步入站。
5. 创建套餐并绑定入站。
6. 节点页生成 Agent Token，安装 `probe` 模式 Agent。

Pro Agent 节点：

1. 后台添加节点，类型选择 Pro Agent。
2. 点击创建后复制一键安装命令。
3. 在节点机执行命令。
4. Agent 首次心跳回填控制地址。
5. 后台创建入站。
6. 创建套餐并绑定 Agent 入站。
7. 用户购买后自动下发 client。

## 常用 Agent 命令

查看状态：

```bash
systemctl status jboard-agent --no-pager -l
```

查看日志：

```bash
journalctl -u jboard-agent -n 100 --no-pager
journalctl -u jboard-agent -f --no-pager
```

只看 Xray access log 采集：

```bash
journalctl -u jboard-agent -f --no-pager | grep --line-buffered xray-log
```

查看环境文件：

```bash
cat /etc/jboard-agent.env
```

查看 access log offset：

```bash
cat /var/lib/jboard-agent/xray-log-state.json
```

## 安全建议

- Agent Token 不要外传。
- Pro Agent 控制端口不要裸露给公网所有来源。
- 建议用防火墙、内网、WireGuard、反向代理鉴权或源 IP 白名单保护控制 API。
- 3x-ui 面板同样建议限制来源 IP。
- Xray access log 包含用户真实 IP、目标和 client email，应按敏感数据处理。
