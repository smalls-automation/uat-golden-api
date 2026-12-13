---
name: uat-cross-repo-review
version: 1
description: Review multi-repo contract compatibility
parameters:
  - name: pr_url
    type: string
tags: [uat, review]
---
Inspect {{ pr_url }} for cross-repository API contract drift.
