First release of this maintained fork of [amakvana/SwitchEmuModDownloader](https://github.com/amakvana/SwitchEmuModDownloader). The original is no longer maintained and its mod sources stopped working.

### Changes since upstream 1.5.1
- Official mods are read from the community mirror `yuzu-mirror/yuzu-mod-archive`.
- TheBoy181 mods are downloaded as a single repo zip (no GitHub API, so no rate-limit crash) and cached next to the exe.
- Mods are downloaded first and then installed per game version. Mods that don't match your game version are skipped and reported with the version they need.
- Existing mods are never overwritten.
- Errors are written to `SwitchEmuModDownloader.log` next to the exe.
- LexouilleTM source and the upstream update check were removed.

### Download
`SwitchEmuModDownloader-v1.6.1-win-x64.exe`: Windows x64, self-contained single file (no .NET install needed).

If there is a `user` folder next to the exe it is treated as a portable emulator folder; run it from a folder without `user` to use your normal emulator data.
