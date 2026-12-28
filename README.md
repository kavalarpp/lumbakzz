# Build patched lumbak automatically with GitHub Actions

This bundle adds a workflow that applies the custom patch to upstream lumbak and builds
`lumbak_<version>-patched.<run>_x64-setup.exe` on a Windows runner.

Files:
- `.github/workflows/patched-build.yml` - the workflow
- `.github/lumbak-all.patch` - all custom changes (base: Joansitoh/lumbak @ f6fa09b)

## 1. Fork and enable Actions

1. Fork https://github.com/Joansitoh/lumbak on GitHub (keep the fork's `main` untouched).
2. Open the fork's **Actions** tab. If GitHub asks, click **"I understand my workflows, go ahead and enable them"**.
3. Optional, for the Release step: **Settings -> Actions -> General -> Workflow permissions ->
   Read and write permissions -> Save**. The setup file is uploaded as a run artifact even without this;
   with it, a GitHub Release is also created.

## 2. Put the files on a branch named `patched`

The workflow only runs on a branch called `patched` (or when started by hand), so the fork's
original `Build` workflow on `main` is never triggered.

### With Git Bash (recommended)

```bash
git clone https://github.com/<YOUR-GITHUB-USER>/lumbak.git
cd lumbak
git checkout -b patched
unzip /path/to/lumbak-github-actions.zip     # extracts .github/... and README.md into this folder
git add .github README.md
git commit -m "Build patched lumbak with GitHub Actions"
git push -u origin patched
```

Pushing starts the workflow automatically.

### Or entirely in the GitHub web UI

1. In your fork, open the branch dropdown (`main`) -> **View all branches** -> **New a branch**,
   name it `patched` (source: `main`), create it.
2. **Add file -> Create new file**, type the name `.github/lumbak-all.patch`, paste the contents
   of `lumbak-all.patch`, click **Commit changes** (to the `patched` branch).
3. **Add file -> Create new file**, type the name `.github/workflows/patched-build.yml`, paste
   the contents of `patched-build.yml`, click **Commit changes** (to the `patched` branch).
   The workflow starts with this second commit.

## 3. Download the setup file

Open the fork's **Actions** tab -> **Build patched lumbak** -> newest run:

- **Artifacts** section: download `lumbak-patched-<run>` (contains the setup `.exe` and `SHA256SUMS.txt`).
- If Release publishing is enabled: the fork's **Releases** page has tag `patched-v<version>-<run>`.
- If the `test` job fails, the artifact of the `build` job is still there; only the Release waits for tests.

On Windows, run `lumbak_<version>-patched.<run>_x64-setup.exe`. It is unsigned like upstream builds,
so SmartScreen may show a warning: **More info -> Run anyway**. The program installs itself for your user.

## Rebuild later

Actions tab -> **Build patched lumbak** -> **Run workflow** (branch `patched`).
To change the patch, edit `.github/lumbak-all.patch` and commit to `patched` again.

## Notes

- The workflow pins upstream lumbak to commit `f6fa09b7dd60b8aabd251a78ffca4a97be5d53b2`, the commit the
  patch was tested against, so it stays reproducible even when upstream changes.
- Do not merge `patched` into `main`; on `main` the fork's original `Build` workflow would publish
  unpatched builds.
