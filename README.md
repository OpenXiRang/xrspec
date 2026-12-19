<div align="center">

<h1>xrspec</h1>

<a href="#versioning"><img alt="spec" src="https://img.shields.io/badge/spec-v2.0.0-4C6A92?style=flat-square"></a>
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Cross-generation hardware IP manifest, polyglot ABI, multi-target PDK/FPGA pricing, and formal contract specification for OpenXiRang (`v2.0`).</sub>

</div>

<hr>

<h3>Documents</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Document</small></th><th align="center" valign="middle"><small>Scope</small></th></tr>
<tr><td align="center" valign="middle"><small><a href="ip.md"><code>ip.md</code></a></small></td><td align="center" valign="middle"><small>Dual-mode manifests (`universal`/`waist`), 11-lang polyglot config, `dev_deps`, CSS closure, and assembly</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="contract.md"><code>contract.md</code></a></small></td><td align="center" valign="middle"><small>Three-sublayer `xrabi` waist (`ChanABI`, `BusABI`, `SocketABI`) and formal `SchedOrdABI`/`XR-NOC-001` invariants</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="tech.md"><code>tech.md</code></a></small></td><td align="center" valign="middle"><small>Target-decoupled physical sockets (`TechABI`) and leave-one-out upper-bound pricing (`PriceABI`)</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="regmap.md"><code>regmap.md</code></a></small></td><td align="center" valign="middle"><small>SystemRDL 2.0 semantics, RDL↔RTL reset readback, and ShouMuSDK single-source projection</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="plugins.md"><code>plugins.md</code></a></small></td><td align="center" valign="middle"><small>Plugin discovery, eleven first-class extension points, and 14 immutable lifecycle hooks</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="maturity.md"><code>maturity.md</code></a></small></td><td align="center" valign="middle"><small>Five-tier maturity progression, formal/mutation criteria, and ECOS catalog mapping</small></td></tr>
</table>
</div>

<hr>

<h3>Eleven Normative Boundaries (`B1`–`B11`)</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Boundary</small></th><th align="center" valign="middle"><small>Name</small></th><th align="center" valign="middle"><small>Core Guarantee</small></th></tr>
<tr><td align="center" valign="middle"><small><code>B1</code></small></td><td align="center" valign="middle"><small><code>TechABI</code></small></td><td align="center" valign="middle"><small>Six physical sockets + synthesizable-analog leafs (`DelayLine`/`RingOsc`/`PowerStage`), `AnalogAbi` rails, and 6-view parity (`XR-TECH-001..003`)</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B2</code></small></td><td align="center" valign="middle"><small><code>PolyglotABI</code></small></td><td align="center" valign="middle"><small>Eleven first-class HCL/HDL languages, multi-driver mixed packages, native ABI headers, and `pyslang` receipts</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B3</code></small></td><td align="center" valign="middle"><small><code>ChanABI</code></small></td><td align="center" valign="middle"><small>Three-tier channel subtyping (`ZeroWaitChan ⊂ ElasticChan ⊂ CreditChan`) preserving zero-wait area efficiency</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B4</code></small></td><td align="center" valign="middle"><small><code>BusABI</code></small></td><td align="center" valign="middle"><small>Eight-plane lattice (`StreamIf ⊂ RegIf ⊂ MemIf ⊂ CohIf ∥ D2D/Event/Sys/Pad`) and `XR-DIP-001` (`dev_deps`)</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B5</code></small></td><td align="center" valign="middle"><small><code>FabricABI</code></small></td><td align="center" valign="middle"><small>`FabricSpec`, Diplomacy negotiation, and `XR-NOC-001` strict message-class VC stratification</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B6</code></small></td><td align="center" valign="middle"><small><code>SocketABI</code></small></td><td align="center" valign="middle"><small>Tiered `CoreSocket` (`M`/`A`/`S`), `Accel/Device/Subsys/DieSocket`, and `tile -> die -> package` containment</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B7</code></small></td><td align="center" valign="middle"><small><code>VerifyWorldABI</code></small></td><td align="center" valign="middle"><small>`RvfiIf`, Assume-Guarantee BMC + mandatory mutation kills, and single-source ShouMuSDK (`C`/`Rust`/`Zig`)</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B8</code></small></td><td align="center" valign="middle"><small><code>PriceABI</code></small></td><td align="center" valign="middle"><small>Process-agnostic `cost_basis` paired with per-target `price/&lt;target&gt;.yaml` and leave-one-out falsification</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B9</code></small></td><td align="center" valign="middle"><small><code>SchedOrdABI</code></small></td><td align="center" valign="middle"><small>`XR-SCHED-001..003` static cut-point theorem against `G0021` loops and `XR-ORD-001/002` cross-plane fences</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B10</code></small></td><td align="center" valign="middle"><small><code>ConfigClosureABI</code></small></td><td align="center" valign="middle"><small>8-layer CSS cascade, `params(#)` vs `features(cfg)`, 4-way pin closure, and RDL↔RTL reset readback</small></td></tr>
<tr><td align="center" valign="middle"><small><code>B11</code></small></td><td align="center" valign="middle"><small><code>PhyLinkABI</code></small></td><td align="center" valign="middle"><small>Unified serial `SerdesAbi` (stateful `LineCodec`, PIPE/MII/PPI/RDI, 3-tier `TechPhyGroupIfc`) and parallel `DfiIfc` (`XR-TECH-002`, `XR-SERDES-001`, `XR-DFI-001`)</small></td></tr>
</table>
</div>

<hr>

<h3 id="versioning">Concentric Dual Mode, Naming &amp; Versioning</h3>

- **Concentric Dual Mode**: `xirang` operates in **Universal Mode** (`mode: universal`, zero `xrabi` dependency for arbitrary external HDL/HCL projects) and **Waist Mode** (`mode: waist`, unlocking `xrabi` automatic bridging, Diplomacy negotiation, compositional formal proofs, and ShouMuSDK projection).
- **Code Naming Convention**: Self-authored repository, package, and module identifiers use bare concatenated lowercase forms without hyphens (`xrabi`, `xrmath`, `xrchan`, `xrtrust`, `xrphy`, `xrsubsys`, `pdkics55`, `pdksky130`, `ipserial`, `ipcoh`, etc.); upstream mirrors retain lowercase upstream names.
- **Compliance**: Repositories declare compliance via `spec:` in `ip.yaml` (currently `"2.0"`, backward-compatible with `"1.0"` and `"0.3"`).
- **Traceability**: Normative source references reside on each repository's orphan `spec` branch; `main` carries engineering usage documentation only.

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
