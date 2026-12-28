### Karan Singh

Independent researcher focused on computational data forensics, pipeline auditing, and reproducibility across archival astrophysics, public healthcare data, bioinformatics, and AI security.

Most of this work starts from primary catalog exports, raw astrometry/photometry files, or public releases and checks whether upstream calibration bugs, selection cuts, or pipeline edge cases alter published results.

#### Selected Repositories

| Domain | Repository | Summary |
|---|---|---|
| Minor Planet Center / TNOs | [mpc-itf-global-forensics](https://github.com/krn17/mpc-itf-global-forensics) | Audit of the 8.94M-line MPC Isolated Tracklet File (875 observatory codes), MPC 309 column-spillover recovery, clock-bug diagnostics, and rescued multi-opposition TNOs ([DOI](https://doi.org/10.5281/zenodo.25496743)) |
| Gaia DR4 | [gaia-dr4-bh-gating-gams-audit](https://github.com/krn17/gaia-dr4-bh-gating-gams-audit) | Raw-CCD, photometric, and multi-archive vetting of Gaia DR4 astrometric black-hole candidates, involuntary gating bias, and live GAMS v0.0 ([DOI](https://doi.org/10.5281/zenodo.25489461)) |
| Euclid DR1 x Gaia DR4 | [euclid-dr1-gaia-dr4-lens-inversion](https://github.com/krn17/euclid-dr1-gaia-dr4-lens-inversion) | All-footprint Euclid DR1 x Gaia DR4 quasar lens and twin-quasar search: four uncataloged twin quasars and Euclid deflector imaging of [HLC2023] 01115672 ([DOI](https://doi.org/10.5281/zenodo.25486820)) |
| LIGO O4 | [igwn-o4bc-multiphysics-bbh-audit](https://github.com/krn17/igwn-o4bc-multiphysics-bbh-audit) | Disjoint 112.7h LIGO O4b+O4c eccentric/precessing IMBH blind search, 2,760 veto-in-loop volume-time injections, and S240813d audit ([DOI](https://doi.org/10.5281/zenodo.25513585)) |
| Public Healthcare Data | [tmsis-hygiene-linter](https://github.com/krn17/tmsis-hygiene-linter) | Zero-dependency Python hygiene linter (MIT, zero-PII) for six structural integrity traps across federal Medicaid T-MSIS and HHS-OIG LEIE datasets ([DOI](https://doi.org/10.5281/zenodo.25667209)) |
| Bioinformatics / Genomics | [marine-giant-viruses-and-fungal-recoding-audit](https://github.com/krn17/marine-giant-viruses-and-fungal-recoding-audit) | 3D PDB100-confirmed marine/estuary giant viruses (ESMFold + Foldseek), flank-masked ESM-2 650M fungal mitochondrial code shifts, and 2,695-genome PRJNA1367877 QC audit ([DOI](https://doi.org/10.5281/zenodo.25515701)) |
| AI Security Benchmark | [minefieldbench](https://github.com/krn17/minefieldbench) | MinefieldBench v9: 100 blind Harbor trials measuring scoped agentic reliability under active deception ([site](https://security.domainfa.com/minefieldbench)) |
| Defensive Middleware | [labyrinth-sdk](https://github.com/krn17/labyrinth-sdk) | Pure-stdlib stateless O(1)-RAM active cyber deception middleware (HMAC escalation cursors, epoch-rotated decoy schemas, Tier-3 PoW) |
| Vesuvius Challenge | [rectosnap](https://github.com/krn17/rectosnap) | Pure-CPU air-gap-barrier dynamic programming recto label snapper with umbilicus polarity checks for Herculaneum scroll `tifxyz` meshes |

#### Additional Archival & Public-Data Audits

- [horizon5-2026dt64-and-dec22-itf-drop](https://github.com/krn17/horizon5-2026dt64-and-dec22-itf-drop): Gaia-DR3-calibrated 4-opposition (9.94 yr) DECam precovery of 2026 DT64 (`MPC 0000CRXa`) and Dec 2026 Euclid 273 / Subaru T09 ITF analysis ([DOI](https://doi.org/10.5281/zenodo.25533004))
- [euclid-dr1-deep-survey-faint-lenses](https://github.com/krn17/euclid-dr1-deep-survey-faint-lenses): Euclid DR1 Deep Survey faint strong-lens candidate search, 48-control calibration benchmark, and 29-object rejection ledger ([DOI](https://doi.org/10.5281/zenodo.25537232))
- [horizon1-mpc309-tno-goldmine](https://github.com/krn17/horizon1-mpc309-tno-goldmine): 3-opposition TNO rescues (`2025 NK560`, `2015 KY418`) from MPC 309 recovery and MPC 608 ITF audit ([DOI](https://doi.org/10.5281/zenodo.25513030))

#### Upstream Contributions

- **[kareemelbadry/gaiamock](https://github.com/kareemelbadry/gaiamock)**: merged clipping-loop fix ([#21](https://github.com/kareemelbadry/gaiamock/pull/21)) and open DR4 astrometry/likelihood PRs ([#22](https://github.com/kareemelbadry/gaiamock/pull/22), [#23](https://github.com/kareemelbadry/gaiamock/pull/23), [#24](https://github.com/kareemelbadry/gaiamock/pull/24))
- **[astrolabsoftware/fink-filters](https://github.com/astrolabsoftware/fink-filters)**: merged Rubin Gaia DR3 parallax veto fix ([#441](https://github.com/astrolabsoftware/fink-filters/pull/441)) and open finite-`dt` secant flux-rate fix ([#443](https://github.com/astrolabsoftware/fink-filters/pull/443))
- **[ScrollPrize/vc-delta3d](https://github.com/ScrollPrize/vc-delta3d)**: open ARM64 NEON NCF1 decoder optimization and Zarr v3 / bounds fixes ([#26](https://github.com/ScrollPrize/vc-delta3d/pull/26), [#27](https://github.com/ScrollPrize/vc-delta3d/pull/27))
- **[PyAutoLabs/euclid_strong_lens_modeling_pipeline](https://github.com/PyAutoLabs/euclid_strong_lens_modeling_pipeline)**: open VIS HDU loader fix ([#155](https://github.com/PyAutoLabs/euclid_strong_lens_modeling_pipeline/pull/155))
- **[macrogrants/skydex](https://github.com/macrogrants/skydex)**: 10 findings (13 merged PRs) covering archival astrophysics and astrometry verification

#### Links

- Website: [sun.day](https://sun.day)
- ORCID: [0009-0001-9422-5934](https://orcid.org/0009-0001-9422-5934)
- Security Research: [security.domainfa.com](https://security.domainfa.com)
- MinefieldBench v9: [security.domainfa.com/minefieldbench](https://security.domainfa.com/minefieldbench)
