# Adding and selecting sources

Preserve existing entries and add each upstream repository once using its canonical URL. This repository catalogs upstream sources; full source trees and installed packages are not vendored here.

Before adopting a skill for implementation:

1. Match it to the actual task and inspect existing installed skills first.
2. Verify its GitHub source, stars, maintenance activity, release information, and applicable license. Verify trending placement separately if claiming it; do not infer it from stars or badges.
3. Compare credible alternatives, including relevant vendor-maintained sources. Popularity supports a decision but does not prove suitability or quality.
4. Read the exact skill instructions and the scripts, dependencies, hooks, network calls, credential access, and file mutations it would invoke. Pin the reviewed version. Metadata review alone is insufficient for execution approval.
5. Prefer a small, relevant selection. Distinguish installable skills from contributor workflows, applications, benchmarks, and learning collections. Do not run unrelated skills merely because their repository is popular.
6. Make scoped changes that preserve existing behavior, review the diff, and run checks appropriate to the change. When a failure appears, investigate its cause, fix it within scope, and verify again; report unresolved blockers honestly.
7. Record what was inspected, installed, executed, and tested separately. Never claim something is the best without task-specific evidence or mark an untested candidate as validated.

Store dated review evidence under `docs/`. Keep upstream attribution and license notices with any future copied material. Local installation status is historical and workstation-specific.
