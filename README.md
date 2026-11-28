# TIHO releases

This repository holds the installers and the update feed for TIHO, the interview assistant for macOS, Windows and Linux. The source code is private, and the release workflow publishes every version here.

Download the installer for your system from the [latest release](https://github.com/ishumilin/tiho-releases/releases/latest). Installed apps update themselves from this feed: stable versions by default, pre-releases on the beta channel.

Every installer comes with a Sigstore signature (`.sig`, `.pem`), a build provenance attestation and a CycloneDX software bill of materials. To check where a file was built:

```bash
gh attestation verify <installer> --owner ishumilin
```

Questions and support: tiho@shumil.in
