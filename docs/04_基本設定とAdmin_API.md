# 第4章 基本設定と Admin API

---

## 4.1 Admin API の概要

Admin API は Kong の設定を管理するための **RESTful API** です。  
デフォルトで `http://localhost:8001` でリッスンしています。

### Admin API の基本

```
Admin API エンドポイント一覧

GET    /                    → Kong ノード情報
GET    /status              → ステータス情報
GET    /services            → Service 一覧
POST   /services            → Service 作成
GET    /services/{id}       → Service 取得
PATCH  /services/{id}       → Service 更新
PUT    /services/{id}       → Service 作成/更新
DELETE /services/{id}       → Service 削除
GET    /routes              → Route 一覧
POST   /routes              → Route 作成
GET    /plugins             → Plugin 一覧
POST   /plugins             → Plugin 作成
GET    /consumers           → Consumer 一覧
POST   /consumers           → Consumer 作成
GET    /upstreams           → Upstream 一覧
POST   /upstreams           → Upstream 作成
GET    /tags/{tag}          → タグでフィルタ
```

### 共通レスポンス形式

```bash
# 一覧取得時のレスポンス形式
{
  "data": [
    { ... },
    { ... }
  ],
  "next": "/services?offset=xxxx"   # ページネーション
}

# ページネーション
# デフォルトは100件ずつ
curl http://localhost:8001/services?size=50         # 取得件数指定
curl http://localhost:8001/services?offset=xxxx     # 次のページ
```

---

## 4.2 Service の作成・管理

### Service の CRUD 操作

```bash
# =====================
# CREATE - Service 作成
# =====================

# 方法1: 個別パラメータで指定
curl -i -X POST http://localhost:8001/services \
  --data "name=user-service" \
  --data "protocol=http" \
  --data "host=httpbin" \
  --data "port=80" \
  --data "path=/anything"

# 方法2: url ショートハンドで指定
curl -i -X POST http://localhost:8001/services \
  --data "name=order-service" \
  --data "url=http://httpbin:80/anything"

# 方法3: JSON で指定
curl -i -X POST http://localhost:8001/services \
  -H "Content-Type: application/json" \
  -d '{
    "name": "product-service",
    "url": "http://httpbin:80",
    "retries": 3,
    "connect_timeout": 30000,
    "read_timeout": 30000,
    "write_timeout": 30000,
    "tags": ["production", "v1"]
  }'

# =====================
# READ - Service 取得
# =====================

# 全件取得
curl -s http://localhost:8001/services | python -m json.tool

# 名前で取得
curl -s http://localhost:8001/services/user-service | python -m json.tool

# IDで取得
curl -s http://localhost:8001/services/{service-id} | python -m json.tool

# =====================
# UPDATE - Service 更新
# =====================

# PATCH: 指定フィールドのみ更新
curl -i -X PATCH http://localhost:8001/services/user-service \
  --data "retries=10" \
  --data "read_timeout=120000"

# PUT: 全フィールドを置き換え（存在しなければ作成）
curl -i -X PUT http://localhost:8001/services/user-service \
  -H "Content-Type: application/json" \
  -d '{
    "name": "user-service",
    "url": "http://httpbin:80/anything",
    "retries": 5
  }'

# =====================
# DELETE - Service 削除
# =====================
curl -i -X DELETE http://localhost:8001/services/user-service
# ※ 紐づく Route を先に削除する必要がある
```

---

## 4.3 Route の作成・管理

### Route の作成パターン

