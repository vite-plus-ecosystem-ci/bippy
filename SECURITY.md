# Security Policy

## Supported Versions

Security fixes are released for the latest published version of `bippy`. Please upgrade to the latest version before reporting.

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.

Instead, email **aiden@million.dev** with:

- A description of the vulnerability and its impact
- The affected version(s)
- Steps to reproduce, or a proof of concept
- Any suggested fix, if you have one

You should receive an acknowledgement within 72 hours. We'll keep you updated as we investigate and work on a fix, and will credit you in the release notes unless you'd prefer to remain anonymous.

## Scope

bippy installs a React DevTools global hook and exposes React internals by design. Being able to read fibers, props, or state from code running in the same page is expected behavior, not a vulnerability.

In scope:

- Code execution or XSS introduced by bippy, for example by evaluating or rendering untrusted values from the fiber tree
- Ways for another script, extension, or frame to gain access to React internals through bippy that it would not have without bippy installed
- Supply chain issues affecting the published package or release workflows

Out of scope:

- Crashes or incorrect behavior caused by changes in React internals. Please open a regular issue for these.
- Issues that depend on an already-compromised page or machine
