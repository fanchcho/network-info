# network-info

Cloudflare WARP 纯版的 Clash / Mihomo 配置（模板版），2026-12-28 22:18 更新。

- `config.yaml`：只剩 3 个节点，全部是 WARP 直连（WireGuard，端口 2408，MTU 1280），放一个 `fallback` 顺序组 `WARP优选`：WARP-1 → WARP-2 → WARP-3，国内流量直连，其余走 WARP。
- WARP 入口：162.159.192.63（本机 HTTPS 路径延迟约 0.54 s）、162.159.193.219（约 0.65 s）、162.159.195.245（约 0.71 s）。
- 2026-12-28 22:17 用户决定不要 VLESS：40 条亚洲 VLESS 线路和 WARP-JP 日本中转节点已全部去掉（WARP-JP 依赖已删除的 VLESS 组做中转）。edgetunnel（cmliu/edgetunnel 2.1）部署在 `proxy.fanchcho.workers.dev` 上报 Error 1101，未解决即停用。

## 使用前必须替换占位符（不要把填好后的文件推到公开仓库）

- `__WARP_PRIVATE_KEY__`：wgcf 注册的 WARP 私钥，填 3 处。

## 注意

- 本仓库里的延迟是在美国 VM 上测的，不代表国内家里的延迟；`generate_204` 在该出口上全部返回 403（Cloudflare 验证页），入选按“拿到 HTTP 响应 + 耗时”算，家里请按 `curl --resolve cp.cloudflare.com:443:<IP> https://cp.cloudflare.com/generate_204` 复测，并用 `https://cp.cloudflare.com/cdn-cgi/trace` 看 `colo`（LAX 即被绕去洛杉矶）。
- WARP 入口在本机无法做真实 WireGuard 握手（沙箱禁出站 UDP），家里请用客户端实测后调整。
- 钉版本引用示例：`https://testingcf.jsdelivr.net/gh/fanchcho/network-info@<commit>/config.yaml`
