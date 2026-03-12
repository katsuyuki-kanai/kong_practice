# 第6章 Lua 基礎とカスタムプラグイン開発

---

## 6.1 Lua 言語の基礎

Kong のプラグインは **Lua** で記述されます。  
Lua は軽量・高速なスクリプト言語で、特にゲーム開発や組み込みシステムで広く使われています。  
Kong は **LuaJIT** (Just-In-Time コンパイラ) を使用しており、非常に高速に動作します。

### 基本構文

```lua
-- ===========================
-- コメント
-- ===========================
-- 1行コメント

--[[
  複数行コメント
  ブロックコメント
]]

-- ===========================
-- 変数と型
-- ===========================
-- Lua は動的型付け言語
local name = "Kong"           -- string（文字列）
local version = 3.9           -- number（数値）
local is_active = true        -- boolean（真偽値）
local nothing = nil           -- nil（値なし）

-- local をつけないとグローバル変数（非推奨）
-- Kong プラグインでは必ず local を使う
local x = 10

-- 型の確認
print(type(name))      -- "string"
print(type(version))   -- "number"
print(type(is_active)) -- "boolean"
print(type(nothing))   -- "nil"

-- ===========================
-- 文字列操作
-- ===========================
local greeting = "Hello"
local target = "World"

-- 文字列連結は .. 演算子
local message = greeting .. " " .. target   -- "Hello World"

-- 文字列長
local len = #message     -- 11
local len2 = string.len(message) -- 11

-- 文字列フォーマット
local formatted = string.format("Version: %s, Count: %d", "3.9", 42)

-- 文字列検索
local pos = string.find("Hello Kong", "Kong")  -- 7

-- 部分文字列
local sub = string.sub("Hello Kong", 1, 5)     -- "Hello"

-- 大文字/小文字変換
local upper = string.upper("hello")  -- "HELLO"
local lower = string.lower("HELLO")  -- "hello"

-- パターンマッチング（Luaの正規表現は独自構文）
local match = string.match("user-123", "(%d+)")  -- "123"
local replaced = string.gsub("hello world", "world", "Kong")  -- "hello Kong"

-- ===========================
-- 数値演算
-- ===========================
local a = 10
local b = 3

print(a + b)    -- 13（加算）
print(a - b)    -- 7（減算）
print(a * b)    -- 30（乗算）
print(a / b)    -- 3.3333...（除算）
print(a % b)    -- 1（剰余）
print(a ^ b)    -- 1000（べき乗）

-- 整数除算（Lua 5.3+、LuaJIT では math.floor を使用）
print(math.floor(a / b))  -- 3
```

### テーブル（配列 + 辞書）

```lua
-- ===========================
-- テーブル（Lua の最重要データ構造）
-- ===========================
-- Lua のテーブルは配列と辞書の両方の機能を持つ

-- 配列として使用（インデックスは 1 から始まる！）
local fruits = {"apple", "banana", "cherry"}
print(fruits[1])    -- "apple"（※ 0 ではなく 1 から）
print(fruits[2])    -- "banana"
print(#fruits)      -- 3（テーブルの長さ）

-- 辞書（ハッシュマップ）として使用
local user = {
  name = "John",
  age = 30,
  email = "john@example.com"
}
print(user.name)        -- "John"
print(user["email"])    -- "john@example.com"

-- ネストしたテーブル
local config = {
  database = {
    host = "localhost",
    port = 5432,
  },
  plugins = {"key-auth", "rate-limiting"},
}
print(config.database.host)   -- "localhost"
print(config.plugins[1])      -- "key-auth"

-- テーブル操作
local list = {1, 2, 3}
table.insert(list, 4)          -- 末尾に追加 → {1, 2, 3, 4}
table.insert(list, 2, 10)     -- 位置2に挿入 → {1, 10, 2, 3, 4}
table.remove(list, 1)          -- 位置1を削除 → {10, 2, 3, 4}
table.sort(list)               -- ソート → {2, 3, 4, 10}

-- テーブルの反復
-- ipairs: 配列部分を順番に（数値インデックス）
for i, v in ipairs(fruits) do
  print(i, v)  -- 1 "apple", 2 "banana", 3 "cherry"
end

-- pairs: 全要素を反復（辞書部分含む、順序不定）
for k, v in pairs(user) do
  print(k, v)  -- "name" "John", "age" 30, ...
end
```

