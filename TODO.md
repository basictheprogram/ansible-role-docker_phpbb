# TODO — ansible-role-docker_phpbb

## Session: ansible-sync-role pass (2026-12-16)

Re-ran the sync on top of the work staged on 2026-09-24. Config files,
`CLAUDE.md`, task reachability, templates, `ansible-lint` (0 failures,
production profile), fixtures and test layout were already current.

Changes this session:

* **Breaking:** dropped Ubuntu 22.04 (jammy; standard support ends
  2027-04-30). Removed from the `meta/main.yml` description, the README
  platform table and `molecule.yml`. The role now supports Ubuntu noble
  and resolute and Debian trixie.
* Preflight now also asserts the host is Debian-family and that
  `phpbb_database_password` equals `phpbb_mysql_password` (`CLAUDE.md`
  already said they must match, but nothing checked). Both make the role
  fail early where it previously ran. The new password assertion has no
  `no_log`, so its message is visible; it prints no secret values.
* `phpbb_image` default is now `basictheprogram/crossfire-phpbb3:3.3.20`.
  The in-progress edit had no colon before the tag, which would have
  made Docker pull an image named `crossfire-phpbb3.3.20`; fixed, and the
  README, `DESIGN.md`, `CLAUDE.md` and `meta/argument_specs.yml` updated
  from `3.3.15`. (The 2026-09-24 entry below that mentions `3.3.15` is
  history and was left as written.)
* `CLAUDE.md` pointed at `molecule/default/requirements.txt`; the file is
  `molecule/requirements.txt`.

Done later the same day (2026-12-16): everything above was committed in
logical groups; the CI workflow and Dependabot config were added; three
Dependabot hook bumps were merged (gitleaks 8.30.1, hadolint 2.16.1,
ruff-pre-commit 0.17.7); the default branch moved from `main` to
`ansible-core-2.20`, which the workflow and Dependabot now follow; the
old `main` branch and the merged Dependabot branch were deleted; the
restart handlers were guarded so molecule can converge; and the README
variable table gained `phpbb_database_port`, `phpbb_database_name` and
`phpbb_database_user`. CI is green: Lint plus noble, resolute and
trixie on ansible-core 2.20 and latest (run 49867913417), covering
converge, idempotence and the tests.

Flagged, not resolved:

* **The garbled subject line of `330a070`** (analysis text "Repo type:
  role repo. Diff is ..." ahead of `docs: link ansible-role-traefik ...`)
  is in the history of `ansible-core-2.20`, the only branch. Fixing it
  needs a rewrite and a force-push; decide whether it is worth it.
* **The restart handlers are skipped inside a Docker container**
  (`virtualization_type == docker`), because molecule's containers have
  no Docker CLI and tags do not stop handlers. A host that is itself a
  container no longer restarts the stack on a config change.
* The three existing "password is set" assertions use `no_log: true`,
  which censors their `fail_msg` too (the user sees "censored"). The
  assert prints no values with `quiet: true`, so `no_log` could go.
* `converge.yml` refreshes the apt cache only (no dnf task from the
  skill asset), because the role supports Debian-family hosts only.
* `.gitignore` is kept sorted rather than copied from the template,
  which is unsorted and fails the `file-contents-sorter` hook.
  `molecule/requirements.txt` is likewise kept in sorted order, unlike
  the skill's `assets/molecule-requirements.txt`.

---

## Session: ansible-sync-role verification pass (2026-09-24)

Re-ran the full 14-step sync, verifying actual state rather than
trusting `CLAUDE.md`'s notes (several were stale). Found that the
2026-06-17 session's code changes below (the `.env` rename,
`remoteip.conf` addition, `phpbb_domains`/`certresolver` changes) had
never actually been committed — they sat in the working tree
uncommitted this whole time, alongside a `TODO.md` entry describing
them. Nothing was lost; this session's commit will finally land all of
it together with today's fixes.

Real bugs found and fixed:

* `molecule/default/tests/test_default.py` tested for
  `/opt/phpbb/.env.secrets`, a path that no longer exists (the role
  renders `.env`) — these two tests would fail on any real molecule
  run.
* The `molecule-notest` tag, applied throughout `tasks/`/`handlers/`
  to skip Docker-dependent operations under molecule, was never
  actually wired to skip anything — no `provisioner.options.skip-tags`
  existed anywhere. `molecule test` would have failed outright (no
  Docker daemon in the test containers, no `docker_compose_v2`
  possible). Added the missing `skip-tags: molecule-notest` to
  `molecule.yml`. **Not verified against a real molecule run** — no
  Docker available in this session's sandbox.
* `meta/main.yml` still had a `platforms:` key (every other role in
  this fleet has had it removed) and listed Debian bookworm, which is
  now EOL. Removed the key, folded the OS list into `description:`,
  dropped bookworm.
* No `LICENSE` file existed despite `meta/main.yml` claiming MIT and
  the README badge linking to one. Added.
* No `meta/argument_specs.yml` or role-root `requirements.yml`
  existed — both open since the 2026-06-08 session. Added both; the
  missing `requirements.yml` was also the root cause of a real
  `ansible-lint` `syntax-check[unknown-module]` failure on
  `docker_compose_v2`.
* `DESIGN.md`/`CLAUDE.md` described a separate `.env.secrets`
  (`env.secrets.j2`) and `tasks/network.yml` that don't exist in the
  actual (uncommitted) code — updated docs to match, since the
  simpler `.env`/preflight-folded-network-check approach is arguably
  better than what was originally planned.
* `CLAUDE.md`'s consumer example used a nonexistent
  `phpbb_acme_email` variable — fixed to `phpbb_apache_server_admin`.
* Added a `remoteip.conf` existence/mode test — a real rendered file
  (mode 0644) with zero prior test coverage.

## Session: multi-domain Traefik labels (2026-06-17)

DNS cutover prep for `forum.cross-fire.org` → `phpbb3.cross-fire.org`
surfaced two issues with the Docker-label routing path:

* `phpbb_domain` (string) couldn't express the two hostnames that need
  to share one container during the cutover window.
* `phpbb_traefik_certresolver` defaulted to `letsencrypt`, but no
  resolver by that name exists in `ansible-role-traefik`'s
  `traefik_acme_resolvers` (only `cloudflare` is populated on this
  host) — the Docker-labeled router was referencing a resolver that
  doesn't exist.

Changes this session:
* **Breaking:** `phpbb_domain` → `phpbb_domains` (list). Renders as an
  OR'd `Host()` rule, matching the join idiom already used in
  `ansible-role-traefik`'s `dynamic/sites.yml.j2`.
* **Breaking:** `phpbb_traefik_certresolver` default changed from
  `letsencrypt` to `""`. The `tls.certresolver` label is now only
  emitted when set, so the router falls back to
  `ansible-role-traefik`'s default TLS store — the pattern that
  role's DESIGN.md documents for co-located Docker-labeled containers.
* Updated `tasks/preflight.yml`, `README.md`, `DESIGN.md`, `CLAUDE.md`,
  and `molecule/default/group_vars/all.yml` to match.

Consumer-side: `host_vars/phpbb3.cross-fire.org/phpbb3-servers.yml`
updated to `phpbb_domains: [phpbb3.cross-fire.org, forum.cross-fire.org]`.

---

## Session: ansible-sync-role pass + traefik link (2026-06-10)

All 14 sync steps clean against `roles/git_repository/ansible-role-docker_phpbb`.
No changes required — role already conforms to current standards.

Additional change this session:
* Added hyperlinks to `ansible-role-traefik` GitHub repo
  (`https://github.com/basictheprogram/ansible-role-traefik`) in
  `README.md` and `DESIGN.md`.

---

## Session: ansible-sync-role pass (2026-06-08)

All 14 sync steps clean against correct role path. No changes required
beyond the trailing newline fix in `tasks/preflight.yml`.

---

## Session: initial scaffold + DESIGN.md (2026-06-08)

### Completed this session

