# Windows preview review

Record each result as passed, failed, untested or inapplicable with evidence. Block release on a failed gate.

- Identify the approved source branch and exact commit in the source repository. Record a successful CI run for that commit, compiler diagnostics, test totals and the independent review. Check dependency audit, static analysis and credential scans upstream. This distribution repository has no application code, runtime dependencies or database to build, scan or migrate.
- Record target Office version and bitness, Windows toolchain and signing identity. Build from the approved source with windows-native/Build-Installer.ps1. Verify the VSTO deployment and application manifests. Record installer Authenticode separately. Never imply that manifest signing signs the installer.
- Check that the four-part version agrees across the updater, assemblies, installer, manifests and word-native-preview-vX.Y.Z.W tag. Generate SHA-256 locally. Verify the checksum file names the exact installer.
- Test upgrade, Word launch and reopen, ribbon, sidebar, selected text, whole document, cancellation and a disposable document. Record limitations, reviewer findings, maintainer approval and rollback candidate before publishing.
- Publish a fresh prerelease only on explicit authorization. Never overwrite prior tags or assets. Download or verify the published asset digest against the original hash. Record the source SHA, smoke evidence, exclusions and recovery path in release notes.
- For recovery stop rollout, save documents and close Word. Uninstall the affected preview and reinstall the previous verified setup. Reopen Word and verify the add-in and reference library. Escalate any signing, hash or compatibility failure before resuming distribution.

Existing gaps include machine-specific proofing dictionaries and availability of Office build tools on hosted runners. Record these per release. A skipped host build requires local evidence.
