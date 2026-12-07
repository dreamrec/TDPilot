# TouchDesigner 2025.33500 compatibility review

The December 2 official build adds Color Mix POP and Delaunay POP. The packaged release card also covers camera reprojection, Gaussian splat transforms, Web Server DAT limits, Blackmagic I/O, FFT controls, Python changes, and migration of earlier sphere and quadReproject networks. The new operators ship as native POPs. The optional POPx extension has its own discovery and licensing path. [Derivative release notes](https://derivative.ca/release/202533500/75830)

## Building with an unfamiliar operator

1. Read the connected build with `td_get_info` and find the operator with `td_list_families`.
2. Call `td_get_operator_doc(op_type="delaunayPOP", include_schema=true)`. The card explains how to use the node. The schema gives the parameter names and styles declared by the connected installation. Reading the schema leaves the network untouched.
3. For an instance, pass `node_path` and `include_schema=true` to see its current parameters, including expanded sequence blocks and custom controls. Use `td_get_params` for current values and menu tokens. Drivers, licenses, and the particular input data still determine whether the operator can perform the intended job.
4. After a transactional build, inspect the data that matters. For a colored mesh, sample the Color point attribute with `td_pop_inspect` and analyze the rendered TOP.

## Findings and changes

| Finding | Change |
| --- | --- |
| The optional documentation mirror could mark a documented operator compatible on an older TD build. It could also hide newer local cards and parameters beyond the first ten indexed sections. | Search can surface named additions absent from the mirror. Exact lookup merges reviewed parameter guidance with all indexed sections. Build checks apply the card's declared minimum and report uncertainty when only documentation is available. |
| TD registered Delaunay under a capitalized class name while its operator card and declaration use a lowercase stem. | Availability and schema lookup resolve the documented name alongside the registered spelling. |
| A modern POP descriptor encoded its datatype after the attribute name. The old parser took the entire descriptor as the name and skipped the requested sample. | Both the legacy and current formats retain the attribute name. Bounded iterator samples return numeric JSON arrays. |
| Some classes lack a bundled parameter declaration. | The lookup reports that explicitly. A node-path query uses the instance itself. |

## macOS verification

The bridge component was exported with TD 2025.33230 and loaded into a disposable 2025.33500 project. A read-only scan checked every family-suffixed class name reported by that project.

| Family | Registered class names | Returned a bundled schema |
| --- | ---: | ---: |
| CHOP | 190 | 185 |
| COMP | 46 | 44 |
| DAT | 74 | 74 |
| MAT | 18 | 18 |
| POP | 106 | 105 |
| SOP | 116 | 112 |
| TOP | 149 | 149 |
| **Total** | **699** | **687** |

The 12 remaining names include the Object and Panel COMP base classes, five Essentia CHOPs, Null POP, and four SOPs. The count measures schema discovery. Creating every operator would also require testing external devices, licenses, and particular inputs.

A separate live patch created a 4×4 Grid POP, triangulated it with Delaunay POP, and used a Color Mix Combine block to write a constant Color attribute. Render Simple TOP referenced the colored mesh and fed a Null TOP. TDPilot read 16 points, 22 triangle primitives, and a Color sample of approximately `[1.0, 0.25, 0.1, 1.0]`. The 1280×720 output had peak luminance 0.237 and standard deviation 0.071. The patch reported zero operator issues and cleanup succeeded.

An MCP stdio client verified the default release lookup, schema discovery by type and instance, and the incompatibility of Color Mix POP on 2025.33230. The live generated-code transaction and its cleanup passed. After the merge, the installed bridge passed the deployment-wide incident replay on macOS with both TouchDesigner 2025.33230 and 2025.33500. On each build, Codex and Claude connected over stdio with 114 tools, 13 visual checks and five panel checks passed, and the temporary test nodes were removed. The live callback and HTTP dispatcher matched the merged source byte for byte. Live Windows operation, Pro hardware I/O, and commercial-license operation on 2025.33500 remain unverified. [Tested commit](https://github.com/dreamrec/TDPilot/commit/a844ff931b4481dbedd8f8203f07e8ec03f229ca)
