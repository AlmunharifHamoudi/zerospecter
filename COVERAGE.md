# Coverage

_Generated from the live catalog by `tools/maintenance.py`._

ZeroSpecter runs **41 web checks** across **9 modules**. This page states exactly what each one verifies, and what it does not.

## Modules

| Module | ID | Type | Impact | Requires | Covers |
|---|---|---|---|---|---|
| Infrastructure Reconnaissance (`infra`) | `ZS-MOD-INFRA` | active | low | - | network, dns, technology, tls, exposure |
| Origin IP Discovery (`origin`) | `ZS-MOD-ORIGIN` | active | low | - | network, dns, exposure |
| Sensitive File Discovery (`files`) | `ZS-MOD-FILES` | passive | low | - | exposure, secrets, backup, configuration |
| Directory and Content Discovery (`dirs`) | `ZS-MOD-DIRS` | active | low | - | discovery, exposure |
| Hidden Parameter Discovery (`params`) | `ZS-MOD-PARAMS` | active | low | - | discovery, injection |
| Technology-Specific Probes (`tech`) | `ZS-MOD-TECH` | passive | low | - | technology, exposure, configuration |
| Web Security Assessment (`vuln`) | `ZS-MOD-WEB` | active | low | - | injection, configuration, session, authentication, authorisation, validation, disclosure, exposure |
| Source Code Analysis (`code`) | `ZS-MOD-SAST` | source | none | source_path | sast, secrets, injection, cryptography |
| Dependency Analysis (`deps`) | `ZS-MOD-SCA` | source | none | source_path | sca, supply-chain, components |

`passive` modules only read what a normal visitor sees. `active` modules send crafted input. `source` modules analyse local files and never touch the network.

## Web checks

| Check | Severity | CWE | CVSS | Type | What it verifies |
|---|---|---|---|---|---|
| `jwt-configuration` | medium | CWE-347 | 5.3 | passive | alg=none, missing expiry, kid/jku abuse surface, token leakage. |
| `oauth-configuration` | medium | CWE-601 | 5.3 | passive | Authorize endpoint missing state/nonce, implicit flow or open redirect_uri. |
| `access-control-indicators` | low | CWE-639 | 3.1 | active | Administrative pages reachable unauthenticated, sequential ids returning objects. |
| `mass-assignment` | medium | CWE-915 | 5.3 | active | Privileged field names accepted and echoed back by a JSON endpoint. |
| `cookie-attributes` | medium | CWE-1004 | 3.1 | passive | Set-Cookie responses lacking Secure, HttpOnly or a strict SameSite value. |
| `cors-policy` | medium | CWE-942 | 5.3 | active | Origin reflection, wildcard with credentials and null-origin acceptance. |
| `http-methods` | low | CWE-650 | 3.1 | active | Risky methods advertised in Allow and TRACE echo. |
| `security-headers` | medium | CWE-693 | 3.7 | passive | Missing or weak browser security headers (HSTS, CSP, nosniff, framing, referrer, permissions). |
| `web-cache-misconfiguration` | medium | CWE-525 | 4.3 | active | Unkeyed headers reflected into a cacheable response (poisoning surface). |
| `information-disclosure` | low | CWE-200 | 5.3 | passive | Version banners, verbose errors, debug endpoints, directory listings and sensitive comments. |
| `secret-in-response` | high | CWE-798 | 7.5 | passive | API keys, private keys, tokens, internal hostnames and private IPs in HTML or JavaScript. |
| `source-disclosure` | high | CWE-540 | 5.3 | active | Editor backups, swp files and source fragments served as text. |
| `api-exposure` | low | CWE-200 | 3.7 | active | Swagger/OpenAPI documents and a live GraphQL endpoint. |
| `api-inventory` | info | CWE-1059 | 3.1 | active | Multiple API versions reachable at once (inventory management). |
| `graphql-security` | medium | CWE-200 | 4.3 | active | GraphQL introspection, field suggestions and unbounded query depth. |
| `template-probes` | medium | CWE-200 | 5.3 | passive | 1028 bundled probes for product consoles, default pages, backups, logs and diagnostic endpoints, each with its own signature. |
| `websocket-endpoints` | low | CWE-1385 | 3.1 | passive | WebSocket endpoints referenced by the client, with no visible transport protection. |
| `command-injection` | critical | CWE-78 | 8.1 | active | A sleep command in a parameter delays the response (time-based OS command injection). |
| `dom-xss-sinks` | low | CWE-79 | 3.1 | passive | Dangerous DOM sinks in client-side JavaScript, with attacker-controlled sources nearby. |
| `insecure-deserialization` | high | CWE-502 | 6.5 | passive | Serialised object formats in cookies or hidden fields (Java, PHP, ViewState). |
| `ldap-injection` | medium | CWE-90 | 5.3 | active | LDAP filter errors or behaviour changes from filter metacharacters. |
| `nosql-injection` | high | CWE-943 | 6.5 | active | Mongo-style operator objects change authentication or query behaviour. |
| `path-traversal` | high | CWE-22 | 5.3 | active | Traversal sequences reach the filesystem layer (error-shape indicator only). |
| `reflected-input` | low | CWE-79 | 6.1 | active | A unique canary returned unencoded in the response (reflection, not proof of execution). |
| `sql-boolean-blind` | high | CWE-89 | 5.9 | active | A TRUE/FALSE condition pair changes the response (boolean-based blind SQLi). |
| `sql-error-disclosure` | medium | CWE-89 | 5.3 | active | Database error text produced by an unbalanced quote. |
| `sql-time-blind` | high | CWE-89 | 5.9 | active | A sleep payload delays the response measurably (time-based blind SQLi). |
| `sql-union-candidate` | high | CWE-89 | 5.9 | active | ORDER BY column-count probing flips from success to error (UNION candidate). |
| `ssrf` | high | CWE-918 | 6.5 | active | The server fetches a URL supplied in a parameter (closed-port probe). |
| `stored-reflection` | high | CWE-79 | 5.3 | active | A canary submitted through a form is returned by a later GET (persistent reflection). |
| `template-evaluation` | medium | CWE-1336 | 6.5 | active | An arithmetic template expression is evaluated by the server. |
| `xpath-injection` | medium | CWE-643 | 5.3 | active | XPath parser errors produced by quote characters. |
| `xxe` | high | CWE-611 | 6.5 | active | An XML parser resolves a DOCTYPE-declared external entity. |
| `csrf-protection` | medium | CWE-352 | 4.3 | passive | State-changing forms without an anti-CSRF token. |
| `session-configuration` | low | CWE-384 | 4.3 | passive | Session cookie issued pre-authentication, or missing rotation hints. |
| `mixed-content` | low | CWE-319 | 3.1 | passive | Plain-HTTP sub-resources referenced from an HTTPS page. |
| `tls-configuration` | medium | CWE-326 | 5.9 | passive | Protocol version, cipher, certificate trust, self-signing and expiry. |
| `host-header-injection` | medium | CWE-644 | 5.3 | active | Forwarded host headers reflected, or CRLF injected into response headers. |
| `open-redirect` | medium | CWE-601 | 4.3 | active | A canary host appears in the Location header. |
| `parameter-pollution` | low | CWE-235 | 3.7 | active | Duplicate parameters are both consumed by the application. |
| `upload-form` | info | CWE-434 | 3.1 | passive | A file upload form with no visible client-side restriction. |

