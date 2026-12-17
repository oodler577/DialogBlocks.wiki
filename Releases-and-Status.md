# Releases and status

**Last reviewed: December 17, 2026.** Download from [GitHub Releases](https://github.com/oodler577/DialogBlocks/releases). Distinguish historical reproduction, maintenance candidate and planned modernization.

| Line | Status and provenance |
| --- | --- |
| Original 5.21 | Reviewed archive tag and branch preserved. Original installer and supplied archives retained separately under their historical terms. |
| 5.21 Linux | [Historical GTK2 x86-64 CI prerelease](https://github.com/oodler577/DialogBlocks/releases/tag/v5.21-linux-ci-4), commit `43c65da`; tested C++ and XRC generation without a registration key. |
| 5.21 Windows | [Historical Windows x86 Unicode CI prerelease](https://github.com/oodler577/DialogBlocks/releases/tag/ci-windows-5.21-1), commit `13cdf4a`; tested key-free generation, install and removal. |
| 5.22-rc3 | [Maintenance branch commit 447a41d](https://github.com/oodler577/DialogBlocks/commit/447a41d189de852a85d9672b0f5a6e447b338dd5). MIT scope, third-party notices and updated installer/help notices; [recorded successful Windows/Linux CI](https://github.com/oodler577/DialogBlocks/actions/runs/49085609654). Separate fresh install and original 5.21 upgrade notice checks succeeded under Wine. |
| 5.22-rc4 | [Candidate tag](https://github.com/oodler577/DialogBlocks/tree/v5.22-rc4), commit [`aadb77f`](https://github.com/oodler577/DialogBlocks/commit/aadb77f18fbcf0e8c431b46c1fe606975a8dd008). Updated About/Welcome resources and confirmed MIT authorization on `main`. [Tagged candidate CI](https://github.com/oodler577/DialogBlocks/actions/runs/50014929827) and [parallel maintenance CI](https://github.com/oodler577/DialogBlocks/actions/runs/50014929613) passed Windows and Linux builds and reference generation checks. The tagged draft-release job succeeded and checked SHA-256 sums for the three packages. Publication remains on hold pending confirmation of component-specific redistribution permissions outside the documented DialogBlocks-owned MIT grant. This is not a published download release. |
| Modern wxWidgets 3.x designer, wxPerl generation | Planned, pending compatibility and platform gates. |

The original 5.21 Windows setup delivered in the handoff is 8,096,106 bytes; SHA-256 `ea333f50a6fe0a0409b2d5198abe9e63548dfdb446ab0f8689379fcb327205b7`. It is distinct from either 5.21 CI rebuild. The original source archive checksums are listed in the [source README](https://github.com/oodler577/DialogBlocks/blob/main/README.md).

## Release checklist

Each published package should name its exact build commit, platform, architecture, toolkit, test run, assets and SHA-256. Expect source and notice files, Windows x86 ZIP and installer, and Linux x86-64 GTK2 tarball for the maintenance line. Check the release's actual contents. A GitHub Actions artifact may expire and is not a GitHub Release.

The historical 5.21 assets remain separately labeled. Do not substitute a candidate for a stable release or promise modern OS / toolkit support based on a historical build.
