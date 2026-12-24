# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows
[Semantic Versioning](https://semver.org/) (0.x releases may change the API between minor versions).

## [0.2.1] - 2026-12-25

### Changed

- Accept Laravel Rust 0.5 as well as 0.3 to 0.4 (`laravel-rust = ">=0.3, <0.6"`). No code changes; the package builds
  and its tests pass on 0.5.

## [0.2.0] - 2026-12-21

### Added

- `WEBPUSH_CONNECT_TIMEOUT` sets the connect timeout in seconds. The default stays at 10.
  ([#3](https://github.com/ozkanozcan/laravel-webpush-rust/pull/3))
- `WebPushConfig::table()` is public and returns a query builder for the configured subscriptions table.
  `PushSubscription::ENDPOINT_MAX_LENGTH` holds the endpoint column length, 1024. ([#2](https://github.com/ozkanozcan/laravel-webpush-rust/pull/2))

### Changed

- **Breaking:** `Error` has a new variant, `Error::MessageValidation`. A declarative message with a blank `title`
  or `navigate` now returns it; before it returned `Error::Message`. Code that matches `Error` exhaustively, or
  that expects `Error::Message` for these two cases, has to be updated. ([#2](https://github.com/ozkanozcan/laravel-webpush-rust/pull/2))
- The endpoint and VAPID subject error texts now name `http:` next to `https:`, as the checks already accepted
  both. ([#4](https://github.com/ozkanozcan/laravel-webpush-rust/pull/4))

### Fixed

- A failing event listener no longer stops the channel. The remaining subscriptions still get their events and
  expired subscriptions are still deleted; the first listener error is returned once the loop ends.
  ([#1](https://github.com/ozkanozcan/laravel-webpush-rust/pull/1))

### Thanks

All four changes in this release came from [@AndreiTelteu](https://github.com/AndreiTelteu) ([#1](https://github.com/ozkanozcan/laravel-webpush-rust/pull/1), [#2](https://github.com/ozkanozcan/laravel-webpush-rust/pull/2), [#3](https://github.com/ozkanozcan/laravel-webpush-rust/pull/3), [#4](https://github.com/ozkanozcan/laravel-webpush-rust/pull/4)). Thank you.

## [0.1.1] - 2026-12-18

### Changed

- The `laravel` feature now accepts Laravel Rust 0.4 as well as 0.3 (`laravel-rust = ">=0.3, <0.5"`). No code
  changes; the package builds and its tests pass on 0.4.

## [0.1.0] - 2026-12-09

First release, a Rust counterpart of the PHP package `laravel-notification-channels/webpush`.

### Added

- `WebPushClient`, a framework-independent Web Push client: `send` (one subscription) and `send_many` (bounded
  concurrency, one result per subscription in order). Headers `TTL`, `Urgency`, `Topic`, `Content-Encoding`,
  `Content-Type` and `Authorization`.
- Payload encryption with `aes128gcm` (RFC 8291, RFC 8188): ephemeral P-256 ECDH, HKDF-SHA256, AES-128-GCM, one
  4096-byte record and the PHP library's padding (`Padding::Automatic` to 2820 bytes, `None`, or a byte count).
  Verified against the RFC 8291 Appendix A vector. The legacy `aesgcm` coding is not supported; such subscriptions are
  sent as `aes128gcm`.
- VAPID (RFC 8292): `VapidKeys` (generate; load from base64url keys in the PHP and `web-push` format, or from a SEC1 or
  PKCS#8 PEM) and `Vapid` (ES256 JWT with `aud`, `exp` up to 24 hours and `sub`, reused per push service).
- `Subscription` with validated keys (base64url or standard base64, padded or not) and the browser's JSON form;
  `ContentEncoding`; `Options` and `Urgency`.
- `SendReport` with `is_success()`, `is_expired()` (404 and 410), `is_timeout()`, `reason()`, `response_body()` and
  `retry_after()`.
- `WebPushMessage` and `DeclarativeWebPushMessage` with the PHP methods and the same `toArray()` JSON, and
  `PushMessage`, which holds either.
- Cryptography with `ring` only, and a small DER reader for EC private keys.
- Laravel Rust integration behind the `laravel` feature: `WebPushServiceProvider`, the `webpush` config section
  (`VAPID_*` and `WEBPUSH_*` variables), the `push_subscriptions` migration and `PushSubscription` model, the
  `HasPushSubscriptions` trait, the `WebPush` notification channel (deletes expired subscriptions), the
  `WebPushNotificationSent` and `WebPushNotificationFailed` events and the `webpush:vapid` command. Database backends:
  `sqlite` (default), `postgres` and `mysql`.