### 制御構文

```lua
-- ===========================
-- 条件分岐
-- ===========================
local status = 200

if status == 200 then
  print("OK")
elseif status == 404 then
  print("Not Found")
elseif status >= 500 then
  print("Server Error")
else
  print("Unknown")
end

-- 論理演算子: and, or, not
if status >= 200 and status < 300 then
  print("Success")
end

-- Lua の真偽値: false と nil が偽、それ以外はすべて真
-- ※ 0 や "" (空文字列) も真なので注意！
if 0 then print("0 is truthy!") end       -- 出力される
if "" then print("empty is truthy!") end   -- 出力される

-- 三項演算子の代替（and/or パターン）
-- condition and true_value or false_value
local result = (status == 200) and "OK" or "Error"

-- ===========================
-- ループ
-- ===========================
-- while ループ
local i = 1
while i <= 5 do
  print(i)
  i = i + 1   -- Lua には ++ 演算子がない
end

-- for ループ（数値）
for i = 1, 10 do
  print(i)  -- 1 から 10
end

for i = 10, 1, -1 do
  print(i)  -- 10 から 1（ステップ -1）
end

-- for ループ（ジェネリック）
local colors = {"red", "green", "blue"}
for index, color in ipairs(colors) do
  print(index .. ": " .. color)
end

-- repeat...until ループ（do...while 相当）
local count = 0
repeat
  count = count + 1
until count >= 5

-- break でループを抜ける
for i = 1, 100 do
  if i > 10 then break end
  print(i)
end
```

### 関数

```lua
-- ===========================
-- 関数定義
-- ===========================
-- 基本的な関数
local function greet(name)
  return "Hello, " .. name .. "!"
end
print(greet("Kong"))  -- "Hello, Kong!"

-- 複数の戻り値（Lua の特徴的な機能）
local function divide(a, b)
  if b == 0 then
    return nil, "Division by zero"
  end
  return a / b, nil
end

local result, err = divide(10, 3)
if err then
  print("Error: " .. err)
else
  print("Result: " .. result)
end

-- 可変長引数
local function sum(...)
  local total = 0
  local args = {...}
  for _, v in ipairs(args) do
    total = total + v
  end
  return total
end
print(sum(1, 2, 3, 4, 5))  -- 15

-- クロージャ（関数内関数）
local function counter()
  local count = 0
  return function()
    count = count + 1
    return count
  end
end

local next_id = counter()
print(next_id())  -- 1
print(next_id())  -- 2
print(next_id())  -- 3

-- 無名関数（ラムダ）
local double = function(x) return x * 2 end
print(double(5))  -- 10
```

### モジュールシステム

```lua
-- ===========================
-- モジュール定義 (mymodule.lua)
-- ===========================
local _M = {}    -- モジュールテーブル

function _M.hello(name)
  return "Hello, " .. name
end

function _M.add(a, b)
  return a + b
end

return _M

-- ===========================
-- モジュールの使用
-- ===========================
local mymodule = require("mymodule")
print(mymodule.hello("Kong"))   -- "Hello, Kong"
print(mymodule.add(1, 2))       -- 3
```

### エラーハンドリング

```lua
-- ===========================
-- pcall（protected call）
-- ===========================
-- エラーが発生してもプログラムが停止しない

local ok, err = pcall(function()
  error("Something went wrong!")
end)

if not ok then
  print("Error caught: " .. err)
end

-- xpcall（拡張 pcall、エラーハンドラ付き）
local ok, result = xpcall(
  function()
    -- 実行する関数
    return 1 / 0
  end,
  function(err)
    -- エラーハンドラ
    return "Error: " .. tostring(err) .. "\n" .. debug.traceback()
  end
)
```

---

## 6.2 OpenResty / ngx_lua の基礎

