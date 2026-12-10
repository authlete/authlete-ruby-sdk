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

## Changed and removed methods

| 1.x | 2.0 |
|---|---|
| `services.create(request:)` with `ServiceInput`, calling `/api/service/create` | `services.create(request:)` with `ServiceCreateIdpRequest`, calling the Authlete IdP. See below |
| `services.destroy(service_id:)` | `services.remove(request:)` with `ServiceRemoveIdpRequest`, calling the Authlete IdP. See below |
| `jose_object.jose_verify_api` | Removed |

Service create and remove now take an organization ID, because services belong to an organization:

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

On Authlete SaaS the SDK sends these calls to `https://login.authlete.com` and fills in the cluster ID from `server_url`. **Dedicated Cloud and self-managed deployments must set `idp_url` and `api_server_id` on the client**; see [Client Options](README.md#client-options).

## New

| Method or option | What it does |
|---|---|
| `Authlete::Client.new(service_id:)` | Sets the service ID once for every call. Passing `service_id:` on a call still works and overrides it |
| `Authlete::Client.new(idp_url:, api_server_id:)` | Points service management at your own IdP and cluster (Dedicated Cloud, self-managed) |
| `services.remove` | Removes a service |
| `audit.get`, `audit.get_types` | Read organization audit logs |
| `clients.list_by_cursor`, `clients.search` | List and search clients with cursor-based paging |
| `backchannel_logout.issue_token` | Issues an OpenID Connect Back-Channel Logout token, for your server to deliver to the client |

## Response and request models

Many request and response models gained fields from the latest Authlete API, and a few enums gained values (for example `client_auth_method` now includes `spiffe_jwt`). Code that matches on enum values exhaustively may need a new branch. The full generated changelog is in [#24](https://github.com/authlete/authlete-ruby-sdk/pull/24).

## Unchanged

Methods not listed above keep their names and arguments. In particular, code that passes `service_id:` on every call works unchanged in 2.0.
