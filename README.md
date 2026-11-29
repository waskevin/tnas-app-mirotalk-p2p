# MiroTalk P2P for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://p2p.mirotalk.com
- Docker 镜像：`mirotalk/p2p`（按官方当前镜像 digest 固定）
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

本 Compose 对齐官方 `docker-compose.template.yml`，使用非 root 用户、3000 端口和只读环境配置；TOS 宿主端口 10048 映射到容器 3000。首次部署必须把 `config/mirotalk.env` 中的 `JWT_KEY` 和 `API_KEY_SECRET` 换成随机长密钥，并按需启用 TURN。该应用为实时 WebRTC 服务，不保存业务数据库。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
