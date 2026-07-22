# Puppet Code & Module Development Specification

**Version 2.0 — July 2026**

This specification defines the standards for writing, structuring, testing, migrating, and
shipping Puppet code, plus the platform-upgrade practices that surround it. It is the
companion to `PUPPET.md` (the condensed AI-assistant prompt): the prompt states the rules;
this document states the rules *with rationale, syntax detail, and context* so humans and AI
assistants can resolve edge cases consistently.

Primary source: *Puppet 8 for DevOps Engineers* (David Sandilands, Packt, June 2023) —
written by a Puppet principal solutions architect and reviewed by Puppet staff — cross-checked
and updated against current (mid-2026) Perforce Puppet Core / Puppet Enterprise guidance and
community standards.

---

## 1. Scope and intended use

Applies to all Puppet language code (manifests, EPP templates, Hiera data, custom facts and
functions), module development, Bolt tasks and plans, legacy-code migration, the release
workflow, and platform upgrade practice. Target platform: **Puppet 8 language semantics** on
**Perforce Puppet Core 8.x** or **Puppet Enterprise** (2025.y stream / 2023.8 LTS). Puppet
≤ 7 compatibility is explicitly a non-goal except as a migration starting point (§19); where
a rule exists *because* of a Puppet 8 change, it is flagged. The community OpenVox fork
remains drop-in compatible with Puppet 8 — every language, testing, and design rule in this
document applies to it unchanged — but Puppet Core/PE is the assumed platform.

## 2. Ecosystem and toolchain baseline (2026)

Licensing context: since early 2025, open-source Puppet binaries ship as **Puppet Core** —
vendor-hardened packages behind a EULA and Forge API key (yum-puppetcore / apt /
artifacts-puppetcore endpoints, rubygems-puppetcore for gems), free for development up to
25 nodes, licensed above that, with defined security SLAs (CVSS 9–10 patched in 14 days).
Puppet Enterprise adds the console, orchestrator, Code Manager, RBAC, and support. Budget
for this in tooling: PDK ≥ 3.5 and current agent packages authenticate against Puppet Core
(`PUPPET_FORGE_TOKEN`); docs live at help.puppet.com.

| Concern | Standard choice (2026) | Notes |
|---|---|---|
| Runtime | Puppet Core 8.x (8.18+ as of mid-2026) or PE 2025.y / 2023.8 LTS | Puppet 7 EOL Apr 2025; Puppet 6 EOL Feb 2023 |
| Module scaffold/dev kit | **PDK 3.x** | `pdk new module/class/defined_type/task/fact/function`; ≥ 3.5 requires Puppet Core credentials; templates wire in Litmus |
| Lint | `puppet-lint` 5.x (+ plugin set incl. `legacy_facts`) | Configured via `.puppet-lint.rc` in the PDK template |
| Unit tests | `rspec-puppet`, `rspec-puppet-facts`, `puppetlabs_spec_helper`, `facterdb` | See §15 — tests are written FIRST |
| Acceptance tests | **`puppet_litmus` 2.x** + `puppetlabs/provision` | Serverspec-based; PDK-integrated; see §15.3 |
| Control-repo tests | `onceover` | Compiles all roles/profiles against factsets |
| Docs | `puppet-strings` | YARD tags; generates REFERENCE.md |
| stdlib | `puppetlabs-stdlib` ≥ 9 (10 requires Puppet ≥ 8) | **Functions namespaced since 9.0**: `stdlib::ensure_packages`, `stdlib::str2bool`, … Always use namespaced form |
| Facter | Facter 4 | Structured facts only |
| Orchestration | Bolt (PE: orchestrator via PCP transport) | |
| Secrets at rest | `hiera-eyaml` (pkcs7; GPG variant for multi-team) | |
| Vault integration | `vault_lookup`, `hiera_vault`; PE has a built-in Vault integration | |
| Code deploy | r10k (open source) / **Code Manager** (PE) | r10k 4.0 breaking changes — see §20.4 |
| Agent lifecycle | `puppetlabs-puppet_agent` module | Orchestrated agent upgrades — see §20.5 |
| Health checks | `puppetlabs/pe_status_check` | Pre-upgrade and steady-state gating — see §20.2 |
| Editor | VS Code + Puppet extension | Live lint/syntax, `puppet resource` insertion |
| Dev Ruby | 3.2 (matches Puppet 8's bundled Ruby) | |

Puppet-8-specific language changes every developer must know: strict mode is ON by default
(undefined variable access is an error, as is number + string arithmetic); legacy top-scope
facts are not collected or sent; unchanged resources are excluded from reports; Deferred
functions are lazily evaluated by default (a failing deferred function fails only its
resource, not the whole run); Hiera 3 backend support is gone; Ruby 3.2 and OpenSSL 3
underpin the runtime (affects extensions and native gems).

## 3. Core principles

1. **Declarative, not procedural.** Describe the desired end state; providers own the "how".
   Never write code whose correctness depends on execution sequence beyond declared
   dependencies.
2. **Idempotent and continuously enforced.** Code must be safe to run every 30 minutes
   forever. A resource that reports a change on every run (a non-idempotent exec, a `notify`
   resource) is a defect: it pollutes reports and destroys the corrective-vs-intentional
   change signal that gives Puppet its audit value. Litmus's `idempotent_apply` makes this
   contract executable — use it (§15.3).
3. **Absence is state too.** Declare what must NOT exist (`ensure => absent`, purged
   directories, `resources` purging with `noop => true` first) — removing a resource from
   code does not remove it from machines; plan removals deliberately, and use Git (not
   filebuckets) as the back-out mechanism.
4. **Uniqueness.** Resource titles are catalog-global. Duplicate management of the same
   system entity fails compilation by design — never work around it (e.g. with stdlib
   `ensure_packages` as a habit; it exists for multi-team political situations, not as a
   default).
5. **Data out of code.** Modules are site-agnostic; organizational data lives in Hiera and
   enters through profile parameters. Hardcoded org values in a shared module are a defect.
6. **Test first.** The spec is written before the manifest and encodes the requirement;
   code exists to turn specs green (§15). Untested code is undone code.
7. **Simplest thing that works, escalate later.** Premature abstraction (Hiera keys for
   uniform values, dynamic hierarchies, generic "flexible" classes) creates complexity with
   no payoff. Refactor when change actually demands it.
8. **Know what Puppet is bad at.** Not an application-deployment orchestrator, not a file
   synchronizer, not a binary-distribution channel, not a scheduler. Use Bolt for
   procedure, packages/archive for big payloads, and reject scope creep explicitly.

## 4. Language style

Base: the official Puppet language style guide, enforced via puppet-lint. Organizations may
extend (not weaken) it; record deviations in this document.

- Two-space indentation; no tabs (tabs also break Hiera YAML); no trailing whitespace;
  ≤ 140-character lines.
- Resource declarations: lowercase unquoted type; quoted title; one attribute per line;
  attribute names, `=>` arrows, and values aligned; **trailing comma after every attribute**
  (single-line Git diffs; also required for Forge approval); closing brace on its own line.
  Multiple bodies in one declaration are legal but avoided — single-purpose declarations.
- Quoting rules (lint-enforced): single quotes for literal strings; double quotes only when
  the string interpolates; always brace: `"${var}"`, including nested access
  `"${nested[1][0]}"` (no space before `[`). Unquoted bare words only for the restricted
  attribute-value vocabulary (e.g. `ensure => stopped`). Booleans and numbers unquoted.
  Escape-sequence gotcha: an invalid escape in double quotes (typically Windows paths)
  passes through but logs a warning — use single quotes for Windows paths.
- Heredocs: sparingly; acceptable for long `exec` commands; never for file content
  (templates/module files exist). If used, remember interpolation is OFF unless the end tag
  is double-quoted, and escapes must be explicitly enabled.
- Arrays/hashes: no trailing comma after the last element (book style); hash keys one per
  line with aligned arrows; keys should be strings (non-string keys cannot serialize into a
  catalog). Don't over-nest structures.
- Conditionals: bodies indented two spaces; every `case` and selector has a `default` (a
  `fail()` or empty `{}` both acceptable); selectors only in variable assignments;
  `unless` for negative conditions (no `elsif` allowed on `unless` — compilation failure).
  Regex cases expose capture variables (`$0`, `$1`…) inside the matched block.
- Naming: classes/modules lowercase, `::` namespaces ≤ ~2 levels; module names cannot nest
  and must not shadow reserved words or existing classes.
- Every public class, defined type, function, task, and plan carries puppet-strings
  documentation (`@summary`, `@param name description`, `@example`, `@api private` where
  applicable). `REFERENCE.md` is generated, not hand-written.
- Lint suppressions (`# lint:ignore:<rule>` … `# lint:endignore` or `.puppet-lint.rc`
  flags) require an inline justification and are treated as debt; they reduce Forge quality
  scoring.

## 5. Variables and data types

- Single assignment per scope; evaluation order matters for variables (declare before use)
  even though resource order does not. Strict mode (Puppet 8) makes undefined-variable
  access an error — never rely on silent `undef`.
- Names: lowercase start (or `_` for deliberately local-scope variables). Reserved/never
  assign: `$facts`, `$trusted`, `$server_facts`, `$title`, `$name`.
- **Type every parameter** as tightly as the domain allows:
  - `Enum['running','stopped']` for closed vocabularies; `Pattern[/regex/]` for shaped
    strings; `Integer[min,max]` / `Float[min,max]` for bounded numbers;
    `String[min,max]` for length-bounded strings.
  - `Optional[T]` only when omission is genuinely meaningful; `Variant[...]` for real
    unions (e.g. `Variant[String, Array[String]]`); `Tuple`/`Struct` for positional/keyed
    structures (note `Optional[key] => T` = key may be absent vs `key => Optional[T]` =
    value may be undef); parent types (`Any`, `Data`, `Collection`, `Scalar`, `Numeric`)
    only when breadth is the actual requirement.
  - `Sensitive[...]` wraps only basic types — **never combine `Sensitive` with
    `Enum`/`Pattern`** (does not work).
- Truthiness is dangerous: only `undef` converts to `false` in untyped context — the string
  `'false'`, `0`, `0.0`, and `''` are all truthy. Type Booleans as `Boolean` and convert
  explicitly with `stdlib::str2bool` / `stdlib::num2bool`.
- Explicit conversions elsewhere too: `Integer($s)`, `Float($s)`, `String($n)` — don't
  depend on context coercion. Don't compare mixed numeric/string values (`sort`, `max`,
  `min` error or behave badly).
