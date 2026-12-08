# Releasing

`dist/Toastie.exe` is **not** committed: it is ~100 MB, and GitHub rejects any
git file over 100 MB. It ships as a release asset, which is what
`releases/latest/download/Toastie.exe` (the download button on the site)
resolves to.

1. Bump the version in `src/launcher.js` and add a `CHANGELOG.md` entry.
2. `npm run embed && npm run build:exe`
3. Smoke it without the game: `./dist/Toastie.exe --version` and
   `./dist/Toastie.exe --dry-run` (lists the mods it would load).
4. Tag `v<version>`, publish a release, attach `dist/Toastie.exe` as
   `Toastie.exe`, exactly that name, and `dist/Toastie.zip` as `Toastie.zip`.
   The setup program downloads the zip (about 40 MB instead of 100 MB) and
   unpacks it; the exe stays for anyone downloading it directly. Both are
   built by the same step.
5. Paste the SHA-256 into the release notes:
   `Get-FileHash dist\Toastie.exe -Algorithm SHA256`.
