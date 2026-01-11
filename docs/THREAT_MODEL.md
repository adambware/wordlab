# wordlab Threat Model

> Security baseline for a client-side word game. Low-risk profile but not zero.

---

## Document Info

| Field | Value |
|-------|-------|
| Project | wordlab |
| Version | 1.0 |
| Last Review | 2026-01-11 |
| Next Review | 2026-04-11 |

---

## System Overview

**Description:** Daily compound word chaining puzzle game, similar to Wordle

**Deployment Model:** Client-side only (static site)

**Authentication:** None

**Data Sensitivity:** Public (no user accounts, no PII)

---

## Assets

| Asset | Description | Sensitivity | Location |
|-------|-------------|-------------|----------|
| Daily puzzle integrity | Fairness—no peeking ahead | Low | Client-side seed algorithm |
| Compound dictionary | Game balance, word list | Low | `src/data/compounds.json` |
| Player statistics | Streaks, history (future) | Low | localStorage |
| Share functionality | Clipboard access, reputation | Low | Clipboard API |
| Source code | Implementation details | Public | GitHub repo |

---

## Trust Boundaries

```mermaid
graph LR
    subgraph "Untrusted: User Browser"
        A[User Input]
        B[localStorage]
        C[Dev Tools]
    end
    subgraph "Untrusted: External"
        D[CDN Assets]
        E[npm Packages]
    end
    subgraph "Static Host"
        F[Built Bundle]
    end
    A --> F
    D --> F
    E --> F
```

| Boundary | From | To | Controls |
|----------|------|-----|----------|
| User Input → Game | Browser | Application | Input validation, sanitization |
| CDN → Bundle | External | Application | SRI hashes, CSP |
| npm → Build | External | Build process | Dependabot, lockfile |

**Note:** No server-side trust boundary exists. All logic runs in the user's browser.

---

## Threat Actors

| Actor | Motivation | Capability | Likelihood |
|-------|------------|------------|------------|
| Curious Player | See tomorrow's puzzle | Browser dev tools | High |
| Score Cheater | Inflate streak/stats | localStorage editing | Medium |
| Dictionary Scraper | Extract word list | View source, network tab | Medium |
| Share Faker | Claim false scores | Manual text editing | Low |
| Script Kiddie | Grief, vandalism | Basic web skills | Low |
| Competitor | Clone game data | View source | Low |
| Supply Chain Attacker | Compromise users | npm package injection | Low |

---

## STRIDE Analysis

### Spoofing

| Threat | Impact | Likelihood | Risk | Mitigation |
|--------|--------|------------|------|------------|
| Fake share results (claim scores not achieved) | Low | Medium | Low | **Accepted** — No leaderboard, social trust only |
| Impersonate another player | N/A | N/A | N/A | No user accounts exist |

### Tampering

| Threat | Impact | Likelihood | Risk | Mitigation |
|--------|--------|------------|------|------------|
| Modify localStorage stats | Low | Medium | Low | **Accepted** — Self-cheating harms only cheater |
| Modify dictionary in memory | Low | Low | Low | **Accepted** — Affects only local game |
| Tamper with build artifacts | Medium | Low | Low | SRI for CDN assets, verify checksums |

### Repudiation

| Threat | Impact | Likelihood | Risk | Mitigation |
|--------|--------|------------|------|------------|
| Deny playing or sharing | N/A | N/A | N/A | No audit requirements for a game |

### Information Disclosure

| Threat | Impact | Likelihood | Risk | Mitigation |
|--------|--------|------------|------|------------|
| View future puzzle seeds | Low | High | Low | **Accepted** — Same as Wordle, social norms prevail |
| Scrape entire dictionary | Low | Medium | Low | **Accepted** — Not secret, game still fun |
| Expose user PII | N/A | N/A | N/A | No PII collected |

### Denial of Service

| Threat | Impact | Likelihood | Risk | Mitigation |
|--------|--------|------------|------|------------|
| Overwhelm static host | Low | Low | Low | CDN/host rate limiting (platform-provided) |
| localStorage quota exhaustion | Low | Low | Low | Minimal storage usage, graceful degradation |

### Elevation of Privilege

| Threat | Impact | Likelihood | Risk | Mitigation |
|--------|--------|------------|------|------------|
| XSS to access other origins | Medium | Low | Low | CSP headers, no innerHTML with user input |
| Prototype pollution | Medium | Low | Low | No dynamic object merging with user input |

---

## Risk Matrix

```
         │ Low Impact │ Med Impact │ High Impact
─────────┼────────────┼────────────┼────────────
High     │  Puzzle    │            │
Likelihood│  spoilers  │            │
─────────┼────────────┼────────────┼────────────
Medium   │  Stats     │            │
Likelihood│  tampering │            │
─────────┼────────────┼────────────┼────────────
Low      │  Dict      │   XSS,     │
Likelihood│  scraping  │   Supply   │
         │            │   chain    │
```

