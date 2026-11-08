# [Challenge title]

**Category:** [web / crypto / pwn / forensics / reversing / misc]  
**Platform / event:** [name]  
**Release status:** [retired / explicitly released / publication permitted]  
**Difficulty:** [published rating, if any]  
**Solved:** [YYYY-MM-DD]  
**Published:** [YYYY-MM-DD]

## Scope and authorization

Describe the official challenge scope and why this writeup is permitted. Record any publication restrictions or embargoes. Do not include targets outside the challenge environment.

## Summary

State the core problem and the final technical insight in a few sentences. Do not paste credentials, private tokens, or unrelated account data.

## Reproducibility

- **Environment:** [disposable VM/container and version]
- **Tools:** [tool names and exact versions]
- **Inputs:** [permitted artifact names and SHA-256 hashes]
- **Assumptions:** [network, architecture, compiler, or service assumptions]
- **Expected result:** [observable behavior, without publishing restricted secrets]

## Recon

Record the evidence gathered and the hypotheses it supported. Keep target identifiers within the released challenge scope. Separate observed facts from guesses.

## Solve path

Explain each important step and why it works. Include sanitized commands or short scripts where they add value. Replace sensitive values with clearly invalid placeholders such as REPLACE_ME, and explain any platform-specific behavior.

## Failed approaches

Record experiments that did not work, the evidence that ruled them out, and what changed in the next attempt. Avoid presenting unverified guesses as facts.

## Root cause

Explain the vulnerability, protocol behavior, cryptographic property, or implementation detail that made the solution possible. Include relevant boundaries and why the challenge's intended mitigation did or did not apply.

## Validation

Describe the checks used to confirm the result. Identify which steps were reproduced from a clean environment and which rely on memory or platform behavior that may have changed.

## Takeaways

List the technical lessons and defensive mitigations that follow from the challenge.

## Publication review

- [ ] Publication is allowed by the event/platform rules.
- [ ] No active target, real credential, session cookie, private key, token, or personal identifier is exposed.
- [ ] No private hostname, VPN detail, local filesystem path, or unrelated log is included.
- [ ] Screenshots and terminal output have been reviewed for secrets.
- [ ] Commands stay within the authorized challenge scope.
- [ ] Artifacts are permitted to redistribute; hashes are not treated as redistribution permission.
- [ ] Facts, assumptions, failed attempts, and unverified steps are clearly distinguished.
