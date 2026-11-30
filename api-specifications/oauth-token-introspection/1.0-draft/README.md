# Ed-Fi OAuth Token Introspection API 1.0

> [!NOTE]
> As a revised specification, this is still considered to be in PROPOSED status.

This API implements [RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662) (OAuth 2.0 Token Introspection), which returns meta information surrounding a token, including the token's accessible resources.

* [OpenAPI specification](oauth-token-introspection-api-1.0.yaml)

## Authorization strategies

Each `resources[]` entry can include an `authorization_strategies` object, keyed by operation. Each value lists the claim set's strategies for that operation in two groups:

* `one_of`: relationship-based strategies. When the array has entries, at least one must be satisfied.
* `all_of`: strategies that must all be satisfied, such as namespace-based, ownership-based and custom view-based strategies.

Recognized no-op strategies, such as `NoFurtherAuthorizationRequired`, are not listed. Strategy identifiers keep the spelling and case of the configured names.

A response reports strategies in one of three states:

| Response | Meaning |
| --- | --- |
| `authorization_strategies` is absent | The response reports no authorization strategies for the resource, for example because the server implements 1.0.0-pre1. |
| The object is present, but an operation in `operations` has no entry | The strategies for that operation are unreported. Do not infer open access or any other policy from the omission. |
| An operation's entry has empty `one_of` and `all_of` arrays | The server confirms that no strategy applies beyond granting the operation. |

Reported strategies describe the claim set's configured policy. They do not show that the server can apply that policy: a request can still fail when the policy cannot be applied on that request path. Whether a request succeeds also depends on the request, the stored data, and the token's education organizations, namespace prefixes and ownership.

## Revision history

### 1.0.0-pre2

* Added the optional `authorization_strategies` object to each `resources[]` entry (see [Authorization strategies](#authorization-strategies)). The `operations` array is unchanged, and responses without the new property still conform to the schema. Clients that reject unknown response properties need to accept the new property.

### 1.0.0-pre1

* Initial draft.
