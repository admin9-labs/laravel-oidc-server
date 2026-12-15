# Laravel OIDC Server

[![Latest Version on Packagist](https://img.shields.io/packagist/v/admin9/laravel-oidc-server.svg?style=flat-square)](https://packagist.org/packages/admin9/laravel-oidc-server)
[![Total Downloads](https://img.shields.io/packagist/dt/admin9/laravel-oidc-server.svg?style=flat-square)](https://packagist.org/packages/admin9/laravel-oidc-server)
[![License](https://img.shields.io/packagist/l/admin9/laravel-oidc-server.svg?style=flat-square)](https://github.com/admin9-labs/laravel-oidc-server/blob/main/LICENSE.md)
[![Tests](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/tests.yml?query=branch%3Amain)
[![Integration SSO](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/integration-sso.yml/badge.svg?branch=main)](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/integration-sso.yml?query=branch%3Amain)

[![PHP 8.2 | 8.3 | 8.4 | 8.5](https://img.shields.io/badge/PHP-8.2%20%7C%208.3%20%7C%208.4%20%7C%208.5-777BB4?style=flat-square)](#系统要求)
[![Laravel 11 | 12 | 13](https://img.shields.io/badge/Laravel-11%20%7C%2012%20%7C%2013-FF2D20?style=flat-square)](#系统要求)
[![Passport 12 | 13](https://img.shields.io/badge/Passport-12%20%7C%2013-2563EB?style=flat-square)](#系统要求)

[English](../../README.md) | [中文文档](README.md)

Laravel OIDC Server 为使用 Laravel Passport 12/13 的 Laravel 11–13 应用提供 OpenID Connect 服务，支持 PHP 8.2–8.5。功能包括服务发现、JWKS 公钥发布、用户信息、令牌自省与撤销，以及 RP 发起的登出。

**PHP 8.5 已正式支持。** PHP 8.5.13 下的三种组合均已在本地通过 PHPUnit 和 Pest 全量测试。Laravel 13 与 Passport 13 的组合还通过了真实 Redis 并发和端到端 SSO 验证。详见 [v2.0.2 验收记录](../../CHANGELOG.md#local-verification-for-202)。

2.0 版本实现认证契约：真实 `auth_time`、`max_age` 和绑定事务的重新认证。必须完成宿主接入，详见[2.0 升级说明](upgrading-to-2.0.0.md)。

[2.0 设计](authentication-freshness-2.0.md)规定验收条件。历史包交付检查见[实施证据](../implementation-2.0.md)；后续验收及剩余限制见[正式版发布范围](../releasing-2.0.0.md)。

## 系统要求

- 最低版本为 PHP 8.2，正式支持 8.3、8.4 和 8.5。开发和生产环境推荐使用 PHP 8.4。PHP 8.6 尚未纳入验收。
- Laravel 11、12 或 13
- Laravel Passport 12.x，或 13.7.1 及以上的 13.x 版本
- 共享的服务端会话、会话阻塞（session blocking）和共享的 Redis 原子状态

| Laravel | Passport | 每条 Passport 版本线覆盖的 PHP 版本 |
| --- | --- | --- |
| 11 | 12.x、13.x（≥13.7.1） | 8.2 |
| 12 | 12.x、13.x（≥13.7.1） | 8.2、8.3、8.4、8.5 |
| 13 | 13.x（≥13.7.1） | 8.3、8.4、8.5 |

Composer 的 PHP 约束为 `^8.2`。上表列出 PHPUnit 和 Pest 覆盖的 13 种组合。Composer 会根据 Laravel 和 Passport 的依赖约束选择具体版本。例如，Passport 13.13.0 要求 Laravel 12 或 13。Laravel 13 要求 PHP 8.3 及以上和 Passport 13。

Laravel 11 已结束安全维护，仅保留兼容性验证。参见[兼容性测试说明](../../CONTRIBUTING.md#running-tests)和 [2.0 正式版范围及已知限制](../releasing-2.0.0.md)。

## 快速开始

> **前置条件：** 在使用本扩展包之前，必须先安装并配置 [Laravel Passport](https://laravel.com/docs/passport)。

### 1. 安装扩展包

```bash
composer require admin9/laravel-oidc-server
```

### 2. 在 User 模型上实现接口

```php
use Admin9\OidcServer\Contracts\OidcUserInterface;
use Admin9\OidcServer\Concerns\HasOidcClaims;
use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable implements OidcUserInterface
{
    use HasOidcClaims {
        resolveOidcClaim as protected resolveDefaultOidcClaim;
    }

    // Optional: Override for custom claims
    protected function resolveOidcClaim(string $claim): mixed
    {
        return match ($claim) {
            'nickname' => $this->display_name,
            'picture' => $this->avatar_url,
            default => $this->resolveDefaultOidcClaim($claim),
        };
    }
}
```

模型重写先处理指定声明；其余声明调用 trait 别名，依次检查配置解析器、`sub` 和默认声明映射。返回 `null` 的声明会被省略。

### 3. 生成 Passport 密钥

```bash
php artisan passport:keys
```

这将创建用于签名令牌所需的 RSA 密钥对（`storage/oauth-private.key` 和 `storage/oauth-public.key`）。

### 4. 创建 OAuth 客户端

创建一个将使用您的 OIDC 服务器的客户端应用程序：

```bash
# 用于授权码流程（推荐用于 Web 应用）
php artisan passport:client

# 用于客户端凭证授权（推荐用于机器对机器通信，如微服务）
php artisan passport:client --client

```

您将收到一个 **Client ID** 和 **Client Secret** — 保存这些信息以便配置您的客户端应用程序。

**授权类型说明：**
- **Authorization Code Flow**：适用于有用户交互的 Web 应用，最安全
- **Client Credentials Grant**：适用于服务端到服务端的 API 调用，无需用户参与
- Password/device/自定义用户 grant 需要宿主独立 OAuth 入口；本包入口拒绝这些 grant。

### 5. （可选）发布并自定义配置

```bash
php artisan vendor:publish --tag=oidc-server-config
```

编辑 `config/oidc-server.php` 以自定义作用域、声明、令牌 TTL 等。

---

完成下述宿主认证接入后，再验证授权流程。Discovery 地址：

```
https://your-app.test/.well-known/openid-configuration
```

### 6. 接入宿主认证

按 [2.0 接入指引](upgrading-to-2.0.0.md)在完整认证后调用 recorder，绑定重新认证 handler，并配置共享 session、锁与 Redis。完成接入及验收后再开放授权流程。

## 端点

| 端点 | 方法 | 描述 |
|---|---|---|
| `/.well-known/openid-configuration` | GET | OIDC 发现 |
| `/.well-known/jwks.json` | GET | JSON Web 密钥集 |
| `/oauth/authorize` | GET | 授权事务与认证新鲜度 |
| `/oauth/token` | POST | 受保护的 code/refresh 及 client credentials |
| `/oauth/userinfo` | GET/POST | 用户信息 |
| `/oauth/introspect` | POST | 令牌自省（RFC 7662） |
| `/oauth/revoke` | POST | 令牌撤销（RFC 7009） |
| `/oauth/logout` | GET, POST | RP 发起的登出 |

## 配置

发布配置文件后，您可以在 `config/oidc-server.php` 中自定义各个方面：

### 用户模型

默认情况下，ID 令牌使用 `passport.guard` 所选会话 guard 的 provider 模型查找用户。如有需要可以覆盖：

```php
'user_model' => \App\Models\User::class,
```

`user_model` 不会选择登录 guard。授权和登出使用 `passport.guard`；ID 令牌模型与 UserInfo 使用的 Passport API provider 必须代表同一组用户。完整的 Member 配置参见[替代用户模型与 guard](configuration.md#替代用户模型与-guard)。

### Passport 路由控制

扩展包默认调用 `Passport::ignoreRoutes()` 以防止路由冲突。如果您需要在 OIDC 之外使用 Passport 的默认路由，请禁用此选项：

```php
'ignore_passport_routes' => false,
```

保留的 Passport 授权/token 路由仍是本包控制器的受保护别名，不会恢复 password、device 或自定义用户 grant。独立宿主 OAuth 入口需要自己的控制器、原生 server/response 和独立 envelope 密钥，参见[独立宿主 OAuth 指引](upgrading-to-2.0.0.md#宿主独立-server-的最小接法)。

### 默认声明映射

`HasOidcClaims` trait 通过可配置的映射解析标准声明。覆盖以匹配您的 User 模型架构：

```php
'default_claims_map' => [
    'name' => 'name',           // string = model attribute
    'email' => 'email',
    'email_verified' => [\Admin9\OidcServer\Services\DefaultClaims::class, 'emailVerified'],
    'updated_at' => [\Admin9\OidcServer\Services\DefaultClaims::class, 'updatedAt'],
],
```

对于自定义声明（例如 `nickname`、`picture`），请使用 `claims_resolver` 或在您的 User 模型中覆盖 `resolveOidcClaim()`。

需要配置缓存时，使用属性字符串或静态 callable 数组。配置闭包无法通过 `php artisan config:cache` 序列化；缓存前需更新已发布的旧闭包映射。

### 其他选项

- **作用域和声明映射** — `scopes`、`claims_resolver`
- **令牌 TTL** — `tokens.access_token_ttl`、`tokens.refresh_token_ttl`
- **保留的 ID Token TTL** — `tokens.id_token_ttl` 尚未启用；ID Token 到期时间跟随 access token
- **路由中间件** — `routes.discovery_middleware`、`routes.token_middleware`、`routes.userinfo_middleware`
- **Passport 自动配置** — `configure_passport`（设置为 `false` 以自行配置 Passport）

查看[配置参考](configuration.md)了解所有可用选项。

## 文档

- [架构](architecture.md)
- [配置参考](configuration.md)
- [端点参考](endpoints.md)
- [声明解析](claims-resolution.md)
- [扩展点](extension-points.md)
- [故障排除](troubleshooting.md)

## 许可证

[MIT](../../LICENSE.md)

## 安全升级

请阅读 [2.0 升级指引](upgrading-to-2.0.0.md)，调整退出确认、精确回调、资源服务器查询权限及历史授权处置。

已发布的[安全公告 GHSA-7wgf-3xc4-jx69](https://github.com/admin9-labs/laravel-oidc-server/security/advisories/GHSA-7wgf-3xc4-jx69)记录了原始报告、修复版本和维护者后续说明。
