# Security Policy

## Supported Versions

Security fixes are released for the latest published version of `million`. Please upgrade to the latest version before reporting.

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.

Instead, email **aiden@million.dev** with:

- A description of the vulnerability and its impact
- The affected version(s)
- Steps to reproduce, or a proof of concept
- Any suggested fix, if you have one

You should receive an acknowledgement within 72 hours. We'll keep you updated as we investigate and work on a fix, and will credit you in the release notes unless you'd prefer to remain anonymous.

## Scope

In scope:

- XSS or code injection in output produced by the Million compiler or at runtime, for example values that are escaped by React but not by Million
- Code execution or file writes outside the project caused by the compiler or the `million` CLI
- Telemetry collecting or sending data beyond what is documented
- Supply chain issues affecting the published package or release workflows

Out of scope:

- Rendering bugs or incorrect compiler output with no security impact. Please open a regular issue for these.
- Issues that depend on an already-compromised machine
