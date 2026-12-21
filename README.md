# receipt-verify

Release artifacts for the AgentRail decision receipt verifier. **No source here** —
this repository holds published binaries only, so a third party checking an
AgentRail decision receipt needs no credential of ours and no access to our
private source repository.

Download the archive for your platform from the
[latest release](https://github.com/agentrail-dev/receipt-verify/releases/latest),
then run it against a receipt and the issuer's JWKS URL:

    agentrail-receipt-verify <receipt-file> --jwks https://<issuer>/.well-known/jwks.json

See [the published recipe](https://agentrail.dev/docs/api/decision-receipt) for
the full verification steps this binary implements.
