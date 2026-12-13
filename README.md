# romillydev

Local-first software that runs in your browser, IDE, or your own Cloudflare account with zero file uploads.

Most tools for sensitive PDFs, CAD drawings, clinical cohorts, and SQL migrations either ask you to upload files to a remote server or charge $50-$500/mo for work your own machine can finish locally. Every browser and IDE tool here can be checked directly: open Chrome DevTools Network (or inspect the compiled bytecode) and verify that `0 B` leaves your machine.

## Projects

- **Rust/WASM and ONNX:** Binary PDF/UA-1 structural tagging and Matterhorn 1.1 checking (`TagWeir`)
- **Browser workbenches:** Pixel-rasterized PDF redaction (`InkScrub PDF`), DXF/STL/SVG/Gerber DFM inspection (`KerfWeir`), HIPAA Safe Harbor + HL7 FHIR R4 + `k`-anonymity (`CohortWeir`)
- **MV3 browser extensions:** Pre-paint `document_start` screen-share blur (`ClearVeil`), ad-free Figma pixel overlay and Tailwind/WCAG token extraction (`TokenSpec`)
- **Offline JetBrains IDE linters (Kotlin):** Zero-downtime SQL DDL lock-hazard linting (`LockLint SQL`), CI/CD supply-chain and runner FinOps linting (`ActionWeir`)
- **Self-hosted edge infrastructure:** Single-file MIT Cloudflare Worker + D1 + R2 license and release proxy (`LicenRelay`)

## Licensing

- Infrastructure and CLI tools: `MIT`
- Full browser workbenches, extensions, and IDE linters: `AGPL-3.0-or-later`, with a commercial dual-license available for proprietary embedding or non-AGPL redistribution (`licenses@romilly.dev`)

## Contact and updates

- General, support, and security: `hello@romilly.dev`
- Commercial licensing: `licenses@romilly.dev`
- X: [@romillydev](https://x.com/romillydev)
- Wave 1 rollout: releasing two local-first open-source repos per week alongside anonymized engineering and compliance data write-ups.
