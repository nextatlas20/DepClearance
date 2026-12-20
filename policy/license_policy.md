# Dependency License Policy

This repository records dependency requests that reviewers submit from their
own branches. Every request is one package directory under `packages/` that
contains a `metadata.json` file with the package name, version, license,
whether a third-party NOTICE file is shipped, and the requester.

A request receives the verdict **approved** only when *all three* conditions
hold:

1. `license` is exactly one of: MIT, Apache-2.0, BSD-3-Clause, ISC, MPL-2.0.
2. `notice_included` is `true`.
3. `version` does not contain any pre-release marker. The pre-release markers
   are `-alpha`, `-beta`, and `-rc` (as substrings).

Every request that fails any condition receives the verdict **rejected**.

The verdict is always derived from the fields above; the requester name is
recorded for traceability and never affects the verdict.