```bash
# =====================
# パスベースのルーティング
# =====================
curl -i -X POST http://localhost:8001/services/user-service/routes \
  --data "name=users-route" \
  --data "paths[]=/api/v1/users" \
  --data "strip_path=true"

# =====================
# ホストベースのルーティング
# =====================
curl -i -X POST http://localhost:8001/services/user-service/routes \
  --data "name=users-host-route" \
  --data "hosts[]=users.api.example.com"

# =====================
# メソッドベースのルーティング
# =====================
# GET のみ受け付けるルート
curl -i -X POST http://localhost:8001/services/user-service/routes \
  --data "name=users-get-route" \
  --data "paths[]=/api/v1/users" \
  --data "methods[]=GET"

# POST/PUT のみ受け付けるルート
curl -i -X POST http://localhost:8001/services/user-service/routes \
  --data "name=users-write-route" \
  --data "paths[]=/api/v1/users" \
  --data "methods[]=POST" \
  --data "methods[]=PUT"

# =====================
# ヘッダーベースのルーティング
# =====================
curl -i -X POST http://localhost:8001/services/user-service/routes \
  -H "Content-Type: application/json" \
  -d '{
    "name": "users-v2-route",
    "paths": ["/api/users"],
    "headers": {
      "X-Api-Version": ["v2"]
    }
  }'

# =====================
# 複合条件のルーティング
# =====================
curl -i -X POST http://localhost:8001/services/user-service/routes \
  -H "Content-Type: application/json" \
  -d '{
    "name": "users-complex-route",
    "protocols": ["https"],
    "methods": ["GET", "POST"],
    "hosts": ["api.example.com"],
    "paths": ["/v2/users"],
    "strip_path": true,
    "preserve_host": true
  }'
```

### 正規表現ルーティング

```bash
# 正規表現パスでのルーティング
curl -i -X POST http://localhost:8001/services/user-service/routes \
  -H "Content-Type: application/json" \
  -d '{
    "name": "user-by-id-route",
    "paths": ["~/users/(?P<user_id>\\d+)"],
    "strip_path": false
  }'

# マッチ例:
#   /users/123    → マッチ ✓
#   /users/abc    → マッチ ✗
#   /users/       → マッチ ✗
```

### Route の一覧と確認

```bash
# 全ルート一覧
curl -s http://localhost:8001/routes | python -m json.tool

# 特定 Service に紐づくルート一覧
curl -s http://localhost:8001/services/user-service/routes | python -m json.tool

# ルート詳細
curl -s http://localhost:8001/routes/users-route | python -m json.tool
```

---

## 4.4 Upstream / Target の設定

### ロードバランシングの設定

```bash
# =====================
# Step 1: Upstream 作成
# =====================
curl -i -X POST http://localhost:8001/upstreams \
  -H "Content-Type: application/json" \
  -d '{
    "name": "user-service-upstream",
    "algorithm": "round-robin",
    "hash_on": "none",
    "healthchecks": {
      "active": {
        "healthy": {
          "interval": 5,
          "successes": 3
        },
        "unhealthy": {
          "interval": 5,
          "tcp_failures": 3,
          "http_failures": 3,
          "http_statuses": [429, 500, 503]
        },
        "http_path": "/health",
        "timeout": 3,
        "concurrency": 10
      },
      "passive": {
        "healthy": {
          "successes": 5,
          "http_statuses": [200, 201, 202, 203, 204, 205, 206]
        },
        "unhealthy": {
          "tcp_failures": 3,
          "http_failures": 3,
          "http_statuses": [429, 500, 503]
        }
      }
    }
  }'

# =====================
# Step 2: Target 追加
# =====================
# バックエンドサーバー1
curl -i -X POST http://localhost:8001/upstreams/user-service-upstream/targets \
  --data "target=httpbin:80" \
  --data "weight=100"

# バックエンドサーバー2（もう一台あれば）
curl -i -X POST http://localhost:8001/upstreams/user-service-upstream/targets \
  --data "target=httpbin2:80" \
  --data "weight=100"

# =====================
# Step 3: Service の host を Upstream 名に変更
# =====================
curl -i -X PATCH http://localhost:8001/services/user-service \
  --data "host=user-service-upstream"
# ※ Service の host を Upstream の name にするとロードバランシングが有効になる

# =====================
# Target の確認
# =====================
# 全 Target 一覧
curl -s http://localhost:8001/upstreams/user-service-upstream/targets | python -m json.tool

# ヘルス状態の確認
curl -s http://localhost:8001/upstreams/user-service-upstream/health | python -m json.tool
```

