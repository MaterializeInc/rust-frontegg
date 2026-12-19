# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog], and this project adheres to [Semantic
Versioning].

<!-- #release:next-header -->

## [Unreleased] <!-- #release:date -->

## [0.9.1] - 2026-12-19

* Add the `Client::list_roles` method to list the roles in the workspace.
* Add the `Client::assign_user_roles` method to assign roles to a user in a
  tenant.

## [0.9.0] - 2026-06-08

* Default the TLS backend to rustls with the aws-lc-rs provider, which links no
  system OpenSSL. The `native-tls` feature is available for consumers that
  prefer the system TLS stack.
* Update reqwest to 0.13, reqwest-middleware to 0.5, and reqwest-retry to 0.9.
* Raise the minimum supported Rust version to 1.88.0.

## [0.8.0] - 2025-05-28

* Update rust 1.86.0
* Add feature to request users in parts

## [0.7.0] - 2024-03-03

* Update reqwest to 0.12.12
* Update reqwest-middleware to 0.4.0
* Update reqwest-retry to 0.7.0



## [0.6.0] - 2023-08-31

* Add `Tenant::creator_name`, `Tenant::creator_email`,
  `TenantRequest::creator_name`, and `TenantRequest::creator_email`.

## [0.5.0] - 2023-08-22

* Add the `Client::set_tenant_metadata` and `Client::delete_tenant_metadata`
  methods to mutate tenant metadata.

## [0.4.0] - 2023-06-27

* Automatically retry read-only HTTP requests.

## [0.3.0] - 2023-02-26

* Add the `Client::get_tenant` method to get a tenant by ID.

* Uniformly derive `Serialize` and `Deserialize` on all API types, even if the
  type is not serialized or deserialized by `Client`. The idea is to allow
  downstream users to serialize and deserialize these types for their own
  purposes (e.g., to store them on disk).

## [0.2.0] - 2023-02-18

* Add the `WebhookUser` and `WebhookTenantBinding` to represent the user object
  delivered by the `frontegg.user.*` webhook events types.

## [0.1.1] - 2022-12-23

* Imbue `Error` and `ApiError` with an `std::error::Error` implementation.
* Handle API responses that do not include the `metadata` field in `Tenant`,
  `User`, and `CreatedUser` responses.

## 0.1.0 - 2022-12-18

Initial release.

<!-- #release:next-url -->
[Unreleased]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.9.1...HEAD
[0.9.1]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.6.0...v0.9.0
[0.6.0]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/MaterializeInc/rust-frontegg/compare/v0.1.0...v0.1.0

[Keep a Changelog]: https://keepachangelog.com/en/1.0.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
