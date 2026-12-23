# Riftworks

Riftworks is a liminal and weirdcore voxel sandbox, colony simulation and automation RPG.

## Download

Official alpha and stable builds are available on the [Releases page](https://github.com/MxGanz/Riftworks-Releases/releases). Extract the Windows client or dedicated server archive into its own directory. Keep the adjacent `content/` and `mods/` folders with the executable.

## Report an issue

[Search existing issues](https://github.com/MxGanz/Riftworks-Releases/issues) before reporting a bug. Include the release version, realm, reproduction steps, relevant screenshots and error logs. For world generation or streaming issues, include the seed and render settings if available. Avoid uploading private information or unredacted credentials.

## Modding

The official [content pack and texture sheet guide](docs/MODDING.md) explains editable assets and local mods. The guide corresponds to the published a1.10.3 release. Keep block IDs and item keys stable across versions of a mod.

## Asset delivery

The `assets/sha256/` directory contains approved public runtime presentation assets. Each filename is its SHA-256 digest. A compatible server can reference an immutable Git commit through jsDelivr; clients verify the downloaded bytes against the manifest before use. The assets are intended for rendering within Riftworks.

The game is proprietary. See [LICENSE](LICENSE) for the rights notice. The source repository is maintained privately.