- Scope: local beats node beats top. Read other scopes only via full namespace
  (`$class::var`, `$::global`) and treat any such read as a smell — data should arrive
  through parameters/Hiera, not cross-scope reads. Never set globals in code.
- Safe navigation of structures: `dig()`, `getvar('facts.os.release.full', 'default')`,
  `then`/`lest` — direct chained index access on a missing intermediate key fails
  compilation.

## 6. Facts and Facter

- Access facts exclusively through `$facts['..']['..']`. Legacy flat facts are gone in
  Puppet 8; the `$facts` form also makes provenance obvious.
- Weigh the infrastructure cost of every custom fact (they run on every agent, every run).
  Block or cache expensive/sensitive facts via `facter.conf` (`blocklist`, `ttls`).
- **External facts** (static YAML/JSON/txt or any-language executables in `facts.d/`) for
  simple values; note static external facts are always strings, and executables need a
  shebang on Unix / correct encoding on Windows (UTF-8 no BOM).
- **Custom facts** (Ruby, `lib/facter/`) when you need: confinement (`confine`), reading
  other facts, or weighted multi-source resolutions. Rules:
  - ALL logic inside `setcode`/`confine` blocks (code outside runs at unpredictable load
    time).
  - `confine` aggressively so facts only run where meaningful; share confinement logic via
    `Puppet.features`.
  - Weighted resolutions for fallback sources (`has_weight`); external facts weigh 1000 —
    exceed that to beat them.
  - `rescue` → `Facter.warn` + `nil` so a failing source degrades instead of erroring.
  - Set `timeout:` on resolutions (Facter 4).
  - Prefer dot-named structured facts (`Facter.add('app.version')`) over aggregate facts —
    partial failure only loses that leaf.
- Trusted facts (`$trusted`, certificate extensions like `pp_role`, set via
  `csr_attributes.yaml` before CSR creation) for anything with security weight —
  classification, environment binding — because clients cannot alter them post-signing.

## 7. Resources, types, and providers

- Discovery workflow: `puppet describe <type>` (`-p` providers, `--meta`), and
  `puppet resource <type> [name]` to generate code from live state (strip read-only attrs
  and default provider before committing).
- **Title/namevar pattern**: stable logical title, platform-specific `name` selected from
  facts — one logical resource referenced consistently across code.
- **package**: set `ensure` deliberately (`present`, exact version, range, `absent`,
  `purged`); `latest` only where continuous upgrade is an accepted policy. `source` for
  Windows installers; Chocolatey module for real Windows package management.
- **file**: `ensure => file|directory|link` (explicit kind); `content` from `epp()` or
  `file()`; array-of-sources fallback where useful; `validate_cmd` whenever a validator
  exists; `purge => true` + `recurse` + `ensure => directory` for "only Puppet-managed
  content" dirs; recursion capped small (≈ ≤10 files / ≤25 MB — checksumming cost),
  `max_files`/`recurselimit` as guards; big payloads via `puppet/archive` or an OS package;
  no `backup` (Git is the back-out); `replace => false` only for seed-once configs; omit
  `mode` on Windows and use `puppetlabs/acl`.
- **service**: always set both `ensure` and `enable` (provider defaults are
  implementation-defined); provide `start`/`stop`/`status`/`pattern` for script-less legacy
  services; `mask` where systemd units must be unstartable.
- **user/group**: manage SSH keys via the user's `purge_ssh_keys`; Windows: local accounts
  only, match name case so autorequires form.
- **exec** (last resort, dangerous):
  - Idempotency via exactly one of `creates` / `onlyif` / `unless` / `refreshonly => true`.
    "The command is harmless to re-run" is not acceptable — it still reports a change every
    run.
  - `refreshonly => true` + `subscribe` is the sanctioned pattern for
    run-after-config-change vendor scripts.
  - **Parametrized array form** whenever input isn't a fixed literal:
    `command => ['/bin/echo', $untrusted]` — arguments become literals, defeating
    `;`-style injection.
  - Set `path` or use absolute paths; PowerShell via the `powershell` provider module.
- **augeas**: sparingly — computationally expensive; prefer `file_line`, `concat`,
  ini/setting-level resource types.
- **notify resource**: debugging only; never in shipped code (non-idempotent report noise).
  Server-side logging functions (`notice()`, `warning()`, `err()`, `fail()`) are the
  production mechanism; `fail()` aborts compilation — no catalog is sent.
- Metaparameters: `audit` for tracking unmanaged attributes (act on its reports promptly —
  state.yaml re-baselines); `tag` + `--tags` for scoped runs (compliance subsets); `noop`
  per-resource for aggressive operations (`resources { 'user': purge => true }` starts life
  with `noop => true` and `unless_system_user` protection). Arrays of titles and
  per-reference overrides (`File['/x'] { group => 'y' }`) are endorsed but used sparingly;
  attribute splat `* => $hash` only where it aids per-OS attribute maps without hurting
  readability.

