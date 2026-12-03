# Authorization profiles

The Customer Relationship API leaves consent and security to the implementation. The specification ([`onboardingAPI.yaml`](../onboardingAPI.yaml)) says what an authorization must guarantee and how its effect looks to the data recipient. It does not say how the authorization is obtained, represented or presented. That is the job of an **authorization profile**, which each data provider defines, either alone or as part of a scheme it belongs to.

## How the boundary is drawn

| In the specification (normative, the same for every provider) | In the authorization profile (provider-specific) |
| --- | --- |
| Requirements R1 to R7 in `info.description` (listed below) | The mechanism that fulfils them |
| Data categories as roles of each operation's security requirement, e.g. `CustomerAuthorization: [financialProfile]` | How a data category is expressed: an OAuth scope, a claim, `authorization_details`, … |
| The placeholder security scheme `CustomerAuthorization` | The concrete security scheme(s) that replace it |
| Outcomes: `401`, `403` with `RECIPIENT_NOT_ACCEPTED`, `AUTHORIZATION_EXPIRED`, `AUTHORIZATION_REVOKED`, `DATA_CATEGORY_NOT_AUTHORIZED`, and `404` for customers the authorization doesn't cover | How the mechanism's failures map to these outcomes |
| `AuthorizationContext` returned to the data recipient, with an opaque `authorizationReference` | What `authorizationReference` stands for (a consent ID, a grant ID, …) |
| Discovery through `GET /provider-metadata` → `authorizationProfiles[]` | The profile's documentation, its metadata and its OpenAPI Overlay |

### Requirements every profile must fulfil

- **R1:** the data provider authenticates the data recipient.
- **R2:** data is released only under an authorization that the customer gave to the data provider. The authorization is bound to one data recipient, one purpose, a set of data categories and a period of validity. Every authorization covers `identity`.
- **R3:** when the customer gives the authorization, the data provider authenticates them with strong authentication.
- **R4:** the authorization expires, and the customer can revoke it at the data provider at any time.
- **R5:** the data provider records every release of data: data recipient, customer, data categories, purpose and time.
- **R6:** all communication is confidential and integrity protected.
- **R7:** the data provider doesn't reveal whether a customer relationship exists unless an authorization covers it.

## What a profile must document

The `documentationUrl` of a profile in the provider metadata must point to documentation that covers all of the following:

1. **Trust framework:** how a data recipient becomes accepted (bilateral contract, scheme membership, registry), and how the data provider authenticates it (R1).
2. **Customer approval:** how the customer is sent to the data provider or contacted by it (redirect, decoupled push to the data provider's app, …), how they authenticate (R3), and what they are shown: data recipient, purpose and data categories.
3. **Representation:** what the data recipient receives after the approval (access token, signed consent artefact, …) and how it presents it on each request.
4. **Data categories and purpose:** how the data categories of the specification and the purpose are expressed in the mechanism.
5. **Lifetime and revocation:** maximum validity, renewal, and how the customer revokes the authorization (R4).
6. **Disclosure log:** what the data provider records (R5), and how the customer can see it.
7. **Error mapping:** how each failure of the mechanism maps to `401`, the `403` problem types and `404`.
8. **Overlay:** the OpenAPI Overlay (`overlayUrl`) that turns the specification into the concrete API description of the profile.

## Profiles as OpenAPI Overlays

A profile ships an [OpenAPI Overlay](https://spec.openapis.org/overlay/v1.0.0.html) that is applied to the unchanged specification. Typically the overlay:

- removes the placeholder `components.securitySchemes.CustomerAuthorization` and inserts the concrete scheme under the same name. If the concrete scheme is OAuth 2.0, it uses scopes named exactly like the data categories, so the operations' security requirements stay valid without change;
- adds further schemes, e.g. `mutualTLS`, to the operations' security requirements;
- sets the host of the data provider in `servers`;
- may add profile-specific headers, e.g. `DPoP` or HTTP message signatures.

Applying the overlay gives the provider's concrete API description. The specification itself remains the only contract that all participants share.

## Example

[`example-fapi2-redirect.overlay.yaml`](example-fapi2-redirect.overlay.yaml) is a non-normative example for a fictitious Bank A:

- The customer approves at the data provider's e-banking through an OAuth 2.0 authorization code flow under the FAPI 2.0 Security Profile, using PAR, PKCE and `private_key_jwt`.
- The purpose is sent as RFC 9396 `authorization_details`.
- The data recipient authenticates with a client certificate, and access tokens are bound to it (RFC 8705).

Apply it to the bundled specification and lint the result:

```bash
npx --yes openapi-format@1.34.0 onboardingAPI.yaml --overlayFile profiles/example-fapi2-redirect.overlay.yaml --no-sort -o build/bank-a.yaml
```

`--no-sort` keeps the key order of the specification, which the `conventions/root-order` lint rule checks. `build/` is gitignored.

```bash
npx redocly lint --config redocly.yaml build/bank-a.yaml
```