Kong は **OpenResty**（Nginx + LuaJIT）上で動作します。  
OpenResty の `ngx` API を理解することが Kong プラグイン開発の基礎です。

### ngx API の主要機能

```lua
-- ===========================
-- ngx.var - Nginx 変数へのアクセス
-- ===========================
local uri = ngx.var.uri                -- リクエストURI
local host = ngx.var.host              -- ホスト名
local remote_addr = ngx.var.remote_addr -- クライアントIP
local scheme = ngx.var.scheme          -- http or https
local request_method = ngx.var.request_method -- GET, POST, etc.

-- ===========================
-- ngx.req - リクエスト操作
-- ===========================
local method = ngx.req.get_method()    -- HTTPメソッド取得
local headers = ngx.req.get_headers()  -- 全ヘッダー取得
local uri_args = ngx.req.get_uri_args() -- クエリパラメータ取得

ngx.req.read_body()                     -- ボディ読み取り
local body = ngx.req.get_body_data()    -- ボディデータ取得

-- ===========================
-- ngx.log - ログ出力
-- ===========================
ngx.log(ngx.ERR, "Error occurred: ", err)
ngx.log(ngx.WARN, "Warning message")
ngx.log(ngx.INFO, "Info message")
ngx.log(ngx.DEBUG, "Debug: ", variable)

-- ログレベル:
-- ngx.STDERR, ngx.EMERG, ngx.ALERT, ngx.CRIT,
-- ngx.ERR, ngx.WARN, ngx.NOTICE, ngx.INFO, ngx.DEBUG

-- ===========================
-- ngx.say / ngx.print - レスポンス出力
-- ===========================
ngx.say("Hello World")    -- 末尾に改行あり
ngx.print("Hello World")  -- 改行なし

-- ===========================
-- ngx.exit - リクエスト処理の終了
-- ===========================
ngx.status = 403
ngx.say('{"error": "Forbidden"}')
return ngx.exit(403)

-- ===========================
-- ngx.shared - 共有メモリ（ワーカー間で共有）
-- ===========================
local cache = ngx.shared.my_cache
cache:set("key", "value", 60)   -- 60秒のTTL
local val = cache:get("key")     -- 値を取得

-- ===========================
-- ngx.timer - タイマー処理
-- ===========================
ngx.timer.at(0, function(premature)
  if premature then return end
  -- 非同期で実行したい処理
  ngx.log(ngx.INFO, "Timer callback executed")
end)

-- ===========================
-- lua-resty-http - HTTP クライアント
-- ===========================
local http = require("resty.http")
local httpc = http.new()

local res, err = httpc:request_uri("http://example.com/api", {
  method = "GET",
  headers = {
    ["Content-Type"] = "application/json",
  },
  ssl_verify = false,
})

if not res then
  ngx.log(ngx.ERR, "HTTP request failed: ", err)
  return
end

ngx.log(ngx.INFO, "Status: ", res.status)
ngx.log(ngx.INFO, "Body: ", res.body)
```

---

## 6.3 Kong プラグイン開発キット（PDK）

**PDK (Plugin Development Kit)** は Kong がプラグイン開発者に提供する安定した API セットです。  
`ngx` API を直接使うのではなく、PDK を使うことで互換性と移植性が保たれます。

### PDK の主要モジュール