## 8. Anti-pattern catalog (do not write; refactor on contact)

| Anti-pattern | Why banned | Modern replacement |
|---|---|---|
| Exported resources / collectors (`@@`, `<<\| \|>>`) | Unreadable node coupling; PuppetDB dependency blocks scaling/HA; unpredictable with chaining | Explicit data via Hiera/PuppetDB queries; service discovery outside Puppet |
| Resource default statements (`File { ... }`) | Still **dynamically scoped** (unlike variables) — scope creep silently mutates unrelated resources | Arrays of titles, per-resource overrides, profiles |
| `default:` resource bodies | Overloaded multi-purpose declarations | Same as above |
| Abstract resource types (`Resource[$type]`) | Unreadable indirection | `case`/`if`; separate per-platform classes when divergence is real |
| `schedule` (type + metaparameter) | Windows of unenforced state; obscures what applies when | Enforce always; handle change windows via deployment process |
| Class `inherits` | Deprecated design; data does this better | Hiera + params |
| `params.pp` | Pre-Hiera-5 legacy | Module-layer Hiera (data-in-modules); tolerated only in trivial legacy modules |
| Anchor pattern (`anchor {}` sandwich) | DAG clutter; predates `contain` (Puppet 3.4) | `contain` |
| `create_resources()` / defined-type fan-out for iteration | Hides logic, one define per loop shape | `each`/`map` with inline resource declarations |
| `inline_template()` Ruby tricks | Pre-lambda looping workaround | Iteration functions |
| ERB templates in new code | Slower (full scope object per render), unvalidated (silent missing vars), Ruby dependency, no render tool, no new features | EPP with typed parameter tag |
| `hiera()` / `hiera_*()` functions | Deprecated, inconsistent results | `lookup()` / automatic parameter lookup |
| Legacy top-scope facts (`$::osfamily`) | Not collected in Puppet 8; override-prone | `$facts` hash |
| Global variables / resources in site.pp top scope | Applies to every node uncontrolled | Node definitions containing only classes+variables; Hiera for data |
| Manifest-order reliance | Breaks on refactor; historically catastrophic | Explicit relationships |
| Filebucket/`backup` | Unmanageable at scale | Git-based rollback |
| Whole-file templates for one setting | Fights other owners of the file; enforces stale formats | `file_line`, `concat`, setting-level types |
| Naive CA autosigning (`autosign = true`) in production | Signs anything | Policy-based autosign script with shared secret / cloud identity |
| `puppet module install` / hand-copied modules on servers | Untracked, gatekept, cache-inconsistent | Control repo + Puppetfile + r10k/Code Manager |
| Cross-environment `modulepath` / out-of-environment module install paths | Environment caching makes results inconsistent | Self-contained environments |
| Node definitions with resources/logic | All-or-nothing matching pitfalls; sprawl | `node default` + `pp_role` include; always keep a `node default` even if empty |
| YAML-based rspec (`rspec-puppet-yaml`) | Book strongly advises against | Plain rspec-puppet |
| lookup defaults to dodge failures | Masks missing data; code "works" wrongly | Let lookup fail; meaningful defaults only |

## 9. Relationships, ordering, containment, scope

- Puppet applies resources in manifest order *absent* dependencies, and continues past
  failures (dependents of a failed resource are skipped, everything else applies). Never
  lean on manifest order: every real dependency is declared.
- Metaparameters: `require`/`before` (order), `notify`/`subscribe` (order + refresh). One
  direction per relationship; put the metaparameter on the many-to-one side. Values are
  resource references, arrays allowed:
  `before => [File['/a','/b'], Service['x']]`. The main refresh-capable types are `service`,
  `exec`, `package`, and `mount` (service restarts; exec re-runs — or runs only then with
  `refreshonly`; package needs `reinstall_on_refresh`; mount remounts). Know your
  autorequires (`puppet describe`) before adding redundant edges.
- Chaining arrows: right-facing only (`->`, `~>`); conventionally used between classes
  (`Class['x::install'] -> Class['x::config'] ~> Class['x::service']` after including
  them — chaining alone does not declare classes). Metaparameters conventionally on
  resources. Dependency cycles are compile errors: produce the graph
  (validate.puppet.com, `puppet --graph`, VS Code) to break them.
- **Containment**: `include` does not contain — an outside dependency on class A does NOT
  cover classes A includes. `contain` where a class's includes must ride its external
  ordering (the component-module install/config/service pattern). Do NOT contain
  everywhere: over-containment manufactures dependency cycles (two apps containing the same
  shared class + an app-to-app dependency = cycle). Roles/profiles keeps containment rare.
- Scope: top (site.pp, ENC parameters), node (definitions, ENC classes), local
  (class/define/lambda). Nearest wins; cross-scope reads by namespace are possible but
  discouraged — Hiera is the data channel. ENC-returned variables are top-scope; only
  ENC-declared classes see node scope. Resource titles/references ignore scope entirely
  (catalog-global).

## 10. Templates, iteration, conditionals

- **EPP only.** Rationale (vs ERB): renders with only the variables it's given rather than
  materializing all facts+top scope (performance); typed, mandatory parameters validated
  before render (missing data errors instead of silently vanishing); pure Puppet syntax; has
  `puppet epp validate` / `puppet epp render --values '{...}'`; receives new features
  (Sensitive auto-unwrap ≥ 6.20).
- EPP conventions: parameter tag first content in file, hyphen-trimmed
  (`<%- | Boolean $cluster_enabled, String $options = '', | -%>`); params without defaults
  are mandatory; callers pass an explicit hash
  (`content => epp('mod/app.conf.epp', {'port' => $port})`); comment tags for
  template-internal notes; `<%%`/`%%>` to emit literal tags; if the parameter count would
  balloon absurdly, fall back to class-scope variable access deliberately.
- `inline_epp` chiefly for the Deferred-secret pattern:
  `content => Deferred('inline_epp', ['PASSWORD=<%= $password.unwrap %>', $vault_pair])` —
  the only sanctioned way to string-manipulate deferred values.
- Template vs setting-level management: prefer `file_line`/`concat`/ini resources when the
  file has multiple owners or only some settings matter; whole-file templates only for
  wholly-owned files; audit inherited templates for stale formats.
- Iteration: `each`/`reverse_each` (side effects, incl. declaring resources in the lambda),
  `map` (transform), `filter` (select), `reduce` (accumulate — remember the two-parameter
  accumulator signature and optional seed), `slice`/`step` (chunking), `all`/`any`/`index`
  (predicates). Type lambda parameters. Flow control: `next(v)` (substitute value),
  `break()` (stop, keep partial result), `return` (exits the enclosing class/function — not
  legal at top scope). Hash iteration: one param = `[key, value]` pairs, two params =
  key + value.
- Deferred functions: run on the agent at apply time; use for agent-only reachable services
  (vault) so secrets skip server and catalog; only core data types survive pluginsync; never
  interpolate a Deferred into a string (it stringifies the function object); Puppet 8
  evaluates them lazily so one failure costs one resource, not the run.

## 11. Module structure and development

- One module = one technology, granular, portable, no cross-module dependencies, no org
  data. If the module description needs "and", split it.
- Layout: `manifests/` (one class per file; `init.pp` = entry class named for the module),
  `data/` + module `hiera.yaml` (defaults), `files/`, `templates/`, `examples/` (several
  realistic declaration examples), `tasks/`, `plans/`, `facts.d/` (external facts),
  `lib/facter`, `lib/puppet/{functions,type,provider}`, `functions/` (Puppet-language),
  `types/` (type aliases), `spec/` (incl. `spec/acceptance` for Litmus), `metadata.json`,
  `README.md`, `REFERENCE.md` (generated), `.fixtures.yml`, `provision.yaml`, `.sync.yml`.
  Plugins pluginsync to agents/servers; be aware custom resource types are not
  environment-isolated by default (first-loaded wins globally — enable environment
  isolation if it matters; PE has it by default).
