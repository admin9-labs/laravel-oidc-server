# Laravel OIDC Server

[![Latest Version on Packagist](https://img.shields.io/packagist/v/admin9/laravel-oidc-server.svg?style=flat-square)](https://packagist.org/packages/admin9/laravel-oidc-server)
[![Total Downloads](https://img.shields.io/packagist/dt/admin9/laravel-oidc-server.svg?style=flat-square)](https://packagist.org/packages/admin9/laravel-oidc-server)
[![License](https://img.shields.io/packagist/l/admin9/laravel-oidc-server.svg?style=flat-square)](https://github.com/admin9-labs/laravel-oidc-server/blob/main/LICENSE.md)
[![Tests](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/tests.yml?query=branch%3Amain)
[![Integration SSO](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/integration-sso.yml/badge.svg?branch=main)](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/integration-sso.yml?query=branch%3Amain)

[![PHP 8.2 | 8.3 | 8.4 | 8.5](https://img.shields.io/badge/PHP-8.2%20%7C%208.3%20%7C%208.4%20%7C%208.5-777BB4?style=flat-square)](#requirements)
[![Laravel 11 | 12 | 13](https://img.shields.io/badge/Laravel-11%20%7C%2012%20%7C%2013-FF2D20?style=flat-square)](#requirements)
[![Passport 12 | 13](https://img.shields.io/badge/Passport-12%20%7C%2013-2563EB?style=flat-square)](#requirements)

[English](README.md) | [中文文档](docs/zh-CN/README.md)

Laravel OIDC Server adds OpenID Connect to Laravel 11–13 applications using Laravel Passport 12/13 on PHP 8.2–8.5. It provides discovery, JWKS, UserInfo, token introspection and revocation, and RP-initiated logout.

**PHP 8.5 is officially supported.** All three PHP 8.5 combinations passed the full PHPUnit and Pest suites locally on PHP 8.5.13. Laravel 13 with Passport 13 also passed real Redis concurrency and end-to-end SSO checks. See the [v2.0.2 verification results](https://github.com/admin9-labs/laravel-oidc-server/blob/main/CHANGELOG.md#local-verification-for-202).

Version 2.0 implements the authentication contract: real `auth_time`, `max_age`, and transaction-bound reauthentication. Host integration is required; see the [2.0 upgrade guide](docs/upgrading-to-2.0.0.md).

The [2.0 design](docs/authentication-freshness-2.0.md) defines the acceptance gates. Historical package delivery checks are recorded in [implementation evidence](docs/implementation-2.0.md); the [stable release scope](docs/releasing-2.0.0.md) records subsequent acceptance and remaining limits.

## Requirements

- PHP 8.2 is the minimum. We also support 8.3, 8.4 and 8.5. We use PHP 8.4 for development and recommend it for production. PHP 8.6 is outside the tested range.
- Laravel 11, 12, or 13
- Laravel Passport 12.x or 13.x (13.7.1 and later)
- Shared server-side sessions, session blocking, and shared Redis atomic state

| Laravel | Passport | PHP versions tested with each Passport line |
| --- | --- | --- |
| 11 | 12.x, 13.x (≥13.7.1) | 8.2 |
| 12 | 12.x, 13.x (≥13.7.1) | 8.2, 8.3, 8.4, 8.5 |
| 13 | 13.x (≥13.7.1) | 8.3, 8.4, 8.5 |

Composer requires PHP `^8.2`. PHPUnit and Pest cover the 13 combinations above. Composer selects compatible releases within each line based on the framework and Passport constraints. For example, Passport 13.13.0 requires Laravel 12 or 13. Laravel 13 requires PHP 8.3+ and Passport 13.

Laravel 11 is retained for compatibility and is past its security support period. See the [compatibility checks](https://github.com/admin9-labs/laravel-oidc-server/blob/main/CONTRIBUTING.md#running-tests) and [2.0 release scope](https://github.com/admin9-labs/laravel-oidc-server/blob/main/docs/releasing-2.0.0.md).

## Quick Start

> **Prerequisite:** [Laravel Passport](https://laravel.com/docs/passport) must be installed and configured before using this package.

### 1. Install the package

```bash
composer require admin9/laravel-oidc-server
```

### 2. Implement the interface on your User model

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

The model override handles its named claims first. Other claims use the trait alias, which checks configured resolvers, `sub`, and the default claims map in that order. A `null` result is omitted.

### 3. Generate Passport keys

```bash
php artisan passport:keys
```

This creates the RSA key pair (`storage/oauth-private.key` and `storage/oauth-public.key`) needed for signing tokens.

### 4. Create an OAuth client

Create a client application that will use your OIDC server:

```bash
# For authorization code flow (recommended for web apps)
php artisan passport:client

# For client credentials grant (recommended for machine-to-machine, e.g., microservices)
php artisan passport:client --client

```

You'll receive a **Client ID** and **Client Secret** — save these for configuring your client application.

**Grant Type Guide:**
- **Authorization Code Flow**: For web apps with user interaction, most secure
- **Client Credentials Grant**: For server-to-server API calls, no user involvement
- Password/device/custom user grants require a separate host OAuth entry; package endpoints reject them.

### 5. (Optional) Publish and customize the config

```bash
php artisan vendor:publish --tag=oidc-server-config
```

Edit `config/oidc-server.php` to customize scopes, claims, token TTLs, and more.

---

### 6. Connect host authentication

Implement `AuthenticationRecorder` calls after complete authentication and bind a `ReauthenticationHandler`, following the [2.0 integration guide](docs/upgrading-to-2.0.0.md). Configure shared sessions, locks and Redis before accepting authorizations.

Discovery is available at:

```
https://your-app.test/.well-known/openid-configuration
```

## Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/.well-known/openid-configuration` | GET | OIDC Discovery |
| `/.well-known/jwks.json` | GET | JSON Web Key Set |
| `/oauth/authorize` | GET | Authorization and authentication freshness |
| `/oauth/token` | POST | Protected code/refresh and client credentials |
| `/oauth/userinfo` | GET/POST | UserInfo |
| `/oauth/introspect` | POST | Token Introspection (RFC 7662) |
| `/oauth/revoke` | POST | Token Revocation (RFC 7009) |
| `/oauth/logout` | GET, POST | RP-Initiated Logout |

## Configuration

After publishing the config file, you can customize various aspects in `config/oidc-server.php`:

### User Model

By default, ID tokens use the provider model of the session guard selected by `passport.guard`. Override if needed:

```php
'user_model' => \App\Models\User::class,
```

`user_model` does not select a login guard. Authorization and logout use `passport.guard`; the ID Token model and the Passport API provider for UserInfo must represent the same users. See [alternate user models and guards](docs/configuration.md#alternate-user-models-and-guards) for a complete Member configuration.

### Passport Route Control

The package calls `Passport::ignoreRoutes()` by default to prevent route conflicts. Disable this if you need Passport's default routes alongside OIDC:

```php
'ignore_passport_routes' => false,
```

Retained Passport authorization/token routes remain protected aliases of the package controllers. This does not restore password, device or custom user grants. A separate host OAuth entry requires its own controller, native server/response and distinct envelope key; see the [independent host OAuth guide](docs/upgrading-to-2.0.0.md#minimal-independent-host-server).

### Default Claims Map

The `HasOidcClaims` trait resolves standard claims via a configurable map. Override to match your User model's schema:

```php
'default_claims_map' => [
    'name' => 'name',           // string = model attribute
    'email' => 'email',
    'email_verified' => [\Admin9\OidcServer\Services\DefaultClaims::class, 'emailVerified'],
    'updated_at' => [\Admin9\OidcServer\Services\DefaultClaims::class, 'updatedAt'],
],
```

For custom claims (e.g., `nickname`, `picture`), use `claims_resolver` or override `resolveOidcClaim()` in your User model.

Use attribute strings or static callable arrays when caching configuration. Closures in configuration cannot be serialized by `php artisan config:cache`; update previously published closure mappings before caching.

### Other Options

- **Scopes & claims mapping** — `scopes`, `claims_resolver`
- **Token TTLs** — `tokens.access_token_ttl`, `tokens.refresh_token_ttl`
- **Reserved ID Token TTL** — `tokens.id_token_ttl` is not active; ID Token expiry follows the access token expiry
- **Route middleware** — `routes.discovery_middleware`, `routes.token_middleware`, `routes.userinfo_middleware`
- **Passport auto-configuration** — `configure_passport` (set to `false` to configure Passport yourself)

See the [Configuration Reference](docs/configuration.md) for all available options.

## Documentation

- [Architecture](docs/architecture.md)
- [Configuration Reference](docs/configuration.md)
- [Endpoint Reference](docs/endpoints.md)
- [Claims Resolution](docs/claims-resolution.md)
- [Extension Points](docs/extension-points.md)
- [Troubleshooting](docs/troubleshooting.md)

## License

[MIT](LICENSE.md)

## Security upgrade

Read the [2.0 upgrade guide](docs/upgrading-to-2.0.0.md) for logout confirmation, exact callbacks, resource-server authorization and historical-grant handling.

See the published [security advisory GHSA-7wgf-3xc4-jx69](https://github.com/admin9-labs/laravel-oidc-server/security/advisories/GHSA-7wgf-3xc4-jx69) for the original report, fixed versions and maintainer follow-up.
