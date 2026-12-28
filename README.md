# network-info

Cloudflare WARP + Asia CF 优选线路的 Clash / Mihomo 配置（模板版）。

- `config.yaml`：44 个节点，40 条亚洲线路（日本 / 韩国 / 香港 / 新加坡各 10 条）放一个 `url-test` 自动选最快组，不按地区分组；WARP 单独放一个 `fallback` 顺序组，WARP-JP 在最前面、借道亚洲组中转，日本全挂自动退直连；国内流量直连，其余走线路。
- 亚洲线路来源：GitHub 公开聚合 byJoey/cfnew-ipdb，2026-12-28 拉取，每条本地实测 4 次。
- WARP 入口（端口 2408，MTU 1280）：162.159.192.63、162.159.193.219、162.159.195.245。

## 使用前必须替换占位符（不要把填好后的文件推到公开仓库）

- `__WARP_PRIVATE_KEY__`：wgcf 注册的 WARP 私钥，填 4 处。
- `__VLESS_UUID__` / `__YOUR_WORKERS_DOMAIN__`：你自己的 Cloudflare Workers / Pages VLESS 的 UUID 与域名，填 40 处。

## 注意

- 本仓库里的延迟是在美国 VM 上测的，不代表国内家里的延迟；`generate_204` 在该出口上全部返回 403（Cloudflare 验证页），入选按“拿到 HTTP 响应 + 耗时”算，家里请按 `curl --resolve cp.cloudflare.com:443:<IP> https://cp.cloudflare.com/generate_204` 复测，并用 `https://cp.cloudflare.com/cdn-cgi/trace` 看 `colo`（LAX 即被绕去洛杉矶）。
- WARP 入口在本机无法做真实 WireGuard 握手（沙箱禁出站 UDP），家里请用客户端实测后调整。
- 钉版本引用示例：`https://testingcf.jsdelivr.net/gh/fanchcho/network-info@<commit>/config.yaml`