```lua
-- ===========================
-- kong.request - リクエスト情報の取得
-- ===========================
local method    = kong.request.get_method()          -- "GET", "POST", ...
local path      = kong.request.get_path()            -- "/api/v1/users"
local host      = kong.request.get_host()            -- "api.example.com"
local port      = kong.request.get_port()            -- 8000
local scheme    = kong.request.get_scheme()           -- "http" or "https"
local query     = kong.request.get_query()            -- テーブル: {page=1, size=10}
local header    = kong.request.get_header("X-API-Key") -- ヘッダー値
local headers   = kong.request.get_headers()          -- 全ヘッダーテーブル
local raw_body  = kong.request.get_raw_body()         -- 生のボディ文字列
local body, err = kong.request.get_body()             -- パース済みボディ
local forwarded = kong.request.get_forwarded_host()   -- プロキシ元のホスト

-- ===========================
-- kong.response - レスポンスの操作
-- ===========================
-- レスポンスヘッダーの設定
kong.response.set_header("X-Custom-Header", "value")
kong.response.add_header("X-Multi-Header", "value1")  -- 複数値追加可能
kong.response.clear_header("Server")

-- レスポンスの即時返却（以降の処理を中断）
kong.response.exit(403, '{"error": "Forbidden"}', {
  ["Content-Type"] = "application/json"
})

-- レスポンスステータスの取得（header_filter/body_filter フェーズ）
local status = kong.response.get_status()
local resp_headers = kong.response.get_headers()

-- ===========================
-- kong.service.request - アップストリームへのリクエスト変更
-- ===========================
kong.service.request.set_header("X-Consumer-Username", "mobile-app")
kong.service.request.set_path("/internal/users")
kong.service.request.set_query({ format = "json" })
kong.service.request.set_raw_body('{"key": "value"}')
kong.service.request.set_method("POST")
kong.service.request.set_scheme("https")

-- ===========================
-- kong.service.response - アップストリームからのレスポンス
-- ===========================
local status = kong.service.response.get_status()
local header = kong.service.response.get_header("Content-Type")
local headers = kong.service.response.get_headers()
local body = kong.service.response.get_raw_body()
-- ※ body の取得は body_filter フェーズでのみ

-- ===========================
-- kong.client - クライアント情報
-- ===========================
local ip = kong.client.get_ip()               -- クライアントIP
local forwarded_ip = kong.client.get_forwarded_ip() -- X-Forwarded-For のIP
local consumer = kong.client.get_consumer()    -- 認証済みConsumer
local credential = kong.client.get_credential() -- 認証資格情報

-- ===========================
-- kong.log - ログ出力
-- ===========================
kong.log.debug("Debug message: ", variable)
kong.log.info("Processing request for: ", path)
kong.log.warn("Warning: rate limit approaching")
kong.log.err("Error occurred: ", err)
kong.log.crit("Critical error!")

-- シリアライズされたログエントリ（log フェーズで使用）
local log_entry = kong.log.serialize()
-- → リクエスト/レスポンスの全情報を含むテーブル

-- ===========================
-- kong.ctx - リクエストスコープのデータ共有
-- ===========================
-- plugin コンテキスト（同一プラグイン内でフェーズ間で共有）
kong.ctx.plugin.my_data = "some value"        -- access で設定
local data = kong.ctx.plugin.my_data           -- header_filter で取得

-- shared コンテキスト（プラグイン間で共有）
kong.ctx.shared.request_start = ngx.now()

-- ===========================
-- kong.cache - キャッシュ操作
-- ===========================
local value, err = kong.cache:get("cache_key", nil, function()
  -- キャッシュミス時のコールバック
  return fetch_from_database("cache_key")
end)

kong.cache:invalidate("cache_key")  -- キャッシュの無効化

-- ===========================
-- kong.ip - IP アドレス操作
-- ===========================
local trusted = kong.ip.is_trusted("192.168.1.1")

-- ===========================
-- kong.node - ノード情報
-- ===========================
local id = kong.node.get_id()
local hostname = kong.node.get_hostname()
local memory = kong.node.get_memory_stats()

-- ===========================
-- kong.router - ルーティング情報
-- ===========================
local service = kong.router.get_service()   -- マッチしたService
local route = kong.router.get_route()       -- マッチしたRoute
```

---

## 6.4 カスタムプラグインの構造

### ディレクトリ構成

```
kong/plugins/my-custom-plugin/
├── handler.lua          # プラグインのメインロジック（必須）
├── schema.lua           # 設定スキーマの定義（必須）
├── daos.lua             # カスタムデータベーステーブル（オプション）
├── migrations/          # DBマイグレーション（オプション）
│   ├── init.lua
│   └── 001_initial.lua
└── api.lua              # Admin API の拡張（オプション）
```

### handler.lua の基本構造

