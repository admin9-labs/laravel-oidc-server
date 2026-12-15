# v2.0.2 — PHP 8.4 & 8.5 Compatibility and CI Improvements

Laravel OIDC Server now officially supports **PHP 8.5**. We recommend PHP 8.4 for development and production. PHP 8.2 remains the minimum, and PHP 8.3 continues to be supported. The tested range ends at PHP 8.5.

Applications on v2.0.1 can upgrade without API, configuration or database changes. Composer requires PHP `^8.2` and Laravel Passport `^12.0|^13.7.1`. Choose a [tested Laravel and Passport combination](https://github.com/admin9-labs/laravel-oidc-server#requirements) that Composer can resolve for your host.

## Local verification on 2026-12-15

Both PHPUnit and Pest ran the full suite on each combination. Each row lists the exact versions resolved locally.

| PHP | Laravel | Passport | Combinations |
| --- | --- | --- | ---: |
| 8.2.36 | 11.57.2 | 12.4.3, 13.10.0 | 2 |
| 8.2.36, 8.3.37, 8.4.28, 8.5.13 | 12.77.0 | 12.4.3, 13.13.0 | 8 |
| 8.3.37, 8.4.28, 8.5.13 | 13.46.0 | 13.13.0 | 3 |

- **26 full runs across 13 combinations** produced 45,718 assertions with zero failures and zero errors. Of 5,174 test executions, 5,108 passed and 66 were skipped for Passport version differences. PHP 8.4 and 8.5 produced no PHP warnings or deprecations.
- **Redis 7.2.17** ran all four atomic state tests in every suite. All four PHP lines passed 10 HTTP concurrency scenarios each, including competing code exchanges and refresh requests. Redis outage checks confirmed that failed requests issued no credentials and left the original refresh token unrevoked.
- **End-to-end SSO** passed on all four PHP lines with Node 24 and on PHP 8.3–8.5 with Node 22. An independent relying party verified the login and refresh flows, including authentication time and nonce handling.
- **Five clean Laravel installations** used locally built ZIP archives and production dependencies. Checks covered provider discovery, cached configuration and routes, discovery and JWKS responses, and the consent view.

## Laravel 11 compatibility

Laravel 11 has reached the end of security support. The two Laravel 11 CI jobs now limit their Composer advisory exception to `laravel/framework` `^11.35` during dependency resolution. On the Passport 13 line this allowed Composer to select Passport 13.10.0 with `phpseclib` 4.0.4, excluding four advisories affecting `phpseclib` 4.0.1. Composer audit still reported 35 advisories against Laravel 11.57.2. The Laravel 12 and 13 test combinations had clean audits.

## Release verification

The [Tests workflow](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/tests.yml?query=branch%3Amain) covers the 13 combinations and three clean GitHub distribution installs. [Integration SSO](https://github.com/admin9-labs/laravel-oidc-server/actions/workflows/integration-sso.yml?query=branch%3Amain) adds three jobs on PHP 8.3–8.5. The exact `2.0.2` installation check uses [Packagist](https://packagist.org/packages/admin9/laravel-oidc-server) after indexing.