**Summary:** All identified risks are Low or accepted. No blocking security issues.

---

<!-- CRITICAL_PATHS -->
## Critical Paths

Files that handle security-sensitive operations. Changes trigger enhanced review.

| Path Pattern | Reason | Review Requirements |
|--------------|--------|---------------------|
| `src/lib/sharing.ts` | Clipboard API access | Verify no injection vectors |
| `src/components/GuessInput.tsx` | User text input | Verify input sanitization |
| `package.json` | Dependency declarations | Review new dependencies |
| `package-lock.json` | Locked versions | Verify no unexpected changes |
| `vite.config.ts` | Build configuration | Verify no malicious plugins |
| `index.html` | CSP headers, scripts | Verify security headers intact |

### Critical Functions

| Function | File | Purpose |
|----------|------|---------|
| `copyToClipboard()` | `src/lib/sharing.ts` | Clipboard write access |
| Input onChange handler | `src/components/GuessInput.tsx` | User input processing |

<!-- /CRITICAL_PATHS -->

---

## Entry Points

| Entry Point | Input Type | Validation | Rate Limited |
|-------------|------------|------------|--------------|
| GuessInput text field | String (word guess) | Yes — sanitized, length-limited | No (client-side) |
| Share button | None (generates output) | N/A | No |
| URL parameters | None used | N/A | N/A |

---

## External Integrations

| Integration | Data Shared | Trust Level | Failure Mode |
|-------------|-------------|-------------|--------------|
| Clipboard API | Share text (generated) | Browser-provided | Graceful — show text for manual copy |
| Vercel/GitHub Pages | Static files only | High | Site unavailable |

---

## Data Classification

| Class | Examples | Handling Requirements |
|-------|----------|----------------------|
| Public | Dictionary, game logic, source code | None — intentionally public |
| Local-only | Streak count, game history | localStorage, not transmitted |

**No Confidential or Restricted data exists in this application.**

---

## Accepted Risks

| Risk | Rationale | Review Trigger |
|------|-----------|----------------|
| Future puzzles derivable from client code | Same limitation as Wordle; social norms > technical controls; fixing would require server | If competitive features added |
| Dictionary fully visible | Not secret sauce; game is still fun; obfuscation adds complexity without benefit | Never — intentional |
| Fake share results possible | No verification system; low impact without leaderboards; social trust sufficient | If leaderboards added |
| localStorage tampering | Self-cheating harms only cheater; no competitive integrity concerns | If multiplayer added |
| Supply chain attacks via npm | Standard web app risk; mitigated by Dependabot + lockfile + review | Major dependency update |

---

## Security Controls

### Implemented

- [x] Input validation on guess input (length, characters)
- [x] No innerHTML/dangerouslySetInnerHTML with user input
- [x] No eval() or Function() constructors
- [x] No dynamic script loading
- [x] Dependency lockfile committed
- [x] No secrets in codebase (none needed)
- [x] No analytics or tracking (privacy by design)

### To Implement at Deploy

- [ ] CSP headers via hosting platform
- [ ] HTTPS enforced
- [ ] SRI hashes for any CDN assets
- [ ] Dependabot enabled on repository

### Not Needed

- [ ] Authentication — no user accounts
- [ ] Encryption at rest — no sensitive data
- [ ] Rate limiting — static site, no API
- [ ] WAF — no dynamic backend

---

## Incident Response

| Scenario | Detection | Response | Recovery |
|----------|-----------|----------|----------|
| XSS vulnerability discovered | Security report, user complaint | Remove vulnerable code, redeploy | Immediate static deploy |
| Malicious dependency | Dependabot alert, community report | Remove/replace dependency, audit | Rebuild and redeploy |
| Hosting compromise | Site defacement, unexpected content | Contact host, verify build | Redeploy from clean source |

---

## Abuse Cases

| Abuse Case | Attacker Goal | Prevention |
|------------|---------------|------------|
| Automated puzzle solving | Generate perfect scores | **Accepted** — no competitive harm |
| Dictionary extraction | Build competing game | **Accepted** — public anyway |
| Offensive share text injection | Spread inappropriate content | Share text is generated, not user-input |
| localStorage bombing | Fill user's storage | Minimal storage footprint |

---

## Privacy Considerations

| Consideration | Status |
|---------------|--------|
| PII collection | None |
| Cookies | None |
| Analytics/tracking | None |
| Third-party scripts | None (v1) |
| Data transmission | None — fully offline-capable once loaded |

**Privacy stance:** Privacy by design. No data leaves the user's browser.

---

## Review History

| Date | Reviewer | Changes |
|------|----------|---------|
| 2026-01-11 | Initial | Created based on wordlab-definition.md |

---

_This document should be reviewed when adding server-side features, user accounts, or competitive/social features._