## Static analysis rules

34 rules across Python, JavaScript/TypeScript, PHP, Java, Ruby, C# and configuration files.

| Rule | Severity | CWE | Languages | Detects |
|---|---|---|---|---|
| `PY-EVAL` | high | CWE-95 | python | Dynamic code evaluation (eval/exec) |
| `PY-SHELL-TRUE` | high | CWE-78 | python | subprocess call with shell=True |
| `PY-OS-SYSTEM` | high | CWE-78 | python | os.system / os.popen execution |
| `PY-PICKLE` | high | CWE-502 | python | Deserialisation of untrusted data (pickle) |
| `PY-YAML-UNSAFE` | medium | CWE-502 | python | yaml.load without a safe loader |
| `PY-SQL-CONCAT` | high | CWE-89 | python | SQL query built by string formatting |
| `PY-TLS-VERIFY-OFF` | medium | CWE-295 | python | TLS verification disabled |
| `PY-HARDCODED-SECRET` | high | CWE-798 | python | Hardcoded credential or key |
| `PY-WEAK-HASH` | low | CWE-327 | python | Weak hash algorithm (MD5/SHA1) |
| `PY-INSECURE-RANDOM` | low | CWE-338 | python | Non-cryptographic random used for tokens |
| `PY-DEBUG-ON` | medium | CWE-489 | python | Debug mode enabled |
| `JS-INNERHTML` | medium | CWE-79 | javascript | HTML assigned through innerHTML |
| `JS-EVAL` | high | CWE-95 | javascript | Dynamic code evaluation (eval/Function) |
| `JS-CHILD-PROCESS` | high | CWE-78 | javascript | Shell command execution from Node |
| `JS-DANGEROUS-HTML` | medium | CWE-79 | javascript | dangerouslySetInnerHTML |
| `JS-HARDCODED-SECRET` | high | CWE-798 | javascript | Hardcoded credential or key |
| `JS-WEAK-HASH` | low | CWE-327 | javascript | Weak hash algorithm (md5/sha1) |
| `PHP-EVAL` | high | CWE-95 | php | Dynamic code evaluation (eval/assert) |
| `PHP-SHELL` | high | CWE-78 | php | OS command execution |
| `PHP-INCLUDE-INPUT` | critical | CWE-98 | php | File inclusion of request data |
| `PHP-SQL-CONCAT` | high | CWE-89 | php | SQL query built from variables |
| `PHP-HARDCODED-SECRET` | high | CWE-798 | php | Hardcoded credential |
| `JAVA-RUNTIME-EXEC` | high | CWE-78 | java | Runtime/ProcessBuilder execution |
| `JAVA-SQL-CONCAT` | high | CWE-89 | java | SQL built by concatenation |
| `JAVA-DESERIALIZE` | high | CWE-502 | java | Native Java deserialisation |
| `JAVA-WEAK-CRYPTO` | medium | CWE-327 | java | Weak cipher or ECB mode |
| `RB-SHELL` | high | CWE-78 | ruby | Shell execution |
| `RB-YAML-LOAD` | medium | CWE-502 | ruby | Unsafe YAML load |
| `CS-SQL-CONCAT` | high | CWE-89 | csharp | SQL built by concatenation |
| `CS-BINARY-FORMATTER` | high | CWE-502 | csharp | BinaryFormatter deserialisation |
| `CS-TLS-VERIFY-OFF` | medium | CWE-295 | csharp | Certificate validation disabled |
| `CFG-PRIVATE-KEY` | critical | CWE-321 | config, python, javascript, php, java, ruby, csharp, go | Private key committed to the repository |
| `CFG-AWS-KEY` | critical | CWE-798 | config, python, javascript, php, java, ruby, csharp, go | AWS access key committed |
| `CFG-DEBUG-FLAG` | medium | CWE-489 | config | Debug or development flag enabled |