- **metadata.json is load-bearing**: supported OS list drives `on_supported_os` unit-test
  matrices, the Litmus/CI acceptance matrix, and Forge compatibility filtering; dependency
  bounds (e.g. stdlib `>= 9.0.0 < 11.0.0`) drive resolution. Keep it truthful.
- Standard component-module pattern:

  ```puppet
  class exampleapp (
    Boolean $package_managed = true,
    String  $package_version = '3',
    Boolean $service_enable  = true,
    Integer $jmx_heap_size   = 1024,
  ) {
    contain exampleapp::install
    contain exampleapp::config
    contain exampleapp::service

    Class['exampleapp::install']
    -> Class['exampleapp::config']
    ~> Class['exampleapp::service']
  }
  ```

  Parameters are the module's public API — consistent names (`*_managed`, `*_enable`),
  typed, documented. Subclasses take no parameters and read
  `$exampleapp::package_version` by namespace. For complex software, use per-component
  implementation classes and defined types for per-instance artifacts (vhost-style), with
  the main class doing a sane default install.
- Defined types: for repeatable, titled blocks; design inner resources to derive uniqueness
  from `$title`; no automatic parameter lookup — pass data in or `lookup()` explicitly;
  keep one per file like classes.
- Class size heuristic: fits on one editor screen. Keep bare-resource experiments in
  `examples/`, not shipped manifests.
- Workflow (PDK): `pdk new module` → `pdk new class|defined_type|task|...` (creates code +
  matching spec skeleton — write the spec first, §15) → `pdk validate [-a]` frequently →
  `pdk test unit [--puppet-version X]` → Litmus acceptance → `pdk build` / `pdk release`.
  Template customized via `.sync.yml` (e.g. `disable_legacy_facts: true`), propagated
  across many modules with modulesync.
- Forge consumption policy: search before writing. Evaluate compatibility (metadata-driven),
  release recency, downloads, endorsement (**Supported** — Puppet-supported, latest version
  only > **Approved** — meets published criteria > **Partner** > community), quality score,
  and author reputation (puppetlabs = the vendor; `puppet` namespace = Vox Pupuli
  community — high standards; known consultancies/vendors). DSC auto-generated modules
  carry upstream-quality risk. Air-gapped/regulated: mirror module *git repos* (history
  preserved) rather than tarballs. Review Forge module updates on a regular cadence instead
  of rare big-bang upgrades.

## 12. Roles and profiles

- Pattern, not keywords: a `role` module and a `profile` module (or several per team where
  change-control demands).
- **Role** = business capability, named in business terms (`role::buildserver`,
  `role::ecomweb`). Contains ONLY `include profile::...` lines — no parameters, no
  resources, no conditionals. **Exactly one role per node**; "needs two roles" defines a
  new role.
- **Profile** = technology stack wrapper. The only layer that touches Hiera: typed
  parameters filled by automatic parameter lookup, passed down into component-module
  declarations (`class { 'java': version => $java_version }`). Profiles may order modules
  when required.
- Component modules below stay generic and shareable. Result: business logic,
  implementation, and resource management decouple; node classification reduces to "assign
  the role".
- Sanctioned adaptations (use only under real pressure, and document): inline resources in
  a thin profile until it warrants a module; per-team profile modules; parameterized
  profiles whose class lists come from Hiera (`include_default` / `include_mandatory` /
  `include_additional` / `include_removal` arrays) for heritage estates — accepting the
  readability cost knowingly; a `noop` flag parameter (or `trlinkin/noop`) to onboard
  modules in report-only mode.
- Don't use component-module-style `contain`+ordering at the role/profile layer.

## 13. Hiera and data management

- Three layers, searched global → environment → module. **Do not use the global layer**
  (lives outside code deployment; legacy compatibility only). Environment layer = site and
  org data (in the control repo, or a separate data repo deployed via Puppetfile
  `:install_path => 'data'` when data ownership must be separated). Module layer = the
  module's own OS/platform-conditional defaults only, in its own namespace (a module cannot
  bind other namespaces — usable as a deliberate team-ownership boundary);
  `default_hierarchy` for non-merging fallbacks.