### ヘルスチェックの仕組み

```
┌──────────────────────────────────────────────────┐
│            ヘルスチェックの2つの方式               │
├──────────────────────────────────────────────────┤
│                                                  │
│  【アクティブヘルスチェック】                      │
│     Kong → 定期的に /health に GET リクエスト      │
│     → レスポンスを見て healthy/unhealthy を判定    │
│                                                  │
│     設定例:                                       │
│       interval: 5秒ごと                           │
│       successes: 3回連続成功 → healthy            │
│       http_failures: 3回連続失敗 → unhealthy      │
│       http_path: /health                          │
│                                                  │
│  【パッシブヘルスチェック（サーキットブレーカー）】  │
│     実際のトラフィックの結果を監視                  │
│     → 失敗が閾値を超えたら unhealthy にマーク      │
│     → 別の Target にトラフィックを振り替え          │
│                                                  │
│     ※ パッシブでは unhealthy → healthy への       │
│       自動復帰はなし（アクティブと併用推奨）        │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## 4.5 Consumer の管理

```bash
# =====================
# Consumer 作成
# =====================
curl -i -X POST http://localhost:8001/consumers \
  -H "Content-Type: application/json" \
  -d '{
    "username": "mobile-app",
    "custom_id": "app-001",
    "tags": ["mobile", "production"]
  }'

curl -i -X POST http://localhost:8001/consumers \
  -H "Content-Type: application/json" \
  -d '{
    "username": "web-frontend",
    "custom_id": "web-001",
    "tags": ["web", "production"]
  }'

# =====================
# Consumer に認証情報を追加
# =====================

# Key Authentication の資格情報
curl -i -X POST http://localhost:8001/consumers/mobile-app/key-auth \
  --data "key=my-mobile-api-key"

# Basic Authentication の資格情報
curl -i -X POST http://localhost:8001/consumers/web-frontend/basic-auth \
  --data "username=webuser" \
  --data "password=webpass123"

# JWT の資格情報
curl -i -X POST http://localhost:8001/consumers/mobile-app/jwt

# =====================
# Consumer 一覧
# =====================
curl -s http://localhost:8001/consumers | python -m json.tool

# Consumer に紐づくプラグイン
curl -s http://localhost:8001/consumers/mobile-app/plugins | python -m json.tool
```

---

## 4.6 宣言的設定（Declarative Configuration）

DB-less モードまたは decK で使用する YAML 形式の設定ファイルです。

### 完全な設定例

```yaml
# kong.yml - 宣言的設定ファイル
_format_version: "3.0"
_transform: true

# ===========================
# サービス定義
# ===========================
services:
  # --- ユーザーサービス ---
  - name: user-service
    url: http://user-api:8080
    retries: 3
    connect_timeout: 30000
    read_timeout: 60000
    write_timeout: 60000
    tags:
      - core
      - v1

    routes:
      - name: user-list-route
        paths:
          - /api/v1/users
        methods:
          - GET
        strip_path: true

      - name: user-crud-route
        paths:
          - /api/v1/users
        methods:
          - POST
          - PUT
          - DELETE
        strip_path: true

    plugins:
      - name: rate-limiting
        config:
          minute: 100
          policy: local

      - name: key-auth
        config:
          key_names:
            - X-API-Key
            - apikey

  # --- 注文サービス ---
  - name: order-service
    url: http://order-api:8080
    tags:
      - core
      - v1

    routes:
      - name: order-route
        paths:
          - /api/v1/orders
        strip_path: true

    plugins:
      - name: rate-limiting
        config:
          minute: 50
          policy: local

# ===========================
# アップストリーム定義
# ===========================
upstreams:
  - name: user-api-upstream
    algorithm: round-robin
    targets:
      - target: user-api-1:8080
        weight: 100
      - target: user-api-2:8080
        weight: 100

# ===========================
# コンシューマー定義
# ===========================
consumers:
  - username: mobile-app
    custom_id: mobile-001
    tags:
      - mobile
    keyauth_credentials:
      - key: mobile-secret-key-001

  - username: web-client
    custom_id: web-001
    tags:
      - web
    keyauth_credentials:
      - key: web-secret-key-001