* Synced config files from `_template/`: `.ansible-lint`, `.gitignore`,
  `.pre-commit-config.yaml`, `.yamllint`, `ruff.toml`
* Generated `CLAUDE.md` with role-specific placeholders filled
* Created `meta/main.yml` — namespace `realtime`, min Ansible 2.20,
  Ubuntu (jammy/noble/resolute) and Debian (bookworm/trixie) platforms
* Created `defaults/main.yml` — full public interface for MySQL + phpBB
* Created `vars/main.yml` — empty fallback (no internal constants yet)
* Created `templates/compose.yml.j2` — MySQL + phpBB services, named
  volumes, external Traefik network, journald logging, healthchecks,
  Traefik labels
* Created `templates/env.secrets.j2` — `.env.secrets` from vault vars
* Created `tasks/preflight.yml` — Ansible version, required vars,
  Docker socket, Traefik network existence
* Created `tasks/install.yml` — compose dir, compose.yml, .env.secrets
* Created `tasks/service.yml` — `docker_compose_v2` bring-up
* Created `tasks/verify.yml` — healthcheck polling for both containers
* Created `tasks/main.yml` — orchestration
* Created `handlers/main.yml` — restart phpbb, restart mysql
* Created `README.md`
* Created `molecule/default/` scaffold — platform matrix, testinfra
  verifier, self-contained group_vars fixtures, test suite
* Created `DESIGN.md` — architecture decisions, public interface schema,
  volume layout, task flow, consumer side notes, open questions

---

### Open items

* [ ] Add `.github/workflows/ci.yml` — GitHub Actions CI matching the
  traefik role's pattern. Still open as of 2026-09-24.
* [x] Verify network assertion module — resolved: `community.docker.docker_network_info`
  does not exist; using `ansible.builtin.command: docker network inspect` instead,
  matching the pattern in `ansible-role-traefik`.
* [x] `remoteip.conf` Traefik IP — resolved: role renders `templates/remoteip.conf.j2`
  and bind-mounts it over the image's hard-coded copy. `phpbb_trusted_proxy_ip`
  defaults to `172.16.0.0/12` (full Docker private address space).
* [x] Pin `phpbb_image` — default is now `basictheprogram/crossfire-phpbb3:3.3.15`.
  Override `phpbb_image` in `host_vars` to test a different tag.
* [ ] Run `pre-commit run --all-files` and fix any lint violations.
  `ansible-lint`/`ruff` both pass clean as of 2026-09-24; `pre-commit`
  itself (gitleaks, hadolint, etc.) still not run in this environment.
* [ ] Run `molecule converge && molecule verify` against at least one
  platform and fix failures. Still never actually run — the
  `molecule-notest` skip-tags fix above (2026-09-24) makes this
  plausible for the first time, but it's unverified.
* [x] Add `meta/argument_specs.yml` — done 2026-09-24.

---

### Future work

* [ ] **Backup and restore from existing Docker Compose deployment.**
  The live named volumes (`phpbb_files`, `phpbb_images`, `phpbb_store`,
  `phpbb_ext`, `phpbb_config`, `phpbb-mysql-data`) contain production
  data. Design a migration runbook or role tasks for:
  1. Exporting volumes from the existing Docker Compose host
  2. Importing into the Ansible-managed deployment
  This should be a separate session and commit once the role is proven
  on a fresh deployment.

* [x] **`remoteip.conf` Traefik IP** — resolved via volume-mount approach.
  See open items above.

* [ ] **phpBB image repo unblock.** Source repo is
  https://github.com/crossfire-projects/docker-phpbb (currently private).
  PHP upstream Docker images upgraded to Debian Trixie and the build is
  broken. Fix the Trixie compatibility issues, then make the repo public
  and cut a new release with a semver tag.

* [ ] **Molecule scenario: preflight failure cases** — bad/empty
  required vars, missing Docker network.

* [ ] **Molecule scenario: deeper compose verification** — parse
  rendered `compose.yml` as YAML and assert structure rather than
  string-matching content.