- Hierarchy design: as short as possible — every level is a lookup cost on every parameter
  of every run. Shape: most-specific → general, e.g.
  `nodes/%{trusted.certname}.yaml` → `owner/%{facts.org}.yaml` →
  `app_tier/%{facts.app_tier}.yaml` → `datacenter/%{facts.datacenter}.yaml` →
  `common.yaml`. Interpolate only `facts`, `trusted`, `server_facts`. Never the
  `environment` fact (that's what the environment layer is). Prefer custom facts over
  exotic hierarchy features; `glob`/`mapped_paths` are read-only knowledge for refactoring
  old code, not for new designs.
- Access: automatic parameter lookup on `class::param` keys is the default mechanism;
  explicit `lookup()` where APL can't reach (defined types, plans, dynamic keys). No
  `default_value` as failure-suppression; meaningful domain defaults belong on the class
  parameter.
- Merges: default `first`. Configure `unique` (flattened array union), `hash` (top-level
  key union, highest priority wins per key), `deep` (recursive; supports
  `knockout_prefix: '--'`, `merge_hash_arrays`, `sort_merged_arrays`) via the
  `lookup_options` reserved key in data — never per-call-site overrides. `lookup_options`
  itself hash-merges across the hierarchy (a higher level can flip a key's strategy —
  check when debugging). Deep merges > 3 nesting levels are a known performance hazard.
  Regex `lookup_options` keys + `convert_to: Sensitive` is the mechanism for
  blanket-securing secret keys.
- In-data interpolation functions (`lookup`, `alias` for structures, `literal` for `%`)
  de-duplicate data but complicate it — use sparingly, prefer explicit data.
- Custom backends by source cost: `data_hash` (cheap files), `lookup_key` (expensive APIs —
  eyaml, vault), `data_dig` (databases). Every extra backend is an availability dependency
  for catalog compilation — minimize.
- Debugging: `puppet lookup <key> --node N --environment E` (defaults lie: no node = the
  server itself, no environment = production). `--explain` for hierarchy walk/merge trace;
  `--debug` for syntax/backend errors; not together. Invalid YAML data files are silently
  skipped except under explain. Run as the puppet user. Common YAML wrecks: `---` typos,
  missing space after `:`, tabs, single-quoted `'%{var}'` (kills interpolation).
- Data accessibility for non-Puppet users: Betadots HDM (view-only in production) or an
  external data provider (PDS-style REST/CLI self-service) rather than granting repo access.

## 14. Secrets

Defense in depth — storage, transport, catalog, logs:

1. **At rest**: hiera-eyaml (pkcs7; GPG variant for multi-team key management) — the eyaml
   backend also reads plain YAML, so one hierarchy entry serves both. Better: keep secrets
   in a real store (HashiCorp Vault, Azure Key Vault) via its Hiera backend (PE ships a
   Vault integration).
2. **In the catalog/logs**: force `Sensitive` via `lookup_options` `convert_to` regex over
   ALL secret-key names. Pass wrapped values whole — resources with sensitive-aware
   attributes (e.g. `user.password`) take them directly; EPP templates unwrap
   automatically (≥ 6.20/7); execs must be wholly re-wrapped:
   `command => Sensitive("... ${secret.unwrap} ...")`. Set `show_diff => false` on files
   containing secrets (diffs land in reports). Know the limit: `Sensitive` redacts
   reports/logs, not the catalog itself — `binford2k/node_encrypt` or Deferred lookups keep
   secrets out of the catalog and PuppetDB.
3. **Agent-side fetch**: `Deferred('vault_lookup::lookup', [...])` so only the agent ever
   holds the secret. Deferred + `inline_epp` for templated secret files. Remember: no
   string interpolation of deferred values; failure behavior is function-defined.
4. Never: secrets in plain Hiera YAML, in code, in Bolt inventory plaintext, on CLI
   arguments (use `--password-prompt`), or unwrapped into `notify`/logs.

## 15. Test-driven development

Testing is not a phase after coding — it is how the code is written. The acceptance bar for
production code is written down and enforced: (1) clean PDK/lint validation with listed,
justified exceptions only; (2) rspec-puppet with 100% resource coverage; (3) Litmus
acceptance tests passing for modules that manage real system state. "MVP now, tests later"
is rejected — later never comes.

### 15.1 The TDD loop

For every class, defined type, fact, function, and task:

1. **Scaffold**: `pdk new class exampleapp::config` creates both the manifest stub and
   `spec/classes/config_spec.rb`.
2. **Red — write the spec first.** Express the *requirement* as expectations: which
   resources must exist with which attributes, which relationships must hold, which
   parameter values must raise errors. Run `pdk test unit`; it fails.
3. **Green** — write the minimal manifest that satisfies the spec.
4. **Refactor** — `pdk validate -a`, restructure freely; the spec suite is the safety net.
5. **Acceptance** — for behavior only observable on a real system (services actually
   running, ports listening, idempotency under a real agent), write the
   `spec/acceptance` test *before* the implementation detail it verifies, then run the
   Litmus cycle (§15.3).

Why spec-first matters in Puppet specifically: rspec-puppet compiles the catalog your code
produces, so a spec written after the fact tends to restate the manifest — worthless as a
regression net. A spec written first encodes intent (logic branches, contracts, error
behavior), which is exactly what protects you during refactors, Forge module bumps, and
Puppet version upgrades (§19 relies on this).

### 15.2 Unit testing (rspec-puppet)

- Specs per class (`spec/classes`), define (`spec/defines`), function, type alias.
- One `describe '<fully::qualified::name>'`; `context` blocks phrased
  "when/with/without …"; nest contexts to build scenarios; keep them readable.
- OS matrix from `on_supported_os` (rspec-puppet-facts, metadata-driven; extend
  archs/OSes via its options; combos absent from facterdb fail silently — check).
  `let(:facts) { os_facts }`; merge extras with `super().merge(...)`.
- Every context asserts `compile.with_all_deps` (catches dangling relationships that bare
  `compile` misses). Negative paths assert `compile.and_raise_error(/message/)` — cover
  valid, edge, AND invalid inputs.
- Behavior assertions: `contain_<type>('title')` (+`.with`/`.only_with`/`.without`,
  single-param shorthands), relationship matchers (`that_requires`, `that_comes_before`,
  `that_notifies`, `that_subscribes_to` — logically equivalent declarations pass
  regardless of arrow/metaparameter choice), count matchers. Reference syntax quirks:
  fully-qualified names, no leading `::`, `::` → `__` in matcher method names, unquoted
  titles inside reference strings.
- Inputs: `let(:params)` (`:undef` for undef), `let(:pre_condition)`/`let(:post_condition)`
  for required external classes, `let(:node)` (FQDN — seeds trusted certname facts),
  `let(:trusted_facts)`, `let(:trusted_external_data)`, `let(:node_params)`; defaults
  centralized in `spec_helper_local.rb` (`RSpec.configure` `c.default_*`) and
  `spec/default_module_facts.yml` (never edit the PDK-managed `default_facts.yml`).
- Hiera fixtures: `spec/fixtures/hiera/hiera.yaml` + data, wired per-spec
  (`let(:hiera_config)`) or globally (`c.hiera_config`).
- Dependencies via `.fixtures.yml` (forge + git sources, `ref`/`branch` pins); after
  editing it, `--clean-fixtures`.
- Coverage gate: `RSpec::Puppet::Coverage.report!(100)` in `spec_helper_local.rb`;
  reductions from 100% only for particular documented exceptions.
- For large legacy modules with no specs, seed a baseline with generators
  (puppet-retrospec, catalog_rspec, create_specs) — then *improve* the generated specs
  into requirement statements; don't ship the mirror.

### 15.3 Acceptance testing (puppet_litmus)

Litmus is the first-party acceptance harness (PDK templates wire it in): it provisions real
targets, installs an agent and your built module, runs Serverspec-style RSpec against the
live system over Bolt transports, and tears down.

- Layout: tests in `spec/acceptance/`, helper in `spec_helper_acceptance.rb`; target sets
  named in `provision.yaml` (docker images, vagrant boxes, cloud provisioners via the
  `puppetlabs/provision` module); provisioned inventory lands in
  `spec/fixtures/litmus_inventory.yaml` (a Bolt inventory).
- The cycle:

  ```
  pdk bundle exec rake 'litmus:provision_list[default]'   # or litmus:provision[docker, litmusimage/ubuntu:22.04]
  pdk bundle exec rake 'litmus:install_agent[puppet8]'    # PUPPET_VERSION env also honored
  pdk bundle exec rake litmus:install_module              # builds tarball, pushes via Bolt
  pdk bundle exec rake litmus:acceptance:parallel         # all targets; TARGET_HOST to scope
  pdk bundle exec rake litmus:tear_down
  ```

- **`idempotent_apply` is mandatory** in acceptance specs: it applies the manifest, then
  applies it again and fails if the second run reports changes — the executable form of
  the idempotency principle. Other helpers: `apply_manifest`, `run_shell`,
  `bolt_run_script`, `bolt_upload_file`.
- Write acceptance expectations against observable requirements (package installed,
  service running and enabled, port listening, config content valid), not internal
  resource structure — that's the unit suite's job.
- CI: matrix acceptance jobs (OS × Puppet collection) generated from `metadata.json` in
  GitHub Actions (the pattern used across puppetlabs modules); run acceptance on
  merge/nightly if per-PR is too slow, but never release without it.
- Serverspec can additionally run post-deployment against live estates as a pipeline
  verification stage (independent of Litmus).

### 15.4 Whole-estate and version-forward testing

- **Control repo**: onceover compiles all roles/profiles against representative factsets —
  the cheap whole-estate regression gate on every control-repo PR.
- **Version-forward**: run unit suites against the *target* version before platform
  upgrades: `pdk test unit --puppet-version=8` / `--pe-version=<ver>` (or
  `PUPPET_GEM_VERSION` in the Gemfile). This is a prerequisite step in §19 and §20.
- **Catalog diffing** for high-risk changes and migrations: octocatalog-diff (offline,
  compares catalogs across branches and Puppet versions) or `voxpupuli/catalog_diff`
  (against live infrastructure); PE users can gate pipelines with Continuous Delivery for
  PE impact analysis (per-commit catalog diff reports).
- **CI gates**: every PR runs syntax + lint + unit (pre-commit hooks locally: puppet parser
  validate, lint, epp validate); merges blocked on green; deployment automated via
  webhooks (r10k/Code Manager).

## 16. Bolt (procedural automation)

- Position: Bolt covers what declarative Puppet shouldn't — ordered, one-shot, procedural
  work (restarts, installers, migrations). If it should stay true continuously, it's
  Puppet code; if it's an action, it's a task/plan. In PE the same content runs through the
  orchestrator (PCP transport) with RBAC and logging.
- Project: `bolt project init`; `bolt-project.yaml` (lowercase name; module allowlists via
  `plans:`/`tasks:` keys control what users see), `inventory.yaml` with group nesting for
  shared transport config, per-subgroup overrides; embedded `boltdir/` when riding inside
  an app repo. Manage modules via `bolt module add/install` (resolver-owned Puppetfile);
  pins/git sources added manually + `--force`.
- Inventory hygiene: no plaintext credentials — `pkcs7` secret plugin
  (`bolt secret createkeys`, `bolt secret encrypt`) or `prompt` plugin; dynamic targets
  via reference plugins (puppetdb query, terraform state) rather than hand-maintained
  lists.
- Tasks: single-action scripts (any language; shebang on Unix; PowerShell uses `param()`,
  others get `$PT_*` env vars + JSON stdin). Metadata JSON: description, **tightly typed
  parameters** (enums/bounded — this is an injection surface), defaults,
  `"sensitive": true` on secrets, `"supports_noop"` honored in the implementation
  (`_noop`), `implementations` + `requirements` for cross-platform,
  `"private": true` while incubating. Output: single JSON object on stdout; failures as
  `{"_error": {"msg","kind","details"}}`. Scaffold with `pdk new task`.
- Plans: prefer Puppet-language plans (YAML plans for trivial sequences only). `TargetSpec`
  parameters; `get_targets`; `run_command`/`run_task`/`run_script`/`upload_file`;
  `apply_prep` before `apply` blocks; sub-plans via `run_plan` (peadm-style `subplan/`
  layout) to keep any one plan small; error handling with
  `'_catch_errors' => true` + per-`Result` branching on `.ok`/`.error.message`, or
  `catch_errors()`, `fail_plan()` for validation; output via
  `out::message`/`out::verbose`; explicit `return`. Hiera in plans: `plan_hierarchy` (no
  node-bound data outside `apply`); no automatic parameter lookup; no Deferred. Document
  with `@summary`/`@param`/`@api private` (drives `bolt plan show`). PDK can't validate
  plans — configure ignores rather than shipping unvalidated code silently.
- Operations: `--rerun failure` for clean retry loops; JSON output format for machine
  consumption; PE orchestrator constraints: the queue doesn't scale horizontally — keep
  tasks < 5 minutes and batch large target sets.

## 17. Environments, classification, release management

- **Environments**: directory environments only, default paths untouched; environment name
  = "Puppet code environment" in conversation (disambiguate from org environments). Never
  cross-mount modulepaths between environments (cache incoherence). `environment.conf`:
  `config_version` pointed at the shipped Git-revision script (run logs ↔ commits);
  `environment_timeout` only in global config, only `0` or `unlimited`. Know the caching
  model: manifests and hiera.yaml are cached at environment load; Hiera *data files* and
  templates are read fresh every use — undeployed local edits to data WILL take effect
  (drift hazard), code edits won't.
- **Classification**: one mechanism, kept boring. Open source: a single `node default`
  reading `getvar('trusted.extensions.pp_role')`, failing fast on missing/undefined role
  class, then `include($role)`; environment set in agent `puppet.conf`. PE: node groups
  matching `pp_role`/`pp_environment` trusted facts 1:1 (what support expects); keep
  environment groups free of class params/variables; remember child groups inherit rules,
  pinning can't bypass parent rules, and a rule-less child applies nothing. Hiera-driven
  class lists (`lookup('classes', ...)` inside `node default` only) are the sanctioned
  data-driven variant; ENC scripts are for existing ecosystems (Foreman) — don't write
  your own. Role changes requiring cert regeneration is a feature (anti-tamper), not a
  bug.
- **Release**: Git control repo (puppetlabs/control-repo template) — `Puppetfile`,
  `site.pp`, `site-modules/` (role/profile/adhoc), Hiera data, branch-per-environment.
  Puppetfile pins every module (no transitive resolution — list dependencies); prefer the
  **module-centric flow**: every internal module at
  `:branch => :control_branch, :default_branch => 'main'`, promotion = merging module
  branches dev → uat → prod, teams deploy independently, no Puppetfile gatekeeper. The
  pin-everything control-repo-centric flow remains valid where central gating is a
  requirement (use r10k prefixes/multiple control repos for team isolation). Feature
  branches deploy as temporary environments, exercised on canary nodes
  (`puppet agent -t --environment=<branch>`; PE "one-time run" exception group) before
  promotion. Deploys via r10k/Code Manager webhooks from CI — humans don't run deploys
  from laptops, and nobody edits `/etc/puppetlabs/code` by hand. Watch deploy impact
  (JRuby lock) or use PE lockless deploys.

## 18. Performance and platform-aware coding

Code shape drives infrastructure cost: each catalog compile occupies a JRuby instance
(capacity ≈ clients ÷ (run-interval ÷ avg-compile-time)). Therefore:

- Keep catalogs lean: avoid thousands of file resources (package/archive them), slow
  functions, and gratuitous facts; investigate outliers in compile time, apply time,
  resource count, fact time — "there should be a reason for it".
- Expensive facts: confine, cache (`ttls`), or block; remember every fact runs on every
  agent every run.
- Avoid Hiera shapes with deep merges/nesting > 3 and backend sprawl (each backend is a
  compile-time availability dependency).
- Distribute agent runs (`puppet_run_scheduler`) to avoid thundering herds; keep JRuby
  pool usage < 80%.
- PuppetDB queries in code (`puppetdb_query`) sparingly — report/event endpoints can
  return huge datasets and load the system; never expose PuppetDB unauthenticated.
- No-op mode is the safe rollout instrument: per-resource/class `noop`, profile-level
  no-op flags, purge operations born with `noop => true` until reviewed.

## 19. Migrating legacy code to Puppet 8

Two scenarios, one invariant: **the test safety net comes before the version bump.** You
cannot safely migrate code you cannot verify — get specs green on the *current* version
first (seeding with generators if none exist, §15.2), then move the version under test and
fix the red, then prove equivalence with catalog diffs, then roll out via canary
environments in no-op.

### 19.1 Scenario 1: Puppet 7 → Puppet 8

Puppet 7 is EOL (April 2025); this migration is overdue wherever it hasn't happened. A
Puppet 8 server supports 6.x/7.x/8.x agents, so the platform bridge state is safe — the
work is in the code.

Checklist, in order:

1. **Test forward.** `pdk test unit --puppet-version=8` (or set `PUPPET_GEM_VERSION`).
   Triage every failure into the categories below.
2. **Legacy facts.** Puppet 8 agents no longer collect or send legacy facts — code and
   Hiera hierarchies referencing `$osfamily`, `$::operatingsystemmajrelease`,
   `%{::hostname}` etc. silently lose their data. Run the **`legacy_facts` puppet-lint
   plugin** across manifests; grep Hiera `hiera.yaml` files and data interpolations too.
   Rewrite to structured `$facts['os']['family']` / `%{facts.os.family}` equivalents
   (the upgrade docs publish a full mapping table, including the awkward ones like
   `memoryfree_mb`).
3. **Strict mode.** Now-fatal: referencing undefined variables, string+number arithmetic,
   strict fact references. Fix the code; do NOT ship the `puppet.conf` reverts
   (`strict_variables = false` etc.) except as a time-boxed bridge, documented as debt.
4. **Hiera 3 remnants.** Hiera 3 backend support is removed — any `hiera.yaml` version-3
   files, `hiera_*()` calls, or custom Hiera 3 backends must be converted to Hiera 5 /
   `lookup()` first.
5. **Ruby 3.2 extensions.** Custom facts, functions, types & providers, and report
   processors run on Ruby 3.2 — review against the published Puppet 8 compatibility notes
   (frozen string literals and removed stdlib Ruby methods are the usual breakage);
   `pdk validate` checks Ruby against the target version. Anything compiled against
   Puppet's OpenSSL must be rebuilt for OpenSSL 3.
6. **Behavioral deltas.** Unchanged resources disappear from reports (fix dashboards that
   counted them; restore per-agent with `exclude_unchanged_resources = false` only if
   monitoring genuinely requires it). Deferred functions are now lazily evaluated
   (per-resource failure isolation — generally an improvement, but verify any code that
   relied on preprocessing).
7. **Dependencies.** Bump Forge modules to Puppet-8-compatible releases (stdlib ≥ 9 —
   adopt namespaced functions while you're there); update `metadata.json`
   `requirements.puppet` to `>= 8.0.0 < 9.0.0` bounds; re-run the whole unit matrix.
8. **Prove equivalence.** Compile catalogs for representative nodes under 7 and 8 and
   diff them (octocatalog-diff cross-version, or catalog_diff against live compile
   servers). Investigate every difference — expected (report format, fact shape) vs
   defect.
9. **Roll out.** Server infrastructure first (§20), then canary node sets via a
   feature-branch environment in no-op, then fleet agents via the `puppet_agent` module.

### 19.2 Scenario 2: Puppet 4.x / 5.x / 6.x → Puppet 8

Treat this as a **refactor into modern Puppet, not a port**. There is no single-hop
official path; the platform steps sequentially (6 → 7 → 8 for agents; PE hop chain in
§20.3), but the *code* should be modernized against this spec once, targeting 8 directly,
and validated with catalog diffs at each platform hop.

Code sweep — find and replace, oldest habits first:

| Era | Pattern to find | Replacement |
|---|---|---|
| ≤ 3.x idioms surviving in old repos | `import`, node inheritance, ruby DSL manifests, everything-is-a-string variable handling | Delete/rewrite; typed parameters |
| 4.x-era | `params.pp` inheritance (`inherits x::params`) | Module-layer Hiera (data-in-modules) |
| 4.x-era | Anchor pattern (`Anchor['start'] -> ...`) | `contain` |
| 4.x/5.x | `hiera()`, `hiera_array()`, `hiera_hash()`, `hiera_include()` | `lookup()` / automatic parameter lookup; Hiera 5 `hiera.yaml` everywhere |
| 4.x/5.x | `create_resources()`, defined-type iteration fan-outs, `inline_template()` Ruby loops | `each`/`map` with inline resources |
| all | ERB templates | EPP with typed parameter tags (convert opportunistically; prioritize templates that break) |
| all | Untyped class parameters, `validate_*` stdlib calls | Data types (`String`, `Enum`, `Stdlib::*` aliases) |
| all | Top-scope fact variables (`$::osfamily`) | `$facts` hash (fatal by Puppet 8, not just style) |
| 5.x/6.x | Deprecated stdlib functions (type-conversion shims, `ensure_packages` habit) | Built-in conversion functions; namespaced `stdlib::*` calls |
| 6.x boundary | Types that moved out of core | Add `puppetlabs/*_core` module dependencies (cron_core, mount_core, sshkeys_core, host_core, yumrepo_core, …) |
| pre-4.6 | Plaintext secret handling | `Sensitive`, eyaml/Vault (§14) |

Platform-hop specifics to schedule around:

- **Facter 3 → 4** (at the 6 → 7 boundary): run `puppet facts diff` on representative
  nodes before upgrading agents to preview fact-value changes that will hit Hiera
  hierarchies and conditional logic.
- **Agents must never be newer than their server**; a Puppet 8 server accepts 6.x+ agents,
  so old fleets can hop 6 → 8 agents *after* the server is on 8. Agents older than 6
  can't use the `puppet_agent` upgrade module — plan reinstalls.
- **PE estates** follow the supported hop chain (§20.3); validate code + catalog diffs at
  each hop rather than only at the end.
- Rebuild the CA relationship only if forced — cert regeneration is required when trusted
  fact extensions (`pp_role`) must change, which migrations sometimes use as the moment to
  adopt trusted-fact classification (§17).

Sequencing recommendation for large estates: modernize code against Puppet 8 in CI first
(the unit matrix can test 6/7/8 simultaneously via `--puppet-version`), keep it deployable
to the old platform during the transition, upgrade platform, then delete the
compatibility shims.

### 19.3 Rewrites vs migration

Migrating *Puppet* code forward is mandatory maintenance. Rewriting *other* automation
into Puppet is not: require a maintenance justification before re-platforming working
scripts — translation into declarative code loses intent ("only the method is visible, not
the intended final state") and breeds subtle errors. Wrap working procedural automation in
Bolt tasks instead (§16), and rewrite only what actually hurts.

## 20. Platform upgrades — server administration

Guidance for administrators upgrading Puppet Enterprise or Puppet Core infrastructure.
Developers: §19 is your half; coordinate — code readiness gates platform upgrades.

### 20.1 Version strategy

- **PE streams (2026):** PE 2023.8.z is the final LTS (maintenance ends Aug 2026; overlap
  support ends Feb 2027). PE 2025.y is the current stream. From **PE 2026.0 the LTS/STS
  model is replaced by "Latest / Latest-1"**: Latest gets 12 months of full support
  (quarterly minors), Latest-1 gets 12 months of security/defect fixes. Practical
  consequence: **plan for an annual major PE upgrade** as routine operations, not a
  project. Be off 2023.8 before its window closes.
- **Puppet Core:** ~monthly 8.x releases (8.18+ as of mid-2026), delivered via
  authenticated repos (Forge API key; MFA on the account; username literally
  `forge-key`). Track currency continuously — small frequent upgrades beat rare big-bang
  ones, exactly as with Forge modules.
- **Component compatibility:** PuppetDB 8 requires Puppet Server 8, Java 11+ (17
  recommended), PostgreSQL 11+ (**14+ recommended**). PE bundles and migrates its own
  pe-postgresql during upgrades — check the release's component table.

### 20.2 Before any upgrade

1. **Read the upgrade cautions page for the target version.** Recent examples that bite:
   r10k 4.0 in PE 2023.4+ (SSH host-key verification now required — populate
   `r10k_known_hosts`; `purge_whitelist` → `purge_allowlist`; Git module refs must be
   explicit), Java 17 + G1 GC from PE 2023.0 (retest custom JVM args), the platform
   moving to Puppet 8 at PE 2023.4 (all of §19.1 applies to your code first), tasks/plans
   with `"private": true` metadata blocking 2023.8 → 2025.x.
2. **Health-check the estate:** deploy `puppetlabs/pe_status_check` and drive it to all
   green (or documented exceptions) — it fact-checks services, certificate/CRL expiry,
   disk, memory, JRuby headroom, queue depths. Run
   `pe_status_check::agent_state_summary` to find failed/unresponsive/noop agents before
   you change anything — an unhealthy fleet makes upgrade fallout undiagnosable.
3. **Back up:** `puppet-backup create --dir=<DIR>` covering all four scopes
   (`certs`, `code`, `config`, `puppetdb` — keep them together for restore); stop
   `pe_databases-*` timers around it; **secret keys are not included** — copy
   `/etc/puppetlabs/orchestration-services/conf.d/secrets/` separately. Backup covers the
   primary only (compilers are rebuilt, replicas reprovisioned).
4. **Validate code forward** (§15.4/§19): unit suites against the target version
   (`pdk test unit --pe-version=<target>`), catalog diffs for representative roles.
5. Snapshot/read the current tuning (`puppet infrastructure tune` output, custom
   `pe.conf` values) so intentional tuning survives the upgrade.

### 20.3 Supported PE upgrade paths

Hop chain — never skip hops:

`2019.y → 2019.8.z → 2021.7.z → 2023.8.z → 2025.x`

Within-stream minors upgrade directly; 2023.8.z (LTS) upgrades **directly** to the current
2025 release. Anything older than 2019.8 goes through archived-docs territory — for very
old installs (≤ 2018.1), prefer the **migration path**: stand up a fresh primary at the
target version and move via backup/restore (there is a dedicated documented variant for
peadm-managed installs), then repoint agents.

### 20.4 Upgrade order and procedure

The invariant across all architectures: **primary server (with its PostgreSQL) →
compilers → replica → agents last.** Infrastructure nodes must run the same agent version
as the primary before fleet agents move — agent runs and replication fail on mismatched
infrastructure.

- **Standard installs:** installer tarball (`puppet-enterprise-installer`) or Puppet
  Installation Manager (PIM — guided or JSON-params CLI). Non-primary infrastructure via
  `puppet infrastructure upgrade compiler <fqdn>` / `puppet infrastructure upgrade
  replica <fqdn>`.
- **Large/XL and DR architectures:** use `peadm::upgrade`
  (`bolt plan run peadm::upgrade --params @params.json` — version, hosts, optionally
  `begin_at_step` to resume a failed run and `r10k_known_hosts` for PE 2023.4+). It
  sequences the work as: stop puppet services on infra nodes → upgrade cluster A (primary
  + its PostgreSQL + compilers) → upgrade cluster B (replica + its PostgreSQL + its
  compilers) → resume services. peadm also provides install/convert/add_compiler/
  add_replica and (experimental) backup/restore plans — manage PE architecture as code.
- **DR replicas:** upgraded as part of the sequence (cluster B); after a
  *restore*-based migration, discard and reprovision the replica rather than trusting it.
- **Code deployment during upgrades:** quiesce deploys; after upgrade, verify Code
  Manager/r10k with a no-op deploy of production before opening the pipeline (r10k 4.0
  changes have broken post-upgrade deploys more than anything else recently).
- **OS upgrades of the primary** ride the backup → fresh-install → restore path, not
  in-place.

### 20.5 Agent upgrades

- Servers first, always. Compatibility: a Puppet 8 server (PE 2023.4+) supports 6.x, 7.x,
  and 8.x agents; a 7.x server supports 6.x/7.x. **An agent must never be newer than its
  server.** Use the mixed state (old agents / new server) as the deliberate bridge while
  §19 code work completes.
- Orchestrate with the **`puppetlabs-puppet_agent` module**:
  `class { 'puppet_agent': package_version => 'auto' }` on PE pins the fleet to the
  primary's version and rides each PE upgrade automatically; on Puppet Core set
  `package_version` explicitly plus `collection => 'puppet8'`. Requires agents to already
  be ≥ Puppet 6 (older = reinstall). The `puppet_agent::install` task exists but is not
  recommended for upgrades (Windows runs it async — verify completion, don't assume).
- From PE 2023.8.2/2025.1, agent package downloads are authenticated — factor credentials
  into repo mirrors and install scripts.
- Roll agents in waves (canary group → broader rings), watching corrective-change and
  failure rates per ring (`pe_status_check::agent_state_summary`, report dashboards)
  before the next ring.

### 20.6 Puppet Core (open-source) server upgrades

Same discipline, fewer tools: upgrade the CA/primary Puppet Server first, then compilers,
then PuppetDB (respecting its Server/PostgreSQL requirements — plan the PostgreSQL 14+
move if still on older), then agents (`puppet_agent` module with `collection`). Keep the
CA on the single primary; never mix the legacy Ruby cert commands with `puppetserver ca`
tooling (CA corruption risk). For 7 → 8 specifically: all of §19.1's platform notes apply
(Ruby 3.2 gems on the server, Hiera 3 backends gone, legacy facts) — validate control-repo
and module code forward *before* the server moves, since the server compiles with the new
semantics for old agents too.

### 20.7 After any upgrade

Verify services (`/status/v1/services`, PE console status), run the pe_status_check
plans, deploy code no-op, run a canary agent ring, and watch the operational dashboards
(JRuby usage, compile times, PuppetDB queue) against your pre-upgrade baseline before
declaring success. Keep the backup until the estate has been stable for a full change
cycle.

## 21. Adoption and process practices (project-level)

- Deliver in increments with visible value; one focused objective per sprint beats
  scattered parallel work (isolation kills meaningful review). Maintain a living
  best-practices document recording team decisions (this document is that artifact —
  update it).
- Define minimum production acceptance criteria (validation clean, spec-first coverage,
  Litmus acceptance) and refuse "MVP now, tests later".
- Brownfield: agent + facts first (instant CMDB), wrap existing scripts in Bolt second,
  enforce a non-negotiable baseline third, then no-op-first profiles converting drift into
  either recorded Hiera exceptions or enforced remediation. Never blind-enforce on
  heritage estates.
- Platform engineering: Puppet is a product run by a platform team; self-service for
  consuming teams (they own their code and roles); the platform team must not gatekeep all
  code review. Day 0 provision (Terraform), Day 1 configure (Puppet), Day 2 enforce
  (Puppet) — don't drag Puppet into Day 0 or app deployment.
- Regulated environments: engage change/risk/audit teams before implementation; scope
  honestly; document explicitly what the platform will not do (binary distribution,
  large-scale file sync, long-running orchestration jobs).
- Rewrites of working automation into Puppet need a maintenance justification (§19.3).

## 22. Currency notes: where the 2023 book is superseded

| Book (June 2023) | 2026 reality |
|---|---|
| Open-source Puppet freely downloadable | **Puppet Core**: EULA + Forge API key, free developer license ≤ 25 nodes, licensed above; hardened packages with security SLAs; docs at help.puppet.com. (Community alternative: the OpenVox fork, Puppet-8 drop-in) |
| PDK 2.x; didn't yet support Puppet 8 | PDK 3.x supports Puppet 8; ≥ 3.5 authenticates against Puppet Core; templates wire in puppet_litmus |
| Puppet 8 "expected in PE 2023.3" | Landed in PE 2023.4; PE 2023.8 = final LTS; PE 2025.y current; Latest/Latest-1 annual lifecycle from PE 2026.0 |
| Puppet 7 current alongside 8 | Puppet 7 EOL April 2025 — 7 → 8 migration (§19.1) is due everywhere |
| stdlib functions called bare (`ensure_packages`) | stdlib ≥ 9 namespaces them (`stdlib::ensure_packages`); stdlib 10 (2026) requires Puppet ≥ 8 |
| Serverspec noted as "not PDK-integrated" acceptance option; Litmus unmentioned | **puppet_litmus** is the first-party, PDK-integrated acceptance harness (Serverspec matchers inside it) — see §15.3 |
| catalog_preview for migration diffing | Deprecated (toy-chest); use octocatalog-diff or voxpupuli/catalog_diff; PE: CD4PE impact analysis |
| r10k 3.x behavior | r10k 4.0 (PE 2023.4+): SSH host-key verification required, `purge_allowlist` rename — the top upgrade caution |
| Facter 4 new | Facter 4 standard; `puppet facts diff` remains the 6 → 7 fact-change preview tool |
| — | `pe_status_check` and `peadm` are now the standard admin instruments for health-gating and architecture-as-code upgrades (§20) |

Everything else in this specification — language semantics, style, anti-patterns,
roles/profiles, Hiera design, testing methodology, Bolt authoring, classification and
release workflow — is unchanged from the book's guidance and remains current.

---

*Maintenance: revisit §2, §20, and §22 (toolchain/upgrade/currency) quarterly; the language
and design sections are stable. Record organizational deviations inline with rationale.*
