# Awesome SBOM Tools

SBOM tools create, check, combine and monitor software bills of materials: machine-readable lists of the components inside a piece of software. This list groups them by the job you need done, and has a section for embedded and firmware builds, which most SBOM lists skip.

> **Who maintains this:** Isaac ([@webbedgem](https://github.com/webbedgem)), who works in marketing at [Finite State](https://finitestate.io), a vendor of commercial product security software. Finite State sells a product in this space, so its links are marked † and held to the same [inclusion rules](CONTRIBUTING.md) as everyone else's. Competitors are listed. Corrections and additions are welcome by pull request.

**In this repo:** [How to generate and check an SBOM, with tested commands](quickstart.md)

## Contents

- [Which SBOM tool do I need?](#which-sbom-tool-do-i-need)
- [Open source SBOM generators](#open-source-sbom-generators)
- [SBOM tools for embedded systems and firmware](#sbom-tools-for-embedded-systems-and-firmware)
- [Check SBOM quality](#check-sbom-quality)
- [Edit, merge, convert and compare](#edit-merge-convert-and-compare)
- [Match SBOMs to vulnerabilities](#match-sboms-to-vulnerabilities)
- [Store and manage SBOMs](#store-and-manage-sboms)
- [VEX tools](#vex-tools)
- [Commercial SBOM platforms](#commercial-sbom-platforms)
- [SBOM rules by regulation](#sbom-rules-by-regulation)
- [Formats and guidance](#formats-and-guidance)
- [FAQ](#faq)

## Which SBOM tool do I need?

| Your situation | Start with |
|---|---|
| Container image or filesystem | Syft or Trivy |
| Application source in many languages | cdxgen |
| One ecosystem, best accuracy | That ecosystem's CycloneDX plugin (Maven, Go, Python) |
| Yocto, Zephyr, Buildroot or ESP-IDF build | The build system's own SBOM output |
| Only a firmware image, no source | A binary analysis tool, such as EMBA |
| A supplier sent you an SBOM | sbomqs to check it, then Grype or OSV-Scanner to match vulnerabilities |
| Hundreds of SBOMs to watch over time | Dependency-Track |

**Rule of thumb:** generate as close to the build as you can. A build-time SBOM records what was compiled. A scan of the finished artifact records what the scanner could recognize. Comparing the two is a good way to find gaps.

## Open source SBOM generators

- [Syft](https://github.com/anchore/syft) - CLI and Go library that builds SBOMs from container images and filesystems.
- [Trivy](https://github.com/aquasecurity/trivy) - Security scanner for images, filesystems and repositories that can also output CycloneDX and SPDX.
- [cdxgen](https://github.com/CycloneDX/cdxgen) - Creates, validates and signs CycloneDX BOMs across many languages, with SPDX 3.0.1 export.
- [SBOM Tool](https://github.com/microsoft/sbom-tool) - Microsoft's generator for SPDX 2.2 and 3.0, built for large build pipelines.
- [OSV-SCALIBR](https://github.com/google/osv-scalibr) - Google's extensible library for inventorying installed packages and generating SBOMs.
- [OSS Review Toolkit](https://github.com/oss-review-toolkit/ort) - Policy automation for open source dependencies, with CycloneDX and SPDX reports.
- [bom](https://github.com/kubernetes-sigs/bom) - SPDX utility written for the Kubernetes release process.
- [CycloneDX Maven Plugin](https://github.com/CycloneDX/cyclonedx-maven-plugin) - Aggregates direct and transitive Maven dependencies into one SBOM.
- [CycloneDX for Go](https://github.com/CycloneDX/cyclonedx-gomod) - Builds CycloneDX SBOMs from Go modules.
- [CycloneDX for Python](https://github.com/CycloneDX/cyclonedx-python) - Builds CycloneDX SBOMs from Python environments and manifests.
- [ScanCode Toolkit](https://github.com/aboutcode-org/scancode-toolkit) - Detects licenses, copyrights and packages by scanning code, including vendored code with no manifest.
- [AIsbom](https://github.com/Lab700xOrg/aisbom) - Inspects machine learning model files for malware and license risk, with SBOM output.
- [Dependency Radar](https://github.com/phil-on1407/dependency-radar) - Desktop app, CLI and editor extension that scans project lockfiles for vulnerable copies and exports a CycloneDX 1.6 inventory.
- [Tern](https://github.com/tern-tools/tern) - Layer-by-layer container inspection with SBOM output. *(no commits in 2+ years)*

## SBOM tools for embedded systems and firmware

Package-manager scanners often miss components in C and C++ firmware, because there is no lockfile to read. These tools work from the build system or the image instead.

- [OpenEmbedded create-spdx](https://github.com/openembedded/openembedded-core/blob/master/meta/classes/create-spdx.bbclass) - Built-in Yocto Project class that writes SPDX for each recipe and image.
- [meta-cyclonedx](https://github.com/iris-GmbH/meta-cyclonedx) - Yocto layer that generates a CycloneDX SBOM from the target root filesystem, plus a VEX file.
- [Zephyr west spdx](https://github.com/zephyrproject-rtos/zephyr/blob/main/doc/develop/west/zephyr-cmds.rst) - West command that produces SPDX documents for a Zephyr build.
- [Buildroot generate-cyclonedx](https://github.com/buildroot/buildroot/blob/master/utils/generate-cyclonedx) - Script shipped with Buildroot that converts package data to CycloneDX.
- [esp-idf-sbom](https://github.com/espressif/esp-idf-sbom) - SPDX and CycloneDX SBOMs for ESP-IDF applications.
- [EMBA](https://github.com/e-m-b-a/emba) - Firmware analyzer with a dedicated SBOM profile for images you have no source for.
- [CVE Binary Tool](https://github.com/ossf/cve-bin-tool) - Finds known open source components inside compiled binaries and reports their CVEs.
- [blint](https://github.com/owasp-dep-scan/blint) - Checks security properties of executables and can generate an SBOM from them.
- [mithril](https://github.com/nmatt0/mithril) - Static scanner for firmware and unpacked file systems that reports secrets, components and CVEs.
- [BomLens](https://github.com/sktelecom/bomlens) - Generates an SBOM, open source notice and risk report, with a firmware guide.

## Check SBOM quality

- [sbomqs](https://github.com/interlynk-io/sbomqs) - Scores SBOMs and checks them against NTIA, BSI TR-03183-2, FSCT and other profiles.
- [NTIA Conformance Checker](https://github.com/spdx/ntia-conformance-checker) - Checks SPDX documents against NTIA, CISA and BSI minimum elements.
- [SPDX Python Tools](https://github.com/spdx/tools-python) - Library and CLI to parse, validate and convert SPDX documents.
- [sbom-scorecard](https://github.com/eBay/sbom-scorecard) - Early tool for grading how useful an SBOM is. *(no commits in 2+ years)*

## Edit, merge, convert and compare

- [CycloneDX CLI](https://github.com/CycloneDX/cyclonedx-cli) - Convert, merge, diff and validate CycloneDX files.
- [sbomasm](https://github.com/interlynk-io/sbomasm) - Assemble several SBOMs into one and edit their metadata.
- [bomctl](https://github.com/bomctl/bomctl) - Format-agnostic operations across sets of related SBOMs.
- [protobom](https://github.com/protobom/protobom) - Go library that reads and writes several SBOM formats through one neutral model.
- [SBOMDiff](https://github.com/anthonyharrison/sbomdiff) - Reports component, version and license changes between two SBOMs.
- [Parlay](https://github.com/snyk/parlay) - Adds license, health and vulnerability data to an existing SBOM.

## Match SBOMs to vulnerabilities

- [Grype](https://github.com/anchore/grype) - Vulnerability scanner that accepts SBOMs as well as images.
- [OSV-Scanner](https://github.com/google/osv-scanner) - Matches dependencies and SBOMs against the OSV database.
- [dep-scan](https://github.com/owasp-dep-scan/dep-scan) - Finds known vulnerabilities in SBOMs, source, images and binaries, and shows which ones your code reaches.
- [Bomber](https://github.com/devops-kung-fu/bomber) - Scans SBOMs you received from vendors.
- [VulnScout](https://github.com/savoirfairelinux/vulnscout) - Reviews SBOMs and vulnerabilities, aimed at embedded Linux projects.

## Store and manage SBOMs

- [Dependency-Track](https://github.com/DependencyTrack/dependency-track) - OWASP platform that ingests SBOMs and re-checks components as new vulnerabilities appear.
- [GUAC](https://github.com/guacsec/guac) - Loads SBOMs, attestations and vulnerability data into one graph you can query.
- [Trustify](https://github.com/guacsec/trustify) - Searchable store for SBOMs, advisories and VEX.
- [sbomify](https://github.com/sbomify/sbomify) - SBOM and compliance document hub, self-hosted or cloud.
- [SW360](https://github.com/eclipse-sw360/sw360) - Eclipse component catalogue with license and vulnerability tracking.

## VEX tools

VEX (Vulnerability Exploitability eXchange) states whether a vulnerability in a component affects the product that contains it.

- [vexctl](https://github.com/openvex/vexctl) - Create, apply and attest OpenVEX documents.
- [OpenVEX specification](https://github.com/openvex/spec) - A minimal, embeddable VEX format.
- [CSAF](https://github.com/oasis-tcs/csaf) - OASIS standard for security advisories, including a VEX profile.
- [Secvisogram](https://github.com/secvisogram/secvisogram) - Web editor for CSAF advisories.

## Commercial SBOM platforms

Listed alphabetically. Inclusion is not an endorsement. Confirm current features and pricing with each vendor.

| Platform | Best known for |
|---|---|
| [Anchore](https://anchore.com) | Container-focused SBOM management from the team behind Syft and Grype |
| [Black Duck](https://www.blackduck.com) | Software composition analysis with source and binary scanning |
| [Cybeats](https://www.cybeats.com) | SBOM management and sharing |
| [Cybellum](https://cybellum.com) | Product security for device and vehicle manufacturers |
| [Finite State](https://finitestate.io/use-cases/sbom-vex-lifecycle-management) † | SBOM and VEX management for connected products, built from source, binaries and firmware |
| [FOSSA](https://fossa.com) | License compliance, SCA and SBOM management |
| [Interlynk](https://www.interlynk.io) | SBOM management from the maintainers of sbomqs |
| [Snyk](https://snyk.io) | Developer-focused SCA with SBOM export |
| [Sonatype](https://www.sonatype.com) | SCA, repository management and SBOM management |

## SBOM rules by regulation

| Rule | What it asks for | Read more |
|---|---|---|
| EU Cyber Resilience Act | A machine-readable SBOM covering at least top-level dependencies, from 11 December 2027 | [Annex I, Part II](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) · [CRA SBOM guide](https://finitestate.io/blog/eu-cra-sbom-technical-documentation-guide) † |
| FDA section 524B | An SBOM in premarket submissions for cyber devices | [FDA cybersecurity page](https://www.fda.gov/medical-devices/medical-device-cybersecurity) |
| BSI TR-03183-2 (Germany) | Detailed fields and depth beyond the CRA minimum | [BSI guideline](https://www.bsi.bund.de/dok/TR-03183-en) |

## Formats and guidance

- [CycloneDX specification](https://github.com/CycloneDX/specification) - OWASP bill of materials standard, also published by Ecma International.
- [SPDX specification](https://github.com/spdx/spdx-spec) - Linux Foundation standard for system and software package data.
- [CycloneDX BOM examples](https://github.com/CycloneDX/bom-examples) - Sample documents to test parsers against.
- [NTIA minimum elements (PDF)](https://www.ntia.doc.gov/files/ntia/publications/sbom_minimum_elements_report.pdf) - The 2021 US baseline. Newer minimum elements exist, and sbomqs can check both.
- [BSI TR-03183](https://www.bsi.bund.de/dok/TR-03183-en) - German guideline whose Part 2 sets detailed SBOM requirements in the context of the CRA.
- [OpenChain Telco SBOM Guide](https://github.com/OpenChain-Project/Telco-WG/blob/main/OpenChain-Telco-SBOM-Guide_EN.md) - Industry profile for exchanging SBOMs with suppliers.
- [SBOM tools compared](https://github.com/rezmoss/awesome-security-pipeline/blob/main/comparisons/sbom-tools.md) - Tested comparison of Syft, Trivy, cdxgen and Microsoft SBOM Tool.
- [Awesome SBOM](https://github.com/awesomeSBOM/awesome-sbom) - Broader list with articles, talks and podcasts.

## FAQ

**What is the best free SBOM tool?**
It depends on the input. For container images, start with Syft or Trivy. For application source, start with cdxgen. For embedded builds, use the SBOM output of your build system.

**CycloneDX or SPDX?**
Both are widely supported. CycloneDX grew out of security use cases and SPDX out of license compliance, and the two now overlap heavily. Ask whoever will receive the SBOM, because converting between them can lose detail.

**Are there free SBOM tools?**
Yes. Everything outside the commercial section is open source. Syft, Trivy and cdxgen are the usual starting points, and Dependency-Track covers ongoing monitoring.

**Can I make an SBOM without source code?**
Yes, by analyzing the binary or firmware image. Treat the result as evidence to review: stripped, statically linked or modified components are harder to identify.

## More lists

- [Awesome CRA Compliance Tools](https://github.com/webbedgem/awesome-cra-compliance-tools) - Tools, checklist and templates for the EU Cyber Resilience Act.
- [Awesome Firmware Security and Analysis Tools](https://github.com/webbedgem/awesome-firmware-security-tools) - Unpack, analyze, emulate and harden firmware.
- [Awesome Reachability Analysis Tools](https://github.com/webbedgem/awesome-reachability-analysis-tools) - Work out which vulnerabilities your code can hit.

## Contributing

Read the [contribution rules](CONTRIBUTING.md), then open a pull request.

## License

Released under [CC0 1.0](LICENSE). GitHub links and project activity last checked on 29 December 2026.
