# network-info

Cloudflare WARP 纯版的 Clash / Mihomo 配置（模板版），2026-12-29 自动更新，16 个节点。

- `config.yaml`：16 个 WARP 直连节点（WireGuard，端口 2408，MTU 1280），按本机实测延迟从快到慢排进一个 `fallback` 顺序组 `WARP优选`：WARP-1 → … → WARP-16，国内流量直连，其余走 WARP。
- 节点（本机 HTTPS-443 路径延迟，4 次实测平均）：162.159.194.217（0.38 s）、162.159.192.216（0.54 s）、162.159.194.86（0.58 s）、162.159.192.148（0.61 s）、162.159.192.65（0.62 s）、162.159.195.75（0.62 s）、162.159.193.44（0.65 s）、162.159.195.100（0.65 s）、162.159.194.149（0.66 s）、162.159.199.251（0.66 s）、162.159.193.160（0.66 s）、162.159.192.222（0.66 s）、162.159.195.24（0.69 s）、162.159.195.40（0.69 s）、162.159.199.57（0.72 s）、162.159.192.206（0.73 s）。
- 2026-12-28 22:17 用户决定不要 VLESS：40 条亚洲 VLESS 线路和 WARP-JP 日本中转节点已全部去掉。edgetunnel（cmliu/edgetunnel 2.1）部署在 `proxy.fanchcho.workers.dev` 上报 Error 1101，未解决即停用。

## 节点来源仓库

- [giromo/SUB](https://github.com/giromo/sub) — WARP Endpoint Scanner，每天自动测速更新前 10 名
- [byJoey/warp-masque-actions](https://github.com/byJoey/warp-masque-actions) — 57 个 MASQUE 节点，入口段 162.159.198/199
- [bepass-org/warp-plus](https://github.com/bepass-org/warp-plus) — WARP 扫描器，扫描段 162.159.192/195、188.114.96-98
- [Auraflare/1.1.1.1](https://github.com/Auraflare/1.1.1.1/wiki/%E2%98%81-Cloudflare:-WARP) — WARP 可用 IP 全表
- [kenzok8/openwrt-usque](https://github.com/kenzok8/openwrt-usque) — 预设入口 162.159.198.1/.2/.3、192.1、193.1、195.1、204.1

## 使用前必须替换占位符（不要把填好后的文件推到公开仓库）

- `__WARP_PRIVATE_KEY__`：wgcf 注册的 WARP 私钥，填 16 处。

## 注意

- 198/199 段是其他仓库的 MASQUE 入口，本机只测了 HTTPS-443 路径延迟，WireGuard 2408 在该段上是否可用未验证（沙箱禁出站 UDP），家里实测若握手失败，fallback 会自动跳过。
- 本仓库里的延迟是在美国 VM 上测的，不代表国内家里的延迟；`generate_204` 在该出口上全部返回 403（Cloudflare 验证页），入选按“拿到 HTTP 响应 + 耗时”算，家里请按 `curl --resolve cp.cloudflare.com:443:<IP> https://cp.cloudflare.com/generate_204` 复测，并用 `https://cp.cloudflare.com/cdn-cgi/trace` 看 `colo`（LAX 即被绕去洛杉矶）。
- WARP 入口在本机无法做真实 WireGuard 握手（沙箱禁出站 UDP），家里请用客户端实测后调整。
- 固定订阅地址（只变内容，不变地址）：`https://testingcf.jsdelivr.net/gh/fanchcho/network-info@main/config.yaml`
- 如需钉住某一版（内容不变），再用 commit 链接：`https://testingcf.jsdelivr.net/gh/fanchcho/network-info@<commit>/config.yaml`