```lua
-- handler.lua
-- カスタムプラグインのメインファイル

local MyPlugin = {
  -- プラグインのバージョン
  VERSION = "1.0.0",
  -- プラグインの優先度（実行順序を決定）
  -- 数字が大きいほど先に実行される
  PRIORITY = 1000,
}

-- ===========================
-- certificate フェーズ
-- SSL/TLS ハンドシェイク時に実行
-- ===========================
function MyPlugin:certificate(conf)
  -- SSL 証明書の検証やmTLS処理
end

-- ===========================
-- rewrite フェーズ
-- Service/Route 特定前に実行
-- ===========================
function MyPlugin:rewrite(conf)
  -- URLの書き換えなど
end

-- ===========================
-- access フェーズ ★最もよく使う
-- 認証・認可・リクエスト検証
-- ===========================
function MyPlugin:access(conf)
  -- ここでリクエストの検証、認証、変換を行う
  -- conf にはスキーマで定義した設定値が入る
  
  kong.log.info("Processing request in access phase")
  
  -- リクエスト情報の取得
  local path = kong.request.get_path()
  local method = kong.request.get_method()
  
  -- 例: 特定条件でリクエストを拒否
  if conf.block_requests then
    return kong.response.exit(403, {
      message = "Request blocked by custom plugin"
    })
  end
  
  -- バックエンドへのヘッダー追加
  kong.service.request.set_header("X-Plugin-Processed", "true")
end

-- ===========================
-- header_filter フェーズ
-- レスポンスヘッダーの加工
-- ===========================
function MyPlugin:header_filter(conf)
  kong.response.set_header("X-Custom-Plugin", "active")
end

-- ===========================
-- body_filter フェーズ
-- レスポンスボディの加工
-- ===========================
function MyPlugin:body_filter(conf)
  -- レスポンスボディを操作（チャンクで呼ばれる場合がある）
end

-- ===========================
-- log フェーズ
-- リクエスト/レスポンスの記録
-- ===========================
function MyPlugin:log(conf)
  -- アクセスログの出力
  local log_data = kong.log.serialize()
  kong.log.info("Request completed: ",
    log_data.request.method .. " " ..
    log_data.request.uri .. " → " ..
    log_data.response.status
  )
end

return MyPlugin
```

### schema.lua の基本構造

```lua
-- schema.lua
-- プラグインの設定スキーマを定義

local typedefs = require "kong.db.schema.typedefs"

return {
  name = "my-custom-plugin",
  fields = {
    -- プラグインの適用スコープ
    { consumer = typedefs.no_consumer },   -- Consumer には適用不可にする場合
    { protocols = typedefs.protocols_http },
    
    -- プラグインの設定パラメータ
    { config = {
        type = "record",
        fields = {
          -- 文字列パラメータ
          {
            header_name = {
              type = "string",
              default = "X-Custom-Header",
              required = true,
              description = "カスタムヘッダー名",
            },
          },
          -- 数値パラメータ
          {
            max_requests = {
              type = "integer",
              default = 100,
              gt = 0,   -- 0より大きい
              description = "最大リクエスト数",
            },
          },
          -- 真偽値パラメータ
          {
            block_requests = {
              type = "boolean",
              default = false,
              description = "リクエストをブロックするか",
            },
          },
          -- 配列パラメータ
          {
            allowed_paths = {
              type = "array",
              elements = { type = "string" },
              default = {},
              description = "許可するパスのリスト",
            },
          },
          -- 列挙型パラメータ
          {
            log_level = {
              type = "string",
              default = "info",
              one_of = { "debug", "info", "warn", "error" },
              description = "ログレベル",
            },
          },
          -- タイムスタンプ/数値
          {
            ttl = {
              type = "number",
              default = 3600,
              between = { 0, 86400 },  -- 0〜86400の範囲
              description = "TTL（秒）",
            },
          },
        },
      },
    },
  },
}
```

---

## 6.5 カスタムプラグインの実装例

### 例1: リクエストヘッダー検証プラグイン

必須ヘッダーの存在を検証し、欠けている場合はリクエストを拒否するプラグインです。