## What ZeroSpecter does **not** do

These categories were deliberately left out. Each one either needs a destructive
action, credentials the tool does not have, or a signal that cannot be measured
from the outside without risking the target.

| Category | Why it is not implemented |
|---|---|
| HTTP request smuggling (CL.TE / TE.CL) | A desynchronisation probe can poison a shared connection for other users. The tool reports the *indicator* (conflicting framing headers, `host-header-injection` CRLF) but never sends a smuggling payload. |
| Race conditions | Proving one requires sending concurrent state-changing requests, which can double-spend or corrupt data. |
| Business logic flaws | Application-specific by definition; there is no generic safe probe. |
| Privilege escalation | Needs at least two authenticated accounts and a way to switch roles. |
| Session fixation | Needs a login flow and a second session to compare identifiers. Only the observable configuration is reported (`session-configuration`). |
| Broken function-level authorisation | Needs two roles; only unauthenticated admin reachability is reported (`access-control-indicators`). |
| Multi-tenant isolation | Needs accounts in two tenants. |
| Remote file inclusion | Would require the target to fetch a URL the tool controls; the tool has no out-of-band listener. |
| Arbitrary file write / upload exploitation | Writing a file to the target is destructive. Upload forms are reported for review only (`upload-form`). |
| Deserialisation exploitation | The tool identifies the format (`insecure-deserialization`) but never sends a gadget chain. |
| Stored XSS confirmation at scale | Requires writing data. `stored-reflection` is opt-in via `--active-forms` and only submits a harmless canary to search/comment forms. |
| Web cache deception | Needs an authenticated victim and a shared cache; only poisoning surfaces are reported. |
| Subdomain takeover | Confirming a dangling record requires fetching a third-party host, which is outside the authorised scope. The DNS observation is reported instead. |
| DNSSEC validation | Requires resolver flags that are not exposed by the standard Python resolver. |
| Credential attacks, password guessing, MFA bypass | Out of scope by design. |
| Exploitation of any kind | Out of scope by design. |

## Confidence and verification

Every finding carries two independent signals:

* **confidence** - how sure the check is of what it saw (`certain`, `high`,
  `medium`, `low`);
* **verification** - what kind of evidence backs it: `confirmed` (the behaviour
  was observed directly: error text, reflection, timing, open port),
  `observed` (a measured fact such as a missing header) or `indicator`
  (a heuristic that needs a human).

A `low` confidence / `indicator` finding is **not** a vulnerability. It is a
place to look.


## Reproducing this table

```bash
python3 -c 'from tools.maintenance import regenerate_coverage; regenerate_coverage()'
bash start --list-checks
```
