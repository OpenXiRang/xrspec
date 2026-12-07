<div align="center">

<h1>xrspec</h1>

<a href="#versioning"><img alt="spec" src="https://img.shields.io/badge/spec-v0.3.0-4C6A92?style=flat-square"></a>
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Hardware IP manifest, register map, and contract specification for Tape-Out.</sub>

</div>

<hr>

<h3>Documents</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Document</small></th><th align="center" valign="middle"><small>Scope</small></th></tr>
<tr><td align="center" valign="middle"><small><a href="ip.md"><code>ip.md</code></a></small></td><td align="center" valign="middle"><small>Identity, contracts, parameters, area tables, emission targets, dependencies, and assembly</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="regmap.md"><code>regmap.md</code></a></small></td><td align="center" valign="middle"><small>Register and field semantics, feature gating, and memory blocks</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="contract.md"><code>contract.md</code></a></small></td><td align="center" valign="middle"><small>Control, streaming, and burst memory interface contracts</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="plugins.md"><code>plugins.md</code></a></small></td><td align="center" valign="middle"><small>Plugin discovery, extension points, and workflow lifecycle hooks</small></td></tr>
<tr><td align="center" valign="middle"><small><a href="maturity.md"><code>maturity.md</code></a></small></td><td align="center" valign="middle"><small>Five-tier maturity progression and promotion criteria</small></td></tr>
</table>
</div>

<hr>

<h3 id="versioning">Versioning</h3>

Each repository declares compliance via `spec:` in `ip.yaml` (currently `0.3`). Breaking semantic changes increment the minor version; additive fields increment the patch version.

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
