# Ed-Fi OAuth Token Introspection API 1.1

> [!NOTE]
> As a revised specification, this is still considered to be in PROPOSED status.

This API implements [RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662) (OAuth 2.0 Token Introspection), which returns meta information surrounding a token, including the token's accessible resources.

* [OpenAPI specification](oauth-token-introspection-api-1.1.yaml)

## Authorization strategies

Each `resources[]` entry can include an `authorization_strategies` object, keyed by operation. Every key MUST match an entry in `operations`, and clients MUST ignore keys that do not. Each value lists the effective strategies for that operation in two groups:

* `one_of`: relationship-based strategies. When the array has entries, at least one must be satisfied. The group is not exclusive: one or more of its strategies may satisfy it.
* `all_of`: strategies that must all be satisfied, such as namespace-based, ownership-based and custom view-based strategies.

An operation's strategies are satisfied only when both groups pass: at least one `one_of` strategy (if any are listed) and every `all_of` strategy. For example, suppose a claim set is configured with this policy for `Read`:

```json
"Read": {
  "one_of": ["RelationshipsWithEdOrgsAndPeople"],
  "all_of": ["NamespaceBased"]
}
```

A record then passes only when it is related to the token's education organizations and its namespace starts with one of the token's namespace prefixes.

The effective strategies are the ones that apply to the operation after inheritance and overrides. For each operation, the server selects the claim set's grant on the nearest claim that grants the operation, starting at the resource claim and moving through its ancestors. A nonempty override on that grant supplies the effective strategies. Otherwise the nearest default defined for the operation applies, looked up separately, again starting at the resource claim and moving through its ancestors. An override on a farther grant does not replace an empty override on the selected grant. If default lookup is needed and finds no default, or the nearest defined default lists no strategies, the operation has no effective strategies.

The exact, case-sensitive identifier `NoFurtherAuthorizationRequired` is the only no-op strategy in this version, and it is omitted from both arrays. When it appears alongside another strategy, the other strategy is classified normally. If any other strategy cannot be classified, the operation stays in `operations` and has no entry in `authorization_strategies`. A granted operation with no effective strategies, such as one whose strategy configuration is missing, is not open access: it also stays in `operations` with no entry in `authorization_strategies`. Report strategy identifiers in their canonical form. Each identifier appears at most once per array. Empty `one_of` and `all_of` arrays are returned only when the operation's effective strategy list contains `NoFurtherAuthorizationRequired` and no other strategy.

Read a resource's strategies as follows:

| Response | Meaning |
| --- | --- |
| `authorization_strategies` is absent or `{}` | No strategy information is reported for the resource. When the resource lists operations, audit clients should flag every listed operation as unreported. Neither form shows which version of this specification the server implements. An audit client cannot tell from the omission whether it received an older response or the server reported none of the resource's strategies. |
| The object has entries, but an operation in `operations` has no entry | The strategies for that operation are unreported, either because the server cannot classify one of its effective strategies or because it has no effective strategies. Do not infer open access or any other policy from the omission. |
| An operation's entry has empty `one_of` and `all_of` arrays | The operation's effective strategy list contains `NoFurtherAuthorizationRequired` and no other strategy, so no strategy applies beyond granting the operation. |
| An operation's entry has strategies in `one_of` or `all_of` | Those effective strategies restrict the operation, whether they are inherited from a default or set by a claim-set override. |

A missing operation entry does not distinguish an operation with no effective strategies from one whose strategies the server could not fully classify. Audit clients should flag the omission for investigation. An authorized administrator can inspect the operation's effective claim-set configuration to determine whether strategies are configured.

Reported strategies describe the claim set's effective policy. They do not show that the server can apply that policy: a request can still fail when the policy cannot be applied on that request path. Whether a request succeeds also depends on the request, the stored data, and the token's education organizations, namespace prefixes and ownership.

## Revision history

### 1.1.0-pre1

* Added the optional `authorization_strategies` object to each `resources[]` entry (see [Authorization strategies](#authorization-strategies)). The `operations` array is unchanged, and responses without the new property still conform to the schema. Clients that reject unknown response properties need to accept the new property.

### 1.0.0-pre1

* Initial draft. See [Draft Version 1.0](../1.0-draft/).