```lua
-- kong/plugins/header-validator/handler.lua

local HeaderValidator = {
  VERSION = "1.0.0",
  PRIORITY = 900,
}

function HeaderValidator:access(conf)
  -- 必須ヘッダーの検証
  for _, header_name in ipairs(conf.required_headers) do
    local header_value = kong.request.get_header(header_name)
    
    if not header_value or header_value == "" then
      kong.log.warn("Missing required header: ", header_name)
      return kong.response.exit(400, {
        error = "Bad Request",
        message = string.format("Required header '%s' is missing", header_name),
      })
    end
  end
  
  -- オプション: ヘッダー値の正規表現検証
  if conf.header_pattern and conf.validate_header then
    local value = kong.request.get_header(conf.validate_header)
    if value and not string.match(value, conf.header_pattern) then
      return kong.response.exit(400, {
        error = "Bad Request",
        message = string.format(
          "Header '%s' value does not match required pattern",
          conf.validate_header
        ),
      })
    end
  end
  
  kong.log.debug("All required headers are present")
end

function HeaderValidator:header_filter(conf)
  kong.response.set_header("X-Header-Validated", "true")
end

return HeaderValidator
```

```lua
-- kong/plugins/header-validator/schema.lua

local typedefs = require "kong.db.schema.typedefs"

return {
  name = "header-validator",
  fields = {
    { protocols = typedefs.protocols_http },
    { config = {
        type = "record",
        fields = {
          {
            required_headers = {
              type = "array",
              elements = { type = "string" },
              required = true,
              default = {},
              description = "必須ヘッダーのリスト",
            },
          },
          {
            validate_header = {
              type = "string",
              description = "値を検証するヘッダー名",
            },
          },
          {
            header_pattern = {
              type = "string",
              description = "ヘッダー値の検証パターン",
            },
          },
        },
      },
    },
  },
}
```

### 例2: リクエスト/レスポンスロガープラグイン

詳細なリクエスト・レスポンス情報を構造化ログとして出力するプラグインです。

```lua
-- kong/plugins/detailed-logger/handler.lua

local cjson = require "cjson.safe"

local DetailedLogger = {
  VERSION = "1.0.0",
  PRIORITY = 5,  -- log フェーズで使うので低い優先度
}

function DetailedLogger:access(conf)
  -- リクエスト開始時刻を記録
  kong.ctx.plugin.request_start = ngx.now()
  
  -- リクエスト情報をコンテキストに保存
  if conf.log_request_body then
    kong.ctx.plugin.request_body = kong.request.get_raw_body()
  end
end

function DetailedLogger:header_filter(conf)
  -- レスポンスヘッダーにプロセッシング時間を追加
  if conf.add_latency_header then
    local start_time = kong.ctx.plugin.request_start
    if start_time then
      local latency = math.floor((ngx.now() - start_time) * 1000)
      kong.response.set_header("X-Processing-Time-Ms", tostring(latency))
    end
  end
end

function DetailedLogger:log(conf)
  local start_time = kong.ctx.plugin.request_start or ngx.now()
  local latency = math.floor((ngx.now() - start_time) * 1000)
  
  -- ログエントリの構築
  local log_entry = {
    timestamp = os.date("!%Y-%m-%dT%H:%M:%SZ"),
    latency_ms = latency,
    request = {
      method = kong.request.get_method(),
      path = kong.request.get_path(),
      headers = conf.log_headers and kong.request.get_headers() or nil,
      query = kong.request.get_query(),
      size = kong.request.get_raw_body() and #kong.request.get_raw_body() or 0,
    },
    response = {
      status = kong.response.get_status(),
    },
    client = {
      ip = kong.client.get_ip(),
      forwarded_ip = kong.client.get_forwarded_ip(),
    },
    service = {
      name = kong.router.get_service() and kong.router.get_service().name or "unknown",
    },
    route = {
      name = kong.router.get_route() and kong.router.get_route().name or "unknown",
    },
    consumer = nil,
  }
  
  -- Consumer 情報（認証済みの場合）
  local consumer = kong.client.get_consumer()
  if consumer then
    log_entry.consumer = {
      username = consumer.username,
      custom_id = consumer.custom_id,
    }
  end
  
  -- リクエストボディのログ
  if conf.log_request_body then
    log_entry.request.body = kong.ctx.plugin.request_body
  end
  
  -- JSON に変換して出力
  local json_log = cjson.encode(log_entry)
  if json_log then
    kong.log.info("[detailed-logger] ", json_log)
  end
end

return DetailedLogger
```

