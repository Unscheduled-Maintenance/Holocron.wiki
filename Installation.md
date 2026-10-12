Holocron is a single static binary for Windows, macOS and Linux (amd64 and
arm64). It needs no C toolchain and no runtime dependencies.

## From a release

1. Download the archive for your platform from the
   [releases page](https://github.com/Unscheduled-Maintenance/Holocron/releases/latest):
   `holocron_<version>_<os>_<arch>.zip` on Windows, `.tar.gz` elsewhere.
2. Optionally check it against `checksums.txt` from the same release (SHA-256):

   ```bash
   sha256sum --check --ignore-missing checksums.txt   # Linux
   shasum -a 256 --check --ignore-missing checksums.txt   # macOS
   ```

   ```powershell
   (Get-FileHash .\holocron_<version>_windows_amd64.zip).Hash   # compare with checksums.txt
   ```

3. Extract `holocron` (or `holocron.exe`) and put it in a folder on your
   `PATH`.

Each archive also contains the README, the licence and the `docs` folder.

## With Go

Go 1.27.2 or later:

```bash
go install github.com/Unscheduled-Maintenance/Holocron/cmd/holocron@latest
```

The binary lands in `$(go env GOPATH)/bin`, which needs to be on your `PATH`.

## From source

```bash
git clone https://github.com/Unscheduled-Maintenance/Holocron
cd Holocron
go build ./cmd/holocron
```

## Check it works

```bash
holocron version
holocron doctor
```

`version` prints the release and the archive schema version it uses. `doctor`
checks the configuration, the archive and the tools Holocron can use (see
[Troubleshooting](Troubleshooting)).

There is nothing else to set up: the archive is created the first time you use
it, in the [default location](Configuration#storage-locations) for your
platform.

## Upgrading

Replace the binary with the new one. The first time a newer Holocron opens an
older archive it takes an automatic backup
(`holocron-pre-migration-v<N>-<time>.db` in the backups folder) and then
upgrades the schema. With [sync](Sync), upgrade every computer: if a newer
release changes the sync folder format, an older Holocron stops syncing and
asks to be upgraded.

## Uninstalling

Delete the binary. Your archive, configuration and backups are left alone;
`holocron config path` shows where they are, so you can keep or remove them.
If the computer syncs, run `holocron sync off` first so it forgets the sync
key held in its keychain.

Next: [Getting started](Getting-Started).
