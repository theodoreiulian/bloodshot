# This fork

[theodoreiulian/bloodshot](https://github.com/theodoreiulian/bloodshot) is a personal fork of
[anomalyco/bloodshot](https://github.com/anomalyco/bloodshot). It adapts Bloodshot to its owner's
machine and workflow, and holds their own films and tools. When upstream publishes a release, we
normally merge it and adapt our changes to the new version.

## Branches and remotes

| Name | What it is | Rule |
|---|---|---|
| `main` | This fork's main branch: upstream plus our work | Start work here and merge it back here |
| `dev` | A copy of upstream's default branch | Never commit to it |
| `origin` | This fork | Push here |
| `upstream` | `anomalyco/bloodshot` | Fetch only |

Upstream has no `main` or `master`; its default branch is `dev`. Base new branches and worktrees
on `main`, because `dev` doesn't contain our work.

In a fresh clone, add the upstream remote and point `gh` at the fork. Otherwise `gh` can open pull
requests against upstream, which doesn't accept them:

```sh
git remote add upstream https://github.com/anomalyco/bloodshot.git
gh repo set-default theodoreiulian/bloodshot
```

## Making changes

- **Prefer new files to edits.** A new film, tool or doc page rarely conflicts with a release.
- **Keep edits to upstream files small.** Don't reformat, rename or move upstream code without a
  functional reason.
- **Record edits to upstream files** in [Our changes](#our-changes), with the reason. That table is
  the checklist for the next sync.
- **Films** go in `src/examples/studies/` unless another group fits. The launcher and the `leaf`
  batch already know that group, so adding a film there edits no upstream file.
- **Exports** go in `target/`, which is gitignored. Copy finished ones out of the checkout, because
  `target/` is build output.
- **The fork is public.** Don't commit private footage, client files, credentials or home folder paths.

## Syncing a release

Check regularly for new `vX.Y.Z` releases from `anomalyco/bloodshot` (especially before starting
larger work or after a week or two away):

```sh
gh release view --repo anomalyco/bloodshot --json tagName,publishedAt
```

Sync when a newer release is out. Merge the release tag; take `upstream/dev` only
when we need a fix that hasn't been released yet. Merge instead of rebasing, so published history
stays intact.

> `./scripts/bloodshot sync` is unrelated. It replaces the Blood packages in `pkg/`. And
> `bloodshot update` installs upstream's standalone CLI, without our changes.

1. **Fetch the release and read its notes.** Replace `vX.Y.Z` with the tag from the second command.

   ```sh
   git fetch upstream --tags
   gh release view --repo anomalyco/bloodshot
   git merge-base --is-ancestor vX.Y.Z main && echo "already merged"
   ```

2. **Compare both sides.** Look for files that changed on both, and for upstream features that
   replace one of ours.

   ```sh
   base=$(git merge-base main vX.Y.Z)
   git diff --stat "$base" main   # ours
   git diff --stat "$base" vX.Y.Z       # theirs
   ```

3. **Merge on a separate branch.**

   ```sh
   git switch -c sync/vX.Y.Z main
   git merge --no-ff vX.Y.Z
   ```

4. **Adapt our changes.** Start each conflict from upstream's new version and reapply what our change
   was for. If upstream now covers it, drop ours. Go through every row of
   [Our changes](#our-changes) even if Git reports no conflict: a clean merge can still break a
   change whose surroundings moved. Update the table and any docs that mention the old behavior.

5. **Refresh the toolchain** if `scripts/BLOOD_SHA` changed. `setup` keeps an existing `pkg/`, so
   move the old one aside first:

   ```sh
   mv pkg "target/pkg-before-vX.Y.Z"
   ./scripts/bloodshot setup
   ```

6. **Check it.** `./scripts/bloodshot check` must exit 0. Run `verify` on each of our films, and
   `./scripts/bloodshot pictures` if rendering code changed.

7. **Finish in the checkout that has `main`.**

   ```sh
   git merge --ff-only sync/vX.Y.Z
   git push origin main
   ```

Updating the fork's `dev` is optional, since syncs read `upstream` directly. Pushing it can trigger
upstream's check and release workflows in this fork if Actions are active there.

## Our changes

Edits to files that also exist upstream. New files don't need a row.

| Files | Change | Why |
|---|---|---|
| `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `docs/README.md` | Fork notes and links to this page | Tell people and agents that this is a fork and how it's maintained |
| `src/mac/shaders/pathtrace_medium_tracking.metal.inc` | Mark `hetero_transmittance` `__attribute__((noinline))` | Work around a Metal inliner miscompile on Apple M1 Max / macOS 27 that triggered a phantom first DDA collision in `visibility_skipped` on the TLAS-hull fallback path ([upstream #629](https://github.com/anomalyco/bloodshot/issues/629)) |