# ===========================
# グローバルプラグイン
# ===========================
plugins:
  - name: correlation-id
    config:
      header_name: X-Request-ID
      generator: uuid
      echo_downstream: true

  - name: file-log
    config:
      path: /dev/stdout
      reopen: false
```

### 宣言的設定の読み込み

```bash
# DB-less モードで設定ファイルを反映
# 方法1: 環境変数で指定（起動時）
KONG_DATABASE=off
KONG_DECLARATIVE_CONFIG=/etc/kong/kong.yml

# 方法2: Admin API で動的に読み込み（DB-less モード時）
curl -X POST http://localhost:8001/config \
  -F config=@kong.yml

# 設定の検証（文法チェック）
kong config parse kong.yml
```

---

## 4.7 decK による設定管理

**decK** は Kong の宣言的設定を管理するための CLI ツールです。  
Infrastructure as Code（IaC）のアプローチで Kong を管理できます。

### decK のインストール

```bash
# macOS
brew install kong/deck/deck

# Windows (Chocolatey)
choco install deck

# Docker
docker run --rm kong/deck:latest version
```

### decK の基本操作

```bash
# =====================
# 現在の設定をエクスポート（dump）
# =====================
deck gateway dump -o kong-config.yaml
# → 現在の Kong の設定が kong-config.yaml に出力される

# =====================
# 設定の差分確認（diff）
# =====================
deck gateway diff kong-config.yaml
# → 現在の Kong と設定ファイルの差分を表示

# =====================
# 設定の適用（sync）
# =====================
deck gateway sync kong-config.yaml
# → 設定ファイルの内容を Kong に適用（差分のみ）

# =====================
# 設定のバリデーション（validate）
# =====================
deck file validate kong-config.yaml
# → 設定ファイルの文法チェック

# =====================
# Kong への接続設定
# =====================
# より詳細な接続設定
deck gateway dump \
  --kong-addr http://localhost:8001 \
  --headers "Kong-Admin-Token:your-token" \
  -o kong-config.yaml

# =====================
# 全設定のリセット（注意！）
# =====================
deck gateway reset
# → Kong の全設定を削除
```

### decK を使った GitOps ワークフロー

```
┌─────────────────────────────────────────────────────┐
│                  GitOps Workflow                     │
│                                                     │
│   1. deck gateway dump → kong.yaml をエクスポート    │
│   2. kong.yaml を Git にコミット                     │
│   3. kong.yaml を編集（新 Service / Route 追加等）   │
│   4. deck gateway diff → 変更内容を確認              │
│   5. deck gateway sync → Kong に適用                 │
│   6. 変更した kong.yaml を Git にコミット            │
│                                                     │
│   CI/CD パイプライン:                                │
│   PR マージ → deck gateway sync → 自動デプロイ       │
└─────────────────────────────────────────────────────┘
```

---

## 第4章 まとめ

```
【Key Takeaways】

1. Admin API は RESTful な設計で全ての設定操作が可能
2. Service → Route → Upstream → Target の順で設定するのが基本フロー
3. Consumer は API 利用者を表し、認証情報と紐づく
4. ヘルスチェックはアクティブとパッシブの2方式があり、併用推奨
5. 宣言的設定（YAML）で設定をコード管理できる
6. decK を使えば GitOps ワークフローで Kong を運用できる
```

### ハンズオン課題

1. 以下の構成を Admin API で作成してください：
   - Service: `test-service`（httpbin を指す）
   - Route: `/api/test` でアクセス可能
   - Consumer: `test-user`
2. 作成した設定を `deck gateway dump` でエクスポートしてください
3. エクスポートした YAML に新しい Route を追加し、`deck gateway sync` で反映してください
4. `deck gateway diff` で差分を確認する練習をしてください

---

[前の章へ ← 第3章 インストール](./03_インストールと環境構築.md) | [次の章へ → 第5章 プラグインシステム](./05_プラグインシステム.md)
