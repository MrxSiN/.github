# MrxSiN Ecosystem Policy

Version: 2.0.0 | Proposed for owner approval | Canonical: `MrxSiN/.github/ECOSYSTEM_POLICY.md`

## Universal rules

- **Authority:** All humans, agents and automation MUST follow this policy, applicable project/family rules and scoped `AGENTS.md`. Local rules may strengthen but not weaken it; stop and ask on conflicts. Classify unknown repositories before development.
- **Ownership:** XAX owns semantic graphs, verification, compilation, ABI and backends; BBC owns Brainfuck frontend, BFX and optimization; XAX-MCP owns MCP transport, tools, permissions and agent integration. Consumers own domain logic. No duplicated toolchains, reversed ownership or circular dependencies.
- **Languages:** New/replaced production logic MUST use the project's designated XAX/Brainfuck architecture. Existing legacy code is not permission to extend it. No alternative language, hidden executable tooling or generated-source workaround. Assets, declarative formats and authorized retained code follow project rules.
- **No hardcoding:** Discover, derive or configure dynamic values; prohibit secrets, machine/toolchain paths, device IDs, obfuscated host symbols, brittle offsets, undocumented magic numbers, duplicated settings and assumed capabilities. Validate discovery; reject ambiguity safely. Define documented invariant specification/ABI/protocol constants, stable public identifiers, test fixtures and exact dependency pins once; never disguise dynamic values as constants.
- **Upstream issue → STOP → ASK:** If required XAX, BBC or XAX-MCP functionality is missing, unsupported, incomplete, incorrect or regressed, verify against latest upstream, identify its owner, search existing reports and open an issue (or reference/update an equivalent one). Include exact SHAs, reproduction, expected/actual behavior, evidence and impact. Record the URL, mark the entire task `BLOCKED-UPSTREAM`, stop implementation and ask the owner whether to continue. No automatic fixes, shims, private patches, language fallback, feature omission or downgrades. If reporting fails, supply proposed issue text and remain blocked; report security issues privately. Resume only with explicit recorded authorization; approval to resume does not waive other rules.
- **Always latest, always pinned:** Every BBC/XAX consumer (and XAX-MCP where used) MUST use the latest official default-branch commit, pinned by exact SHA in an authoritative machine-readable manifest. Check upstream at task start, before completion and release; update pins, rebuild and verify actual artifact identities. No stale pins, floating refs or silent downgrades. Recheck and retest if upstream advances; stop if freshness is unverifiable. Incompatibility invokes the upstream stop rule. Historical pins are for labeled historical replay only.
- **Three-repository development:** Any development task in XAX, BBC or XAX-MCP MUST include all three: obtain latest heads, read instructions/specs, assess impact, implement necessary changes in owning repos, synchronize pins/interfaces/docs/examples/artifacts and run relevant regression and integration tests. Record tested SHAs and justify unchanged repos; no artificial edits or commits. Use linked PRs and exact candidate SHAs for pre-merge integration; merge in dependency order, then repin to actual latest upstream heads, rebuild and reverify. Do not declare completion until all three are consistent and verified. Newly discovered upstream blockers trigger the stop rule even within an owner-requested task; explicit authorization to resolve a reported issue covers only that issue.
- **Engineering:** Apply SOLID, DRY, KISS, YAGNI, Law of Demeter, Separation of Concerns and Boy Scout Rule. Prefer correctness, compatibility and safety before optimization; avoid scope creep. Measure performance against comparable baselines and verify behavior parity.
- **Security:** Private vulnerability reporting, least privilege, input validation, sandbox integrity, sanitized logs and user privacy. No secret exposure, concealment, attestation spoofing or security bypass. Fail safely; preserve legitimate host behavior, fail closed for authorization/integrity checks.
- **Evidence:** Record exact source/toolchain SHAs, artifact hashes, environment, commands, results and limitations. Distinguish EXECUTED, MEASURED, NOT RUN and BLOCKED; distinguish compile, emulator and physical-device results. Preserve historical evidence; no fabricated results or readiness claims based on builds alone. Verify provenance, signing and reproducibility where applicable.
- **Git:** Work on branches; preserve unrelated edits. Use configured identity, plain commit/PR titles and no AI attribution. Link issues and PRs, document checks and blockers; owner reviews/merges. No direct default-branch pushes, force pushes, history rewrites or unauthorized releases. Update specs/docs at their authoritative source.
- **Policy sync:** Keep applicable canonical sections in marked root `AGENTS.md` blocks; preserve and reconcile local instructions. Synchronize affected repos in linked PRs. Exceptions require explicit owner approval, scope, rationale, approval link and expiry/review condition; no self-approved exceptions or weakening security, evidence or integrity.

## Family: Core tooling
- Preserve canonical XAX graphs, verified mutations, bootstrap provenance and deterministic artifacts; test semantic equivalence, validation failures, boundaries and affected targets across the three repos.
- New capabilities require execution and conformance evidence, not generated code or compilation alone; coordinate public format/API migrations.

## Family: Android runtime modules
- Preserve host behavior outside enabled features, package/signing identity, settings, recovery and clean rollback. Validate host compatibility; reject ambiguous discovery, contain failures and protect user data.
- Keep hot paths bounded; minimize allocations, reflection, IPC and blocking. Test affected host versions on physical devices, including disablement and recovery; no device-acceptance claims from desk tests.

