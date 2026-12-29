# How to Generate and Check an SBOM

Copy-and-paste commands for the most common cases, plus a test that shows what package scanners miss in firmware.

Back to [Awesome SBOM Tools](README.md)

**Tested on 29 December 2026** with Syft 1.58.0, Trivy 0.77.0, cdxgen 12.9.3 and sbomqs 2.1.4 on Linux. The commands for embedded build systems come from each project's documentation and were not run for this guide.

## From a directory or container image

```bash
# CycloneDX and SPDX in one run
syft scan dir:./rootfs -o cyclonedx-json=sbom.cdx.json -o spdx-json=sbom.spdx.json

# Trivy, for an unpacked root filesystem
trivy rootfs --format cyclonedx --output sbom.cdx.json ./rootfs
```

For an image, replace `dir:./rootfs` with the image name, such as `alpine:3.20`.

**Watch out:** use `trivy rootfs`, not `trivy fs`, for an unpacked device filesystem. In our test `trivy fs` looked for lockfiles and listed no components, while `trivy rootfs` read the compiled Go binary and found its modules.

## From application source

```bash
npx @cyclonedx/cdxgen -t js -o bom.json .
```

Change `-t js` to match your project type.

## From an embedded build

| Build system | Command |
|---|---|
| Yocto Project | SPDX output is on by default in current releases, through the `create-spdx` class |
| Zephyr | `west spdx -d BUILD_DIR`, with `CONFIG_BUILD_OUTPUT_META` enabled before you build |
| Buildroot | `make show-info \| utils/generate-cyclonedx > sbom.cdx.json` |
| ESP-IDF | `esp-idf-sbom create <project description file>` |

## Check the result

```bash
# Overall quality score
sbomqs score sbom.cdx.json

# Against the German BSI guideline
sbomqs compliance --bsi-v21 sbom.cdx.json
```

Expect a low first score. The untouched Syft output in our test scored 5.0 out of 10. The largest gaps were licenses, supplier and author details, which you usually add yourself.

## What package scanners miss in firmware

We built a small root filesystem holding two programs:

- `gwd`, a Go program that uses `golang.org/x/text` 0.3.6
- `updater`, a stripped C program with zlib 1.3 statically linked

| Component | Really present | Syft | Trivy (`rootfs`) |
|---|---|---|---|
| `golang.org/x/text` 0.3.6 | Yes | Found | Found |
| zlib 1.3 | Yes | **Missed** | **Missed** |

Go embeds a module list in its binaries, so scanners can read it. A statically linked C library leaves no such record. The evidence is still there if you look at the binary itself:

```bash
$ strings rootfs/usr/bin/updater | grep deflate
 deflate 1.3 Copyright 1995-2023 Jean-loup Gailly and Mark Adler
```

This is one small test, not a benchmark, and neither tool claims to identify every statically linked library. The lesson is practical: if you ship C or C++ firmware, take the SBOM from the build system, or add a binary analysis tool. Do not assume a short component list means a small attack surface.

### Repeat the test

```c
/* updater.c */
#include <stdio.h>
#include <zlib.h>
int main(void) {
  unsigned char out[100];
  uLongf n = sizeof out;
  compress(out, &n, (const unsigned char *)"hello", 5);
  printf("%s %lu\n", zlibVersion(), n);
  return 0;
}
```

```bash
mkdir -p rootfs/usr/bin
gcc -static -O2 updater.c -lz -o rootfs/usr/bin/updater
strip rootfs/usr/bin/updater
syft scan dir:./rootfs
```

Your zlib version depends on your system.
