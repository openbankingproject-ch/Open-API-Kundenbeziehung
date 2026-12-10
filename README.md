# Open-API-Kundenbeziehung

OpenAPI 3.1 specification for the Customer Relationship API (version 3.0.0). The API lets financial institutions share a customer's verified data with each other, so the customer doesn't have to enter and verify the same data again when opening a relationship with another institution, for example to open an account or apply for a loan, mortgage, investment services or insurance.

View it in the Swagger editor: [onboardingAPI.yaml](https://editor.swagger.io/?url=https://raw.githubusercontent.com/openbankingproject-ch/Open-API-Kundenbeziehung/refs/heads/alpha/onboardingAPI.yaml)

## Link to previous research work

At the following [Link](https://github.com/openbankingproject-ch/Open-API-Kundenbeziehung-Legacy#dokumentations%C3%BCbersicht) you can find resources about previous research about the following topics:
- Market analysis	
- Business requirements
- Reference Process
- API Endpoint Design	
- Trust network
- Consent und Security Flow	
- Legal Analysis 
- Testing and Verification

## How the API is shaped

There are two roles:

- The **data provider** (institution A) already has a relationship with the customer and serves that customer's data.
- The **data recipient** (institution B) is where the customer wants to open a relationship. B calls the API at A.

Every participating institution hosts the API for its own customers and acts as data recipient towards all other participants.

The API is read-only. What B does with the data afterwards (its own AML screening, contracts, account opening) is internal to B and not part of the specification.

```
Customer            B (data recipient)                          A (data provider)
   |  "use my data from A" |                                          |
   |---------------------->|  GET /provider-metadata   (public)  ---->|  profiles, categories, purposes
   |<======================|======  customer authorization  =========>|  defined by A's authorization profile
   |                       |  GET /customers  ----------------------->|  customerId + authorization context
   |                       |  GET /customers/{id}/dossier  ---------->|  all authorized data + provenance
   |                       |  GET …/identifications/{id}/document  -->|  PDF copy of the identity document
```

B never sends personal data to identify the customer. The customer's authorization is bound to exactly one customer at A, and A doesn't reveal whether a relationship exists unless an authorization covers it.

Each set of data carries a `provenance` (source, collection and verification time). This lets B decide whether it can rely on the data or has to verify it again.

Version 3 replaces the onboarding model of version 2. Version 2 had one bank with write endpoints for consents, customers, KYC, contracts, signatures, accounts and audit events. Version 2 is still in the git history.

## Endpoints

| Operation | Data category required |
| --- | --- |
| `GET /provider-metadata` | none (public) |
| `GET /customers` | `identity` |
| `GET /customers/{customerId}` | `identity` (address and contact only if authorized) |
| `GET /customers/{customerId}/dossier` | `identity` (other parts only if authorized) |
| `GET /customers/{customerId}/self-declaration` | `selfDeclaration` |
| `GET /customers/{customerId}/financial-profile` | `financialProfile` |
| `GET /customers/{customerId}/identifications`, `GET …/{identificationId}` | `identification` |
| `GET /customers/{customerId}/identifications/{identificationId}/document` (PDF) | `identificationDocument` |

`GET /customers/{customerId}/identifications` is paginated with `cursor` and `limit`, and the next cursor comes back in the `X-Next-Cursor` header. Every request carries `X-Correlation-ID`. Errors use `application/problem+json` (RFC 7807).

AML background checks are not shared. The data recipient always screens the customer itself.

## Consent and security

Consent and security are left to the implementation. The specification draws the boundary as follows:

- **Requirements, not mechanisms.** `info.description` lists R1 to R7. Every mechanism must guarantee them: authenticate the data recipient, release data only under the customer's authorization (bound to recipient, purpose, data categories and validity), authenticate the customer strongly, support expiry and revocation, log every release, protect the transport, and don't reveal relationships.
- **Abstract permissions.** The security scheme `CustomerAuthorization` is a placeholder. Each operation names the data categories it needs as roles of its security requirement. OpenAPI 3.1 allows roles for non-OAuth schemes.
- **The same outcome for every mechanism.** The responses are `401`, `403` with `RECIPIENT_NOT_ACCEPTED`, `AUTHORIZATION_EXPIRED`, `AUTHORIZATION_REVOKED` or `DATA_CATEGORY_NOT_AUTHORIZED`, and `404` for customers the authorization doesn't cover. The `AuthorizationContext` returned to B is its evidence for the data's origin.
- **Discovery.** `GET /provider-metadata` lists the authorization profiles the data provider supports.
- **Profiles as OpenAPI Overlays.** Each data provider publishes its mechanism as an authorization profile, together with an overlay that replaces the placeholder scheme with the concrete one.

[profiles/README.md](profiles/README.md) has the full requirements and what a profile must document. It also has a non-normative example, [example-fapi2-redirect.overlay.yaml](profiles/example-fapi2-redirect.overlay.yaml) (FAPI 2.0 authorization code flow with PAR and mTLS).

## Repository layout

```
src/onboardingAPI.yaml        source spec, edit this
src/components/               headers, parameters, responses and schemas, one file each
onboardingAPI.yaml            bundled single-file spec, generated, don't edit by hand
profiles/                     authorization profile requirements and an example overlay
redocly.yaml                  bundling and lint rules
tools/autoformat.py           normalises formatting after bundling
tools/redocly/conventions.js  custom lint rules (naming, ordering, descriptions)
```

## Working on the spec

You need Node.js (CI uses 22) and Python 3 with the packages in `tools/requirements.txt`.

```bash
npm ci
```

```bash
pip install -r tools/requirements.txt
```

Then:

```bash
npm run bundle      # src/ -> onboardingAPI.yaml, then autoformat
npm run lint        # Redocly lint on the bundle
npm run lint:yaml   # yamllint on src/ and the bundle
npm run docs        # static HTML docs in docs/index.html (gitignored)
```

Run `bundle` before `lint`, since lint checks the bundled file.

The rules in `redocly.yaml` are strict. A few that trip people up:

- Descriptions must end with a full stop.
- Summaries must not.
- Paths are kebab-case with plural segments.
- Every scalar property needs an example.

## CI

`.github/workflows/api-checks.yaml` runs on every push and pull request. It bundles the spec and runs yamllint, Redocly lint and an ApiDOM validation. On push, it commits the regenerated `onboardingAPI.yaml` back to the branch if it changed, so you don't need to commit the bundle yourself.

## Related

- [Open-API-Kundenbeziehung.wiki](https://github.com/openbankingproject-ch/Open-API-Kundenbeziehung/wiki): background, use cases and regulatory mapping. Parts of it still describe the v1 process model.
- Open-API-Kundenbeziehung-Legacy: the earlier concept work, including a first bank-to-bank data exchange design.

## License

Apache 2.0. Contact: info@common-api.ch
