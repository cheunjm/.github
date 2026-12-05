# .github

## 2.2.0

### Minor Changes

- [#236](https://github.com/arami-works/.github/pull/236) [`0effd1f`](https://github.com/arami-works/.github/commit/0effd1f317c12681290bab46bae167578f232559) Thanks [@cheunjm](https://github.com/cheunjm)! - cd.yml: new `eas_upload` input (default `true`); `false` skips every `eas upload`, so builds reach testers through Firebase only.

## 2.1.2

### Patch Changes

- [#234](https://github.com/arami-works/.github/pull/234) [`227d008`](https://github.com/arami-works/.github/commit/227d008690b7c3a15192e9cb461effc617a62d29) Thanks [@cheunjm](https://github.com/cheunjm)! - cd.yml: a failed EAS upload of the e2e test build only warns, like the release uploads, so an exhausted EAS local-build quota no longer fails the app job.

## 2.1.1

### Patch Changes

- [#230](https://github.com/arami-works/.github/pull/230) [`4e12ea1`](https://github.com/arami-works/.github/commit/4e12ea17e83c52f541ae91d30831d77086febda1) Thanks [@cheunjm](https://github.com/cheunjm)! - aramiworks Figma and Storybook rule: a Flow, its Subflows and their Screens never share a name.

- [#231](https://github.com/arami-works/.github/pull/231) [`b0e8d15`](https://github.com/arami-works/.github/commit/b0e8d152ee2e8a2fe3c85ffb13591b6de7c0e822) Thanks [@cheunjm](https://github.com/cheunjm)! - e2e-maestro.yml: Maestro installs per runner and version under `$RUNNER_TOOL_CACHE`, is reused when already present, and the step fails when the pinned version is not installed, so parallel Android and iOS jobs on one host no longer race the installer in `~/.maestro`.

- [#228](https://github.com/arami-works/.github/pull/228) [`b0bff5d`](https://github.com/arami-works/.github/commit/b0bff5d8059d368afa947d4c633a11f879e56a98) Thanks [@cheunjm](https://github.com/cheunjm)! - e2e-maestro.yml: failed jobs scrub the test account (`E2E_EMAIL`, `E2E_PASSWORD`) from the artifact files before uploading them, since Maestro's debug output records flow variables.

## 2.1.0

### Minor Changes

- [#222](https://github.com/arami-works/.github/pull/222) [`e108edd`](https://github.com/arami-works/.github/commit/e108edd722c58d979ce2fa125d892bdc3f54b0d1) Thanks [@cheunjm](https://github.com/cheunjm)! - aramiworks 0.2.0: stories link the Figma variant they render (or the component set); no Stories frames, and the parity test drops the unique-node check.

### Patch Changes

- [#220](https://github.com/arami-works/.github/pull/220) [`1a37610`](https://github.com/arami-works/.github/commit/1a37610c48ce661b6f53426bdab820a5986d2439) Thanks [@cheunjm](https://github.com/cheunjm)! - The shared workflows call each other at `@v2`, fetch scripts from `v2` by default, and the caller templates use `@v2`.

- [#224](https://github.com/arami-works/.github/pull/224) [`2396f98`](https://github.com/arami-works/.github/commit/2396f9850f759ce93f9ad1ea76fd74d233203f64) Thanks [@cheunjm](https://github.com/cheunjm)! - `agent-rules-sync` names each changeset after the source commit, so a repo that still has an earlier one on main gets a new changeset in the PR.

- [#223](https://github.com/arami-works/.github/pull/223) [`5e89500`](https://github.com/arami-works/.github/commit/5e895000ca9c58de0ee609dd24fe1db980047974) Thanks [@cheunjm](https://github.com/cheunjm)! - `cd.yml`, `ci.yml` and `e2e-maestro.yml` restore setup-node's npm cache only on GitHub-hosted runners: on the Studio, which keeps its own `~/.npm`, the restore cost about 10 minutes per job.

- [#226](https://github.com/arami-works/.github/pull/226) [`65a5087`](https://github.com/arami-works/.github/commit/65a5087419a7205ff9ec8fb7ed66135e7baddade) Thanks [@cheunjm](https://github.com/cheunjm)! - cd.yml: on develop, the pending-migrations check and the backend's history check fail when `supabase migration list` targets a `production` project, so a develop deploy whose `SUPABASE_PROJECT_REF` holds the main database's ref stops before `db push` (`cd_plan.py migrations --forbid-environment`).

- [#227](https://github.com/arami-works/.github/pull/227) [`7d93805`](https://github.com/arami-works/.github/commit/7d93805bd81feacb2a442c42ceddf3adbbee4b3a) Thanks [@cheunjm](https://github.com/cheunjm)! - The Firebase upload runs `npx firebase-tools` with a private npm cache per platform and run, so truncated files in the shared `~/.npm/_npx` can no longer break it. The cache is left out of the `cd-app` artifact.

## 2.0.0

### Major Changes

- [#219](https://github.com/arami-works/.github/pull/219) [`f0bc414`](https://github.com/arami-works/.github/commit/f0bc414165db1bf2a2e7ecf3835b644d3a2cb6ca) Thanks [@cheunjm](https://github.com/cheunjm)! - v2 removes the deprecated workflows and inputs (INF-2151 D14): `auto-label.yml`, `auto-update-branches.yml`, `db-migration-check.yml`, `ci-node.yml`, `ci-matrix.yml`, `changeset-prerelease.yml`, `release-candidate.yml`; `changeset-check.yml`'s `migration_paths` and `scripts_ref` (use `ci.yml`'s `migration_paths`); `openwiki-update.yml`'s `APP_ID`/`APP_PRIVATE_KEY` secrets and the `OPENWIKI_RUNNER` override; the release gate's `tag` input; the `workflow-templates/` (copy `fixtures/callers/` instead). Callers on `@v1` keep working; move to `@v2` by changing the ref.

## 1.8.0

### Minor Changes

- [#213](https://github.com/arami-works/.github/pull/213) [`e1f5c00`](https://github.com/arami-works/.github/commit/e1f5c008aeaf7946ed1087c27fb48dd608e4d0bf) Thanks [@cheunjm](https://github.com/cheunjm)! - Add `agent-rules-sync.yml`: syncs the aramiworks plugin rules into each repo's `AGENTS.md`/`CLAUDE.md` as a marked block, one PR per repo.

- [#212](https://github.com/arami-works/.github/pull/212) [`befdb57`](https://github.com/arami-works/.github/commit/befdb57c333af2a47c022bd379d9c2a194235b20) Thanks [@cheunjm](https://github.com/cheunjm)! - Add the `arami-works` Claude Code plugin marketplace with the `aramiworks` plugin: the `story-figma-sync` skill, the canonical `story-figma-parity.test.ts` and the Figma and Storybook rules.

### Patch Changes

- [#207](https://github.com/arami-works/.github/pull/207) [`34067ca`](https://github.com/arami-works/.github/commit/34067cac16f05b8c65aaad25d0323d5db64c7033) Thanks [@cheunjm](https://github.com/cheunjm)! - Rename the app-updates repo to foundation in the secrets manifest.

- [#209](https://github.com/arami-works/.github/pull/209) [`2bd9102`](https://github.com/arami-works/.github/commit/2bd9102e4c3dc8699e22cac4984e37c141a40ade) Thanks [@cheunjm](https://github.com/cheunjm)! - Manifest: aramiclaw deploy secrets for cd.yml (Supabase, App Store Connect, Apple team, Play).

## 1.7.0

### Minor Changes

- [#203](https://github.com/arami-works/.github/pull/203) [`cae6bc0`](https://github.com/arami-works/.github/commit/cae6bc046d883158dfcc79b7817bb5326331f257) Thanks [@cheunjm](https://github.com/cheunjm)! - `cd.yml`: `plan` runs the develop checks the release button's `cut` job ran and fails when nothing is ticked; production with no `tag` deploys the newest stable `vX.Y.Z`; `e2e_platforms` defaults to `platforms`; the checklist shows platforms; the `develop-status` and `e2e-status` jobs are gone. The release gate accepts `develop.yml` and proves deploys from the target jobs, still accepting the old proof.

- [#202](https://github.com/arami-works/.github/pull/202) [`cd6ae37`](https://github.com/arami-works/.github/commit/cd6ae3776af325e9048cf65f595e6c6d39385783) Thanks [@cheunjm](https://github.com/cheunjm)! - `ci.yml` takes `migration_paths`: on pull requests a `migrations` step writes the risk report to the job summary and fails the gate on an unmarked contract change or a contract migration without a minor changeset.

- [#204](https://github.com/arami-works/.github/pull/204) [`20e66a2`](https://github.com/arami-works/.github/commit/20e66a2617e72728c94e40c26908f65ea54a7841) Thanks [@cheunjm](https://github.com/cheunjm)! - `decision-dispatch.yml` also dispatches merged `feat/` and `fix/` branches without the label; `notify-merge.yml` skips wiki and Version PR merges; `openwiki-update.yml` skips when nothing but the wiki, changesets, the changelog or Version merges landed since its last update; the Version PR job is named `bump`.

### Patch Changes

- [#200](https://github.com/arami-works/.github/pull/200) [`c94f2b0`](https://github.com/arami-works/.github/commit/c94f2b07859ae79553e54c7ffe3d374125b88a27) Thanks [@cheunjm](https://github.com/cheunjm)! - Manage pipeline secrets for the new arami-works/app-updates repo.

- [#205](https://github.com/arami-works/.github/pull/205) [`42fc62c`](https://github.com/arami-works/.github/commit/42fc62ce41fa4d1b9bd0552d6820d66ea19403fc) Thanks [@cheunjm](https://github.com/cheunjm)! - Caller templates follow starlog: `PR`, `Main`, `Develop` and `Production`, with every button box off by default and no `tag` input; docs updated.

## 1.6.0

### Minor Changes

- [#198](https://github.com/arami-works/.github/pull/198) [`4006147`](https://github.com/arami-works/.github/commit/4006147c3b36dc0758f166132ed454f428cd30c9) Thanks [@cheunjm](https://github.com/cheunjm)! - The production gate no longer requires `ci / gate` on the tag commit: the release button runs CI before it deploys, and the tag must match a develop deploy. Caller templates move CI into the Pull request workflow and the release button (renamed Release develop), so app repos run no CI on pushes to main.

## 1.5.9

### Patch Changes

- [#194](https://github.com/arami-works/.github/pull/194) [`e7b19de`](https://github.com/arami-works/.github/commit/e7b19de5163acaa4a93d4c939331ae5d61cc89e6) Thanks [@cheunjm](https://github.com/cheunjm)! - Run the EAS upload after Firebase and store submit, and make its failure a warning, so an EAS quota error no longer blocks distribution.

- [#196](https://github.com/arami-works/.github/pull/196) [`56ce6f0`](https://github.com/arami-works/.github/commit/56ce6f0c969257f38f81689152b23d6042228bb0) Thanks [@cheunjm](https://github.com/cheunjm)! - cd: the `<env>-internal` APK is no longer uploaded to EAS (it goes to Firebase and this run's e2e only), so a release uses one EAS upload instead of two.

## 1.5.8

### Patch Changes

- [#192](https://github.com/arami-works/.github/pull/192) [`66fff76`](https://github.com/arami-works/.github/commit/66fff766afd8f9783c399649209bfffc50346aaf) Thanks [@cheunjm](https://github.com/cheunjm)! - cd: the installable Android profile is `<env>-internal` (legacy `<env>-apk` still works when no `-internal` profile exists); it must build an APK.

## 1.5.7

### Patch Changes

- [#191](https://github.com/arami-works/.github/pull/191) [`ef60977`](https://github.com/arami-works/.github/commit/ef60977a184232baddd08598a49ee39479e8fefe) Thanks [@cheunjm](https://github.com/cheunjm)! - cd: Firebase App Distribution always gets an Android APK; a store AAB release also builds `<env>-apk`, and the AAB only goes to the store.

- [#189](https://github.com/arami-works/.github/pull/189) [`ae14bb7`](https://github.com/arami-works/.github/commit/ae14bb7e293ea9ef94137537fc89278824303615) Thanks [@cheunjm](https://github.com/cheunjm)! - `sync-secrets.py` and `apply-rulesets.py` take each repo's GitHub owner from the manifest (default `arami-works`, personal repos `cheunjm`) instead of one `--owner`, and the manifest uses the renamed `aramiclaw` and `design`.

## 1.5.6

### Patch Changes

- [#186](https://github.com/arami-works/.github/pull/186) [`bb73b91`](https://github.com/arami-works/.github/commit/bb73b9145c00af303e0d3e677ac313f1c393618d) Thanks [@cheunjm](https://github.com/cheunjm)! - cd retries `eas upload` and the Firebase distribute twice after a failure, so a network blip no longer throws away a finished native build.

## 1.5.5

### Patch Changes

- [#184](https://github.com/arami-works/.github/pull/184) [`6d4ddb8`](https://github.com/arami-works/.github/commit/6d4ddb8d9827b963ba514fde4a7a629a3b305c7a) Thanks [@cheunjm](https://github.com/cheunjm)! - e2e reads an installed APK's application id with `aapt2`, since `apkanalyzer` fails to parse some Expo manifests.

## 1.5.4

### Patch Changes

- [#181](https://github.com/arami-works/.github/pull/181) [`362f194`](https://github.com/arami-works/.github/commit/362f1947c6e9338c886db974fed491ab3549c205) Thanks [@cheunjm](https://github.com/cheunjm)! - The production gate ignores `openwiki/` changes between the develop-tested commit and the release tag, so a wiki merge after a release press no longer blocks production.

- [#183](https://github.com/arami-works/.github/pull/183) [`90ccd7b`](https://github.com/arami-works/.github/commit/90ccd7b858092eab9e9f273cdd82e8b222efe5ff) Thanks [@cheunjm](https://github.com/cheunjm)! - Point every reusable workflow, action and script at arami-works/.github after the org move, and default the secret and ruleset scripts to the arami-works owner.

## 1.5.3

### Patch Changes

- [#179](https://github.com/cheunjm/.github/pull/179) [`0793304`](https://github.com/cheunjm/.github/commit/0793304e666d6eea97638ead2a2cc41856ac1798) Thanks [@cheunjm](https://github.com/cheunjm)! - OpenWiki merges no longer carry `[skip ci]`, so `ci / gate` runs on the merge and the release button works right after a wiki merge.

## 1.5.2

### Patch Changes

- [#178](https://github.com/cheunjm/.github/pull/178) [`886d0e6`](https://github.com/cheunjm/.github/commit/886d0e621f3b0b57083788ae3eaab5c4c86ae61a) Thanks [@cheunjm](https://github.com/cheunjm)! - Reuse the Android APK built by this run as the e2e build instead of building e2e-<env> again.

- [#175](https://github.com/cheunjm/.github/pull/175) [`50b53e4`](https://github.com/cheunjm/.github/commit/50b53e49e3911c250d343ae3a3ec1d7ccc08cff0) Thanks [@cheunjm](https://github.com/cheunjm)! - Pass the Maestro test account and installed app id to flows as MAESTRO_E2E_EMAIL, MAESTRO_E2E_PASSWORD and MAESTRO_APP_ID.

## 1.5.1

### Patch Changes

- [#173](https://github.com/cheunjm/.github/pull/173) [`0805eb6`](https://github.com/cheunjm/.github/commit/0805eb6c176e02f0263fdab3c1b70eac32408c55) Thanks [@cheunjm](https://github.com/cheunjm)! - changeset-version.yml drops pending changesets when every one is empty (e.g. the OpenWiki bot's openwiki-docs.md), so the release run publishes instead of stopping at "All changesets are empty".

## 1.5.0

### Minor Changes

- [#167](https://github.com/cheunjm/.github/pull/167) [`1c3dd0b`](https://github.com/cheunjm/.github/commit/1c3dd0b351c65af875cfdf7c04702ca8dbcfd869) Thanks [@cheunjm](https://github.com/cheunjm)! - cd.yml runs the D46 master release gate in plan and posts one Slack release summary from a notify job.

- [#167](https://github.com/cheunjm/.github/pull/167) [`1c3dd0b`](https://github.com/cheunjm/.github/commit/1c3dd0b351c65af875cfdf7c04702ca8dbcfd869) Thanks [@cheunjm](https://github.com/cheunjm)! - cd.yml gains working_directory, and this repo self-tests it with dry runs against an Expo fixture; the release and production button callers ship as templates in fixtures/callers.

- [#167](https://github.com/cheunjm/.github/pull/167) [`1c3dd0b`](https://github.com/cheunjm/.github/commit/1c3dd0b351c65af875cfdf7c04702ca8dbcfd869) Thanks [@cheunjm](https://github.com/cheunjm)! - Add the shared `cd.yml` deploy workflow (backend, app, web, Storybook and e2e checkboxes for the develop and master buttons) with its `scripts/cd_plan.py` and `scripts/cd_app.py` helpers.

- [#166](https://github.com/cheunjm/.github/pull/166) [`b09f437`](https://github.com/cheunjm/.github/commit/b09f437751306606e8ee33e5768d2bd2e4c6ed75) Thanks [@cheunjm](https://github.com/cheunjm)! - The release button no longer cuts rc tags or GitHub prereleases, and the production gate checks the newest commit deployed to develop instead of the latest rc.

### Patch Changes

- [#171](https://github.com/cheunjm/.github/pull/171) [`8c0a15d`](https://github.com/cheunjm/.github/commit/8c0a15d2d89fa0fa9b3192bad04dd1f3a433bc6b) Thanks [@cheunjm](https://github.com/cheunjm)! - The release gate now proves develop deploys from the release-button run jobs (develop-status, e2e-status) instead of commit statuses, so a forged status cannot unlock production.

## 1.4.0

### Minor Changes

- [#161](https://github.com/cheunjm/.github/pull/161) [`6586952`](https://github.com/cheunjm/.github/commit/65869528b170695e04b413701a5df533bf582f2d) Thanks [@cheunjm](https://github.com/cheunjm)! - Add migration contract guard (`block_destructive`, `migration_paths`) and the `app-json` version sync for the Version PR.

### Patch Changes

- [#163](https://github.com/cheunjm/.github/pull/163) [`4650516`](https://github.com/cheunjm/.github/commit/46505165e508f2980c79c9d4508853edc4348d54) Thanks [@cheunjm](https://github.com/cheunjm)! - `openwiki-update.yml`: when the OpenWiki planner exits without a plan (a model flake), the run retries once from a clean `openwiki/` instead of failing.

## 1.3.0

### Minor Changes

- [#160](https://github.com/cheunjm/.github/pull/160) [`9efb021`](https://github.com/cheunjm/.github/commit/9efb02108853cb48b20a5d7ccf3bbc0f0cd39ec8) Thanks [@cheunjm](https://github.com/cheunjm)! - `e2e-maestro.yml` takes a Studio slot on macOS and gains `app-artifact` (install a same-run build), `include-tags`, `environment` and the `E2E_TEST_ACCOUNTS` secret.

- [#158](https://github.com/cheunjm/.github/pull/158) [`88ab46a`](https://github.com/cheunjm/.github/commit/88ab46a583b12d5a41a2de0c34794a8222053e46) Thanks [@cheunjm](https://github.com/cheunjm)! - Add the `studio-lock` and `release-gate` composite actions for the CD stage.

### Patch Changes

- [#162](https://github.com/cheunjm/.github/pull/162) [`ba76471`](https://github.com/cheunjm/.github/commit/ba7647108c57ca7953fb5ef42e4d0de084d61187) Thanks [@cheunjm](https://github.com/cheunjm)! - `openwiki-update.yml`: the publish job bases the docs PR on the latest default branch instead of the triggering commit, so a queued run no longer opens a PR that conflicts with the docs the previous run merged.

## 1.2.1

### Patch Changes

- [#155](https://github.com/cheunjm/.github/pull/155) [`b445710`](https://github.com/cheunjm/.github/commit/b445710e5efd3f33fa496f7de937a9a1fb18015f) Thanks [@cheunjm](https://github.com/cheunjm)! - `openwiki-update.yml`: a failed generation no longer pushes its partial output over the open docs PR, and the merge waits for GitHub to compute mergeability before trying.

## 1.2.0

### Minor Changes

- [#151](https://github.com/cheunjm/.github/pull/151) [`a29d417`](https://github.com/cheunjm/.github/commit/a29d41742df0fcfd507bb4168636ea570b76b451) Thanks [@cheunjm](https://github.com/cheunjm)! - e2e-maestro: run Android on the Mac Studio (macOS arm64 emulator with a saved quick-boot snapshot) and default `android-runner` to `mac-studio-android` and `ios-runner` to `mac-studio-ios`.

## 1.1.2

### Patch Changes

- [#148](https://github.com/cheunjm/.github/pull/148) [`9d3726b`](https://github.com/cheunjm/.github/commit/9d3726bd819649a64d7dd3a0f3aef46613aaeff8) Thanks [@cheunjm](https://github.com/cheunjm)! - `openwiki-update.yml`: init PRs also carry the empty changeset, so `changeset / check` passes on them.

## 1.1.1

### Patch Changes

- [#146](https://github.com/cheunjm/.github/pull/146) [`4f7fe4e`](https://github.com/cheunjm/.github/commit/4f7fe4e8922a20987bc0cb92196693f8dbaab7a1) Thanks [@cheunjm](https://github.com/cheunjm)! - `openwiki-update.yml`: a repo whose `CLAUDE.md` is a symlink to `AGENTS.md` no longer fails with duplicated OpenWiki markers; only the link target is updated.

## 1.1.0

### Minor Changes

- [#143](https://github.com/cheunjm/.github/pull/143) [`142f6d9`](https://github.com/cheunjm/.github/commit/142f6d91d5b1440b38d8d8b457acc480e36e2b90) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(workflows): [INF-1983] ci.yml is one job (`ci / gate` is the only check); the per-slot layout moves to ci-matrix.yml; caller workflows are named Checks and Release notes

- [#142](https://github.com/cheunjm/.github/pull/142) [`57a2806`](https://github.com/cheunjm/.github/commit/57a2806fc41c9c2d08f725a78f70c0aba920d947) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(workflows): [INF-1983] ci.yml runs its slots in one job by default (`layout: single`, about 2 billed minutes per run; `matrix` keeps a check per slot) and ignores `openwiki/**`; openwiki-update opens wiki PRs with the arami-bot App and an empty changeset so they pass rulesets

### Patch Changes

- [#136](https://github.com/cheunjm/.github/pull/136) [`0447dfc`](https://github.com/cheunjm/.github/commit/0447dfc4769d0bf3484f057a5809b52a4739706c) Thanks [@cheunjm](https://github.com/cheunjm)! - fix(workflows): [INF-1983] major-tag.yml looks up the major tag exactly (git/ref) and resolves the release commit, so the first v1 is created; add a workflow_dispatch to point a major tag at an existing release

- [#138](https://github.com/cheunjm/.github/pull/138) [`4880ae6`](https://github.com/cheunjm/.github/commit/4880ae6f49276d6eae818d84a59a29a6ad0994f8) Thanks [@cheunjm](https://github.com/cheunjm)! - fix(workflows): [INF-1983] push major and prerelease tags with git instead of the refs API, which answers 403 for the App on commits that carry workflow files

## 1.0.0

### Major Changes

- [#115](https://github.com/cheunjm/.github/pull/115) [`1905423`](https://github.com/cheunjm/.github/commit/1905423e75b28432190ecb7511a751fafe8a2409) Thanks [@cheunjm](https://github.com/cheunjm)! - chore(ci): [INF-1924] remove the reusable agent-review.yml (Review / openclaw); callers must drop their agent-review job

- [#122](https://github.com/cheunjm/.github/pull/122) [`f4d59ed`](https://github.com/cheunjm/.github/commit/f4d59ed18db0fd09ad53a77b951376b626b0a9dc) Thanks [@cheunjm](https://github.com/cheunjm)! - chore(ci): [INF-1983] remove the reusable ci-autofix.yml; callers must drop their ci-autofix workflow

### Minor Changes

- [#89](https://github.com/cheunjm/.github/pull/89) [`3de9ea3`](https://github.com/cheunjm/.github/commit/3de9ea3e6a77e44d58b8b077f60787629a5f1338) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(ci): add reusable OpenWiki update workflow and caller template

- [#90](https://github.com/cheunjm/.github/pull/90) [`dbb7cb6`](https://github.com/cheunjm/.github/commit/dbb7cb6314f8e85f068d60a83e0d83c3d649fe1d) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(ci): [INF-1775] add reusable changeset-check, changeset-version and changeset-prerelease workflows

- [#92](https://github.com/cheunjm/.github/pull/92) [`3f874fd`](https://github.com/cheunjm/.github/commit/3f874fd684ff9fc0ef975f9597337e2de7b718b1) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(ci): [INF-1782] openclaw is the only agent engine in agent-review and ci-autofix; runner now defaults to mac-studio and the PR-body markers are renamed to agent-review-summary

- [#113](https://github.com/cheunjm/.github/pull/113) [`aa5f39b`](https://github.com/cheunjm/.github/commit/aa5f39b535fdce8c3d9128d24a68eae487726d21) Thanks [@cheunjm](https://github.com/cheunjm)! - Add the reusable `e2e-maestro.yml` workflow: Maestro e2e on Android, iOS (Mac Studio) and web, with the device booted by the workflow and the app's setup, build and test passed in as commands.

- [#124](https://github.com/cheunjm/.github/pull/124) [`cdc1a5e`](https://github.com/cheunjm/.github/commit/cdc1a5e6b95d4993e3bde7b7aa4fd9a0022bb692) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(ci): [INF-1982] add an opt-in trusted-publishing input to changeset-version for npm OIDC publishing without a token

- [#135](https://github.com/cheunjm/.github/pull/135) [`e018f70`](https://github.com/cheunjm/.github/commit/e018f7072dbd06407a8538a609607232ff6f6857) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(workflows): [INF-1983] openwiki-update defaults to the mac-studio-openwiki runner label and the Studio LiteLLM (:4001, gpt-6.1-sol, Responses API), so callers pass nothing

- [#130](https://github.com/cheunjm/.github/pull/130) [`8052264`](https://github.com/cheunjm/.github/commit/8052264ddbee0981b5beb4e01d17729157995ab8) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(workflows): [INF-1983] add release-candidate.yml, the button that cuts vX.Y.Z-next.N or vX.Y.Z-rc.N, deploys develop through the tag and, in package repos, publishes the prerelease under the matching npm dist-tag

- [#129](https://github.com/cheunjm/.github/pull/129) [`fb56c0d`](https://github.com/cheunjm/.github/commit/fb56c0d1c6443823b6b957198f8aecf625744d2b) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(workflows): [INF-1983] add a `tag` input to changeset-version.yml that creates vX.Y.Z tags when the Version PR merges, and move the floating v<MAJOR> tag on each release

- [#133](https://github.com/cheunjm/.github/pull/133) [`325d36b`](https://github.com/cheunjm/.github/commit/325d36bf64a81a8a746cd11a91b36fe156c32166) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(scripts): [INF-1983] add scripts/apply-rulesets.py, which applies the default-branch ruleset (ci / gate, changeset / check, extras; admin bypass) from the manifest

- [#132](https://github.com/cheunjm/.github/pull/132) [`447383b`](https://github.com/cheunjm/.github/commit/447383ba0d63bc12c85eae775f61669230384dad) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(scripts): [INF-1983] add secrets.manifest.toml and scripts/sync-secrets.py, which push pipeline secrets from 1Password to every repo over stdin

- [#126](https://github.com/cheunjm/.github/pull/126) [`4c8c463`](https://github.com/cheunjm/.github/commit/4c8c463a6ffbd543a2e2bffebe05f3cb0cabb648) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(workflows): [INF-1983] add the shared stack-agnostic ci.yml (presets node, python, shell; one gate) and run it on fixtures in this repo's own CI (self.yml)

### Patch Changes

- [#94](https://github.com/cheunjm/.github/pull/94) [`de237b1`](https://github.com/cheunjm/.github/commit/de237b1618450171d2a06f67c8a7ac075c01cd38) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(ci): [INF-1775] run the changeset workflows on the calling repo's CI_RUNNER (Mac Studio) when set

- [#91](https://github.com/cheunjm/.github/pull/91) [`91f6132`](https://github.com/cheunjm/.github/commit/91f613222c0b5d8a8a3822ecfdb5de17dbcfce20) Thanks [@cheunjm](https://github.com/cheunjm)! - fix(ci): [INF-1775] keep the ephemeral changesets install out of the Version Packages commit

- [#93](https://github.com/cheunjm/.github/pull/93) [`47a9bc2`](https://github.com/cheunjm/.github/commit/47a9bc2bf351e08aae664ff1f8d28f1f163a7742) Thanks [@cheunjm](https://github.com/cheunjm)! - docs(ci): [INF-1793] point the changeset-check error message at the cheunjm/.github docs instead of a file name

- [#95](https://github.com/cheunjm/.github/pull/95) [`5739822`](https://github.com/cheunjm/.github/commit/5739822935ccf2d37466b48cd9fc17b2d42f4c96) Thanks [@cheunjm](https://github.com/cheunjm)! - feat(ci): [INF-1795] add install-tooling input to changeset-version for repos that already install changesets

- [#96](https://github.com/cheunjm/.github/pull/96) [`fbcdc00`](https://github.com/cheunjm/.github/commit/fbcdc00c7fd5ad097ddea5fcb5e621400c723e35) Thanks [@cheunjm](https://github.com/cheunjm)! - chore(ci): [INF-1807] add changesets with the shared check and version workflows

- [#98](https://github.com/cheunjm/.github/pull/98) [`d9ab190`](https://github.com/cheunjm/.github/commit/d9ab190bea4753bae0d56a0494881fda1f5b6baf) Thanks [@cheunjm](https://github.com/cheunjm)! - chore(ci): [INF-1815] pin changesets/action to a commit SHA in changeset-version

- [#127](https://github.com/cheunjm/.github/pull/127) [`bac2a0f`](https://github.com/cheunjm/.github/commit/bac2a0f43f08e9ec7221c1158b56f59959f9a92d) Thanks [@cheunjm](https://github.com/cheunjm)! - chore(workflows): [INF-1983] mark ci-node.yml deprecated in favour of ci.yml with preset: node (removed in v2)

- [#121](https://github.com/cheunjm/.github/pull/121) [`954b057`](https://github.com/cheunjm/.github/commit/954b0579f05bde237d82747486009819b4830614) Thanks [@cheunjm](https://github.com/cheunjm)! - The e2e-maestro install steps no longer append a PATH line to a self-hosted runner's ~/.zshrc and ~/.bash_profile on every run.

- [#13](https://github.com/cheunjm/.github/pull/13) [`f32c5c1`](https://github.com/cheunjm/.github/commit/f32c5c159910bab244c392d05eb9d4273781be36) Thanks [@cheunjm](https://github.com/cheunjm)! - chore: migrate org references from cheunjm to aramiworks

- [#16](https://github.com/cheunjm/.github/pull/16) [`630ac5f`](https://github.com/cheunjm/.github/commit/630ac5f18ec8ff91ec590043df80456851adab6b) Thanks [@cheunjm](https://github.com/cheunjm)! - chore: rename org from Arami-Works to aramiworks

- [#18](https://github.com/cheunjm/.github/pull/18) [`205ac47`](https://github.com/cheunjm/.github/commit/205ac478e0732603f7963737aacb0e1cf2cf441e) Thanks [@cheunjm](https://github.com/cheunjm)! - chore(ci): remove claude-code-review workflow (replaced by Greptile)