```lua
-- kong/plugins/detailed-logger/schema.lua

local typedefs = require "kong.db.schema.typedefs"

return {
  name = "detailed-logger",
  fields = {
    { protocols = typedefs.protocols_http },
    { config = {
        type = "record",
        fields = {
          {
            log_headers = {
              type = "boolean",
              default = false,
              description = "リクエストヘッダーをログに含める",
            },
          },
          {
            log_request_body = {
              type = "boolean",
              default = false,
              description = "リクエストボディをログに含める",
            },
          },
          {
            add_latency_header = {
              type = "boolean",
              default = true,
              description = "レスポンスにレイテンシヘッダーを追加",
            },
          },
        },
      },
    },
  },
}
```

### 例3: レスポンス書き換えプラグイン

特定条件でレスポンスボディを書き換えるプラグインです。

```lua
-- kong/plugins/response-modifier/handler.lua

local cjson = require "cjson.safe"

local ResponseModifier = {
  VERSION = "1.0.0",
  PRIORITY = 800,
}

function ResponseModifier:access(conf)
  -- アクセスフェーズで必要な情報を保存
  kong.ctx.plugin.original_path = kong.request.get_path()
end

function ResponseModifier:header_filter(conf)
  -- レスポンスボディを加工する場合、Content-Length を削除する必要がある
  -- （ボディサイズが変わるため）
  if conf.add_metadata then
    kong.response.clear_header("Content-Length")
  end
end

function ResponseModifier:body_filter(conf)
  if not conf.add_metadata then
    return
  end
  
  -- チャンクされたレスポンスを結合
  local chunk = ngx.arg[1]
  local eof = ngx.arg[2]
  
  local buffered = kong.ctx.plugin.buffered_body
  if buffered then
    buffered = buffered .. (chunk or "")
  else
    buffered = chunk or ""
  end
  
  if eof then
    -- 全チャンクを受信完了、レスポンスを加工
    local body = cjson.decode(buffered)
    if body then
      -- メタデータを追加
      body._metadata = {
        processed_by = "kong-gateway",
        timestamp = os.date("!%Y-%m-%dT%H:%M:%SZ"),
        request_path = kong.ctx.plugin.original_path,
        node_id = kong.node.get_id(),
      }
      
      local new_body = cjson.encode(body)
      ngx.arg[1] = new_body
    else
      ngx.arg[1] = buffered
    end
  else
    -- まだ全チャンクを受信していない、バッファに追加
    ngx.arg[1] = nil
    kong.ctx.plugin.buffered_body = buffered
  end
end

return ResponseModifier
```

---

## 6.6 テストとデバッグ

### テスト環境のセットアップ

```bash
# busted（Lua テストフレームワーク）のインストール
luarocks install busted

# Kong のテストフレームワーク
luarocks install kong-pongo    # Docker ベースのテストツール
```

### ユニットテストの例

```lua
-- spec/my-custom-plugin/01-unit_spec.lua

local PLUGIN_NAME = "my-custom-plugin"

describe(PLUGIN_NAME .. " - unit tests", function()
  local handler

  setup(function()
    handler = require("kong.plugins." .. PLUGIN_NAME .. ".handler")
  end)

  describe("plugin properties", function()
    it("has correct version", function()
      assert.is_string(handler.VERSION)
    end)

    it("has correct priority", function()
      assert.is_number(handler.PRIORITY)
      assert.is_true(handler.PRIORITY > 0)
    end)
  end)
end)
```

### Pongo を使った統合テスト

```bash
# Pongo のインストール
git clone https://github.com/Kong/kong-pongo.git
export PATH=$PATH:$(pwd)/kong-pongo/pongo

# テスト実行
cd /path/to/my-custom-plugin
pongo run
```

### デバッグ手法

