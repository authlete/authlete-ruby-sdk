# Migrating from 1.x to 2.0

Version 2.0 groups methods the same way as the other Authlete SDKs, adds service management through the Authlete IdP, and lets you set `service_id` once on the client. Some methods are renamed or removed, so upgrading needs a few code changes.

## Renamed methods

These call the same endpoints as before; only the method name changed. A 1.x call raises `NoMethodError` (`undefined method`) in 2.0.

| 1.x | 2.0 |
|---|---|
| `client_management.client_authorization_get_list_api` | `client_management.authorized_applications` |
| `client_management.client_authorization_get_list_api_post` | `client_management.authorized_applications_by_post` |
| `client_management.client_authorization_delete_api` | `client_management.destroy_client_tokens` |
| `client_management.client_authorization_delete_api_post` | `client_management.destroy_client_tokens_by_post` |
| `client_management.client_granted_scopes_get_api` | `client_management.client_granted_scopes` |
| `client_management.client_granted_scopes_get_api_post` | `client_management.client_granted_scopes_by_post` |
| `client_management.client_granted_scopes_delete_api` | `client_management.destroy_client_granted_scopes` |
| `client_management.client_extension_requestables_scopes_update_api_post` | `client_management.update_requestable_scopes_by_post` |
| `jwk_set_endpoint.service_jwks_get_api` | `services.jwks` |

## Creating and removing services

`services.create` and `services.remove` now take your organization ID.

```ruby
# 1.x
client.services.create(request: Authlete::Models::Components::ServiceInput.new(service_name: 'My Service'))
client.services.destroy(service_id: '123')

# 2.0
client.services.create(request: Authlete::Models::Components::ServiceCreateIdpRequest.new(
  organization_id: 456,
  service: Authlete::Models::Components::ServiceInput.new(service_name: 'My Service')
))
client.services.remove(request: Authlete::Models::Components::ServiceRemoveIdpRequest.new(
  organization_id: 456, service_id: 123
))
```

`services.destroy` no longer exists; use `services.remove`.

On Authlete SaaS there is nothing else to set up. **Dedicated Cloud and self-managed deployments must set `idp_url` and `api_server_id` on the client**; see [Client Options](README.md#client-options).

## Removed

`jose_object.jose_verify_api` is removed.

## New

| Method or option | What it does |
|---|---|
| `Authlete::Client.new(service_id:)` | Sets the service ID once for every call. Passing `service_id:` on a call still works and overrides it |
| `Authlete::Client.new(idp_url:, api_server_id:)` | Points service management at your own IdP and cluster (Dedicated Cloud, self-managed) |
| `services.remove` | Removes a service |
| `audit.get`, `audit.get_types` | Read organization audit logs |
| `clients.list_by_cursor`, `clients.search` | List and search clients with cursor-based paging |
| `backchannel_logout.issue_token` | Issues an OpenID Connect Back-Channel Logout token, for your server to deliver to the client |

## New fields

Added from the latest Authlete API. All are optional, so existing code is not affected.

| Feature | Model | New fields |
|---|---|---|
| Back-channel logout | `Service` | `backchannel_logout_supported`, `backchannel_logout_session_supported` |
| | `Client` | `backchannel_logout_uri`, `backchannel_logout_session_required` |
| SPIFFE client authentication | `Client` | `spiffe_id`, `spiffe_bundle_endpoint` |
| Protected resources | `Service` | `protected_resources` |
| Client assertions | `Service` | `client_assertion_sign_alg_optional` |
| HAIP and attestation | `Service` | `haip_version`, `challenge_endpoint`, `attestation_challenge_time_window`, `client_attester_roots`, `client_attester_roots_enabled`, `client_attester_roots_only`, `key_attester_roots`, `key_attester_roots_enabled`, `key_attester_roots_only` |
| | `Client` | `haip_version` |
| Verifiable credentials (OID4VCI) | `CredentialIssuerMetadata` | `nonce_endpoint`, `notification_endpoint`, `batch_size`, `display`, `require_credential_request_encryption`, `credential_request_encryption_jwks`, `credential_request_encryption_enc_values_supported`, `credential_request_encryption_zip_values_supported`, `credential_response_encryption_zip_values_supported` |
| | `VciSingleIssueRequest` | `denied`, `interval` |
| | `CredentialRequestInfo` | `credential_configuration_id` |
| Consented claims | `AuthorizationIssueResponse`, `BackchannelAuthenticationCompleteResponse`, `DeviceCompleteResponse` | `consented_claims` |
| Other service settings | `Service` | `authorization_code_duration`, `id_token_dropped_on_issue_without_openid`, `return_full_payload`, `supported_developer_snses`, `developer_sns_credentials` |

Fields on `Service` are also on `ServiceInput`.

## New enum values

Code that matches on these values exhaustively may need a new branch.

| Where | New values |
|---|---|
| `ClientAuthMethod` | `SPIFFE_JWT` |
| `AuthorizationFailRequest` reason | `INVALID_SCOPE`, `TEMPORARILY_UNAVAILABLE`, `UNAUTHORIZED_CLIENT` |
| `TokenFailRequest` reason | `INVALID_CLIENT`, `INVALID_SCOPE`, `UNAUTHORIZED_CLIENT` |
| `VciSingleIssueResponse` action | `ACCEPTED_JWT`, `OK_JWT`, `BAD_REQUEST` |

## Other model changes

- `client_management.authorized_applications` and `token_management.list` now return the full `Client` model where 1.x returned `ClientLimited`. `ClientLimited` and `ClientLimitedAuthorization` are removed; `Client` has the same fields and more.
- Most operations now document a `429` (rate limited) error response.

## Unchanged

Methods not listed above keep their names and arguments. In particular, code that passes `service_id:` on every call works unchanged in 2.0.
