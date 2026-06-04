# smokeping-docker

LinuxServer.io の Smokeping を Tailscale の tailnet 内で動かす Docker Compose 構成です。

Smokeping は `tailscale` サービスのネットワーク名前空間を共有するため、監視先に `100.x.y.z`、MagicDNS 名、または tailnet 内 DNS 名をそのまま指定できます。Web UI も Tailscale IP/MagicDNS 経由で参照できます。

## Setup

```bash
cp .env.example .env
```

`.env` の `TS_AUTHKEY` を Tailscale の auth key に置き換えてください。

```bash
docker compose up -d
```

初回起動後、LinuxServer.io イメージが `smokeping/config` に設定ファイルを生成します。

## Access

Tailnet に HTTP で出す場合:

```bash
docker compose exec tailscale tailscale serve --bg --http=80 http://127.0.0.1:80
```

Tailnet から:

```text
http://smokeping:80/smokeping/smokeping.cgi
```

`smokeping` の部分は `.env` の `TS_HOSTNAME` に合わせてください。MagicDNS を使わない場合は Tailscale 管理画面に出る `100.x.y.z` の IP を使います。

転送設定の確認と解除:

```bash
docker compose exec tailscale tailscale serve status
docker compose exec tailscale tailscale serve reset
```

## Add Targets

初回起動後に `smokeping/config/Targets` を編集します。tailnet 上のホストを監視する場合は、`host` に MagicDNS 名または `100.x.y.z` の Tailscale IP を指定します。

設定変更後は Smokeping を再起動します。

```bash
docker compose restart smokeping
```

## Operations

```bash
docker compose ps
docker compose logs -f tailscale
docker compose logs -f smokeping
docker compose pull
docker compose up -d
```

Tailscale のノード状態は `tailscale/state`、Smokeping の設定と RRD データは `smokeping/config` と `smokeping/data` に残ります。