```lua
-- 1. kong.log でデバッグ出力
function MyPlugin:access(conf)
  kong.log.debug("=== DEBUG START ===")
  kong.log.debug("Method: ", kong.request.get_method())
  kong.log.debug("Path: ", kong.request.get_path())
  kong.log.debug("Config: ", require("cjson").encode(conf))
  kong.log.debug("=== DEBUG END ===")
end

-- 2. ログレベルを debug に設定
--    kong.conf: log_level = debug
--    環境変数: KONG_LOG_LEVEL=debug

-- 3. ngx.ERR で強制的にエラーログに出力（debug レベルでなくても表示）
ngx.log(ngx.ERR, "[DEBUG] value = ", tostring(value))
```

---

## 6.7 プラグインのデプロイ

### 方法1: Docker ボリュームマウント

```yaml
# docker-compose.yml
services:
  kong:
    image: kong/kong-gateway:3.9
    environment:
      KONG_PLUGINS: "bundled,my-custom-plugin"
      KONG_LUA_PACKAGE_PATH: "/opt/kong/custom-plugins/?.lua;;"
    volumes:
      - ./plugins/my-custom-plugin:/opt/kong/custom-plugins/kong/plugins/my-custom-plugin
```

### 方法2: カスタム Docker イメージ

```dockerfile
# Dockerfile
FROM kong/kong-gateway:3.9

# カスタムプラグインをコピー
COPY ./plugins/my-custom-plugin /usr/local/share/lua/5.1/kong/plugins/my-custom-plugin

# プラグインを有効化
ENV KONG_PLUGINS="bundled,my-custom-plugin"
```

```bash
# ビルドと実行
docker build -t my-kong-gateway .
docker run -d --name kong -p 8000:8000 -p 8001:8001 my-kong-gateway
```

### 方法3: LuaRocks パッケージ

```lua
-- my-custom-plugin-1.0.0-1.rockspec
package = "my-custom-plugin"
version = "1.0.0-1"

source = {
  url = "git://github.com/myorg/my-custom-plugin",
  tag = "v1.0.0"
}

dependencies = {
  "lua >= 5.1"
}

build = {
  type = "builtin",
  modules = {
    ["kong.plugins.my-custom-plugin.handler"] = "kong/plugins/my-custom-plugin/handler.lua",
    ["kong.plugins.my-custom-plugin.schema"]  = "kong/plugins/my-custom-plugin/schema.lua",
  }
}
```

```bash
# プラグインのインストール
luarocks install my-custom-plugin-1.0.0-1.rockspec
```

### プラグインの有効化

```bash
# Admin API でプラグインを有効化
curl -X POST http://localhost:8001/services/user-service/plugins \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-custom-plugin",
    "config": {
      "header_name": "X-Custom-Header",
      "max_requests": 100,
      "block_requests": false
    }
  }'
```

---

## 第6章 まとめ

```
【Key Takeaways】

1. Lua は動的型付け言語。テーブルが最重要データ構造（配列のインデックスは 1 から）
2. OpenResty/ngx API の理解が Kong プラグイン開発の基礎
3. PDK（kong.request, kong.response 等）を使ってリクエスト/レスポンスを操作
4. プラグインは handler.lua（ロジック）+ schema.lua（設定）の2ファイルが最低限必要
5. access フェーズが最もよく使われる（認証・認可・検証）
6. kong.ctx.plugin でフェーズ間のデータ受け渡しが可能
7. デプロイは Docker ボリュームマウント or カスタムイメージが一般的
```

### ハンズオン課題

1. Lua の基本構文を確認し、テーブルの操作を練習してください
2. header-validator プラグインを実装し、Kong にデプロイしてください
3. `X-Required-Header` が欠けているリクエストが 400 で拒否されることを確認してください
4. 独自のカスタムプラグインを設計・実装してみてください
   - 例: リクエストのタイムスタンプをレスポンスヘッダーに追加するプラグイン

---

[前の章へ ← 第5章 プラグインシステム](./05_プラグインシステム.md) | [次の章へ → 第7章 認証・セキュリティ](./07_認証とセキュリティ.md)