## Family: HideAds
- Brainfuck owns feature decisions; host code provides mechanisms only. No duplicate classifiers, fallback verdicts or host-side policy fast paths.
- Prefer preventing unwanted rendering when supported; preserve legitimate and unknown content. Verify ABI/buffer bounds, policy parity, independent feature controls and generated-source integrity.

## Family: Pixel Evolved
- Integrate with native host UI, settings and lifecycle; protect user data, persistent state and recovery. Contain feature failures; measure frame-sensitive work and test upgrades/disablement.

## Family: Governance, assets, configuration and forks
- Preserve required formats, upstream licenses and provenance; no forced language migrations for inert assets/configs or authorized upstream-compatible forks. Classify new executable tooling before adding it; validate in its intended environment.

## Project: XAX
- XAX implementation/tooling; `XAX_SPEC.md` and scoped AI/compiler rules govern semantics. No invented textual XAX; unavoidable alternative tooling requires explicit approval and upstream stop where applicable.
- Use minimal expected-root verified graph transactions; preserve seed/bootstrap/ledger provenance and generated status. Verify conformance, native targets, bootstrap and BBC/MCP integration.

## Project: BBC
- All executable BBC source, bootstrap, examples and tests are plain Brainfuck. Existing generic external bootstrap utilities stay unchanged; XAX owns native lowering, ABI and packaging; no parallel backend.
- Use current XAX production driver and `XAX_PIN.json`; verify O0/reference parity, wrapping/bounds/reset/rejection, nested loops, deterministic bootstrap and affected native targets.

## Project: XAX-MCP
- XAX-only deployed runtime; schemas, regression data and packaging retain required formats. No adapter-side workload logic. Use verified workspace transactions and synchronize `native/xax-dependency.json`, CI refs and artifact identity.
- Verify tool/protocol contracts, isolation, permissions, cancellation and native/install readiness; keep experimental candidates separate from production.

## Project: GmailHideAds
- Brainfuck owns ad-row/process policy; preserve existing bfcc self-hosting and oracle until approved parity migration. Existing Java/C provides mechanisms only; new/replaced host logic targets XAX, BBC for applicable Brainfuck build work.
- Keep legacy detectors test-only; verify policy regeneration, legitimate rows, unknown inputs, caching and physical-device behavior.

## Project: ThreadsHideAds
- Brainfuck owns decisions; existing Java/C host and Python tooling are migration debt. New/replaced code follows BBC/XAX; unsupported work triggers upstream stop.
- Preserve model/Pando boundaries and append-only ABI IDs; regenerate bridges/tables from authoritative sources. Verify policy lint, generator parity, build and physical-device behavior.

## Project: TwitterHideAds
- Preserve Brainfuck policy and existing host boundary; new/replaced host code targets XAX. No silent expansion of legacy host code.
- Protect timeline/Compose behavior, organic posts, datasets and unknown-content pass-through; verify policy parity, discovery and physical-device behavior.

## Project: YouTubeHideAds
- Brainfuck policy and XAX host only; no conventional application source. Preserve independent feature controls, playback integrity, legitimate content and SponsorBlock privacy.
- Verify host contracts, artifact provenance and affected playback/device behavior.

## Project: PixelLauncherEvolved
- Retain Kotlin/Java → R8/DEX/ART architecture; no Brainfuck. XAX for supported new/replaced code; unsupported integration triggers upstream stop; new fallback requires explicit approval.
- No native runtime helpers except authorized DexKit role. Preserve native settings, layout, lifecycle and recovery; verify allocation/latency, compatibility and physical-device behavior.

## Project: PixelLockScreenEvolved
- Retain Kotlin SystemUI/Wallpaper integration; BBC/Brainfuck for suitable standalone tools, XAX for supported new/replaced code. No automatic Kotlin fallback or whole-runtime migration.
- Preserve native clock, AOD, wallpaper/depth effects, recovery, local image privacy and asset/model licensing; verify locator uniqueness, frame costs and physical-device behavior.

## Project: PixelPhotosEvolved
- Brainfuck backup policy and XAX module only; no alternative committed source language. Preserve original media, account privacy, backup integrity and reversible operations.
- Verify policy parity, settings, generated artifacts and actual local/cloud effects and device behavior; no guessed host symbols.

## Project: syncthing-liveupdate
- XAX only; no Brainfuck, Kotlin or Java application source. Verified native graph transactions and authoritative `toolchains.json` pin.
- Preserve Syncthing notification behavior across app, SystemUI and system_server; contain exceptions, minimize privileges and verify lifecycle, disablement and actual device execution.

## Project: .github
- Own canonical policy, registry, templates and synchronization; preserve existing security/community files. Verify applicable blocks, versions and local conflicts before declaring rollout complete.

## Pending classification (informational only)
- MrxSiN: accurate profile documentation/statistics; verify automation provenance.
- modern_inverted_mouse: cursor assets, accessibility, licensing and Windows compatibility.
- DoTA2-SmartCast: keybind semantics and game configuration compatibility.
- super-compact-dota2-keybinds: verify fork status, preserve upstream provenance and behavior.
- GShade: verify fork status, preserve shader formats, licenses and runtime compatibility.
- Previous audit identified 17 named repositories out of 22 reported; verify the remaining inventory and owner classification before applying policy to unregistered repos.
