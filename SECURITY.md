# Security Policy

## Supported versions

Only the [latest release](https://github.com/italopaesano/koa-classic-server/releases/latest)
receives security fixes. Please check that the problem is still there on that version.

## Reporting a vulnerability

Please **do not open a public issue**. Use GitHub's private form:

**[Report a vulnerability](https://github.com/italopaesano/koa-classic-server/security/advisories/new)**
(also under *Security → Report a vulnerability* in the repository).

Only you and the maintainer can read the report. Please include:

- the version of koa-classic-server, of Node.js and the operating system;
- the options passed to the middleware;
- the request that shows the problem, with the response you got and the one you expected.

Once a fix is published, the advisory is made public and credits you, unless you prefer
otherwise.

## Hardening

How to configure the middleware for your threat model is described in
[docs/SECURITY_HARDENING.md](./docs/SECURITY_HARDENING.md).
