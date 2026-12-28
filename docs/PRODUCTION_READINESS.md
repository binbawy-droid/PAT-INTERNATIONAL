# PAT INTERNATIONAL production readiness

This ledger defines evidence required before a public release.

## Release gates
- [ ] CI dependency install, TypeScript checks and production build pass.
- [ ] Product scope, audience, supported countries and ownership are documented.
- [ ] All forms validate and sanitize input on the server where applicable.
- [ ] Authentication, authorization and admin actions are protected server-side.
- [ ] Any contact forms, mailing lists or analytics collect only necessary data with consent.
- [ ] Secrets are kept out of client bundles and source control.
- [ ] Privacy notice, terms, data retention and deletion process are available.
- [ ] Mobile responsiveness, accessibility, metadata and broken-link checks are performed.
- [ ] Monitoring, health checks, backup and rollback instructions are documented.
- [ ] Owner reviews staging evidence before production deployment.

CI only validates code; no publishing, external messaging or production deployment is authorized by this workflow.