# `.bread` is a compressor that took a container's job

Point-in-time analysis, not a contract. Sources: the frozen spec v3
(`spec-v3`, first 300 lines read at <https://bread.synrgs.tech/spec/>), the
project's own measurements at <https://bread.synrgs.tech/measurements/>, and
this repo's format notes (`dev/voxl-format-spec.md`,
`dev/lys-mesh-extraction-spec.md`, `plugins/chitubox-import/README.md`,
`dev/mesh-wire-formats.md`).

The published claim is "14× smaller than binary STL, every vertex bit for bit".
Both halves are true. The problem is the pairing: the bits it preserves are the
ones no consumer wants, and the size it saves is the resource that is already
cheapest.

## 1. What it stores

- Container: 10-byte header, then chunks. Each chunk is a tag, a version, two
  lengths, a CRC-32, and **one** Zstandard frame. Unknown tags are skipped;
  each chunk version is frozen separately.
- `MESH` v1: meshoptimizer's attribute codec (byte deltas/XOR) over the vertex
  buffer and its triangle codec over the index buffer.
- `MESH` v2: the triangles are reordered to a vertex-cache-friendly order and a
  permutation is stored to put them back; corners cost 2 bits per triangle;
  vertices become residuals against a prediction made from already-decoded
  neighbours, coded by static rANS over 102 contexts (or as byte planes under
  the chunk's zstd).
- Scene: a node tree with `f64` transforms, shared meshes.
- Application chunks: `PROJ` (Breadslicer's TOML), `SUPP` and `HOLW` (opaque
  documents), `SPRV` (a preview mesh), `SURF`, `ROLE`, `META`, `PROG`, `VOLM`.
  Twelve official chunks total.
- Explicitly not stored: colours, textures, UVs, materials, animation.

That is a mesh codec with a scene grafted on, not the other way round, and the
chunk list shows where it is heading: `SUPP`/`HOLW`/`PROG` exist because a
slicer needs a project file, which is a different job from replacing STL.

## 2. Their numbers, read sideways

229 MZ4250 miniatures, 327.35 M triangles, all lossless, all read back and
compared corner by corner (their table, same machine):

| Way | Size | vs `.bread` | Write | Read |
|---|---|---|---|---|
| `.bread` | 1.14 GB | 1.0× | 129 s | **28 s** |
| OBJ + zstd 19 | 2.61 GB | 2.3× | 3,698 s | 58 s |
| OBJ + gzip 9 | 3.56 GB | 3.1× | 890 s | 53 s |
| 3MF | 4.21 GB | 3.7× | 401 s | 303 s |
| STL + zstd 19 | 6.56 GB | 5.7× | 1,604 s | 92 s |
| STL + zstd 3 | 7.26 GB | 6.3× | **22 s** | 89 s |
| STL in zip 9 | 7.53 GB | 6.6× | 327 s | 96 s |
| OBJ | 12.52 GB | 10.9× | 57 s | 32 s |
| binary STL | 16.37 GB | 14.3× | **11 s** | 66 s |

Three readings of one table:

**Most of the 14.3× is not the mesh codec.** 16.37 GB → 12.52 GB is OBJ,
which is already indexed: 1.3×. zstd on that text takes it to 2.61 GB: 4.8×.
The codec buys the last 2.3×. The codec is also the *only* part of the chain
that costs real CPU — generic compression is cheap and general, the predictor
and rANS are not. The expensively bought factor is the smallest one. The row
that would isolate it, a *binary indexed* mesh (`f32` positions, `u32`
indices) under zstd, was not measured.

**Read: 11× fewer bytes, 12% less time.** 1.14 GB in 28 s is 41 MB/s in,
~421 MB/s of corners out. OBJ reads 12.52 GB in 32 s, 391 MB/s in, the same
corners out. The decoder costs roughly what the text parser costs per input
byte, and there are 11× fewer input bytes, so the wall clock lands within 12%
of plain OBJ. Time is conserved; CPU is multiplied by ~10×. On local storage
the size win converts to almost nothing, which is the whole premise of the
format.

**Write: 1.5 GB/s → 8.8 MB/s.** STL writes the sample in 11 s; `.bread` in
129 s, and the corpus pages agree (median 452 ms per 1.19 M-triangle model,
4.2 s for an 11.9 M-triangle one, 2.4 s in the browser for 1.55 M). Read is
once per open. Write is once per *save*, in an editor, on the UI's critical
path. That is the one place the format is unambiguously expensive, and it is
the place an authoring app hits most often.

And inside their own history, the direction is already set: `MESH` v1 opens
the 1.9 M-triangle figure in 39 ms natively (60 ms from JS); v2 takes 168 ms
(200 ms from JS) to save 15%. Four times the decode for a seventh of the size,
chosen deliberately, because the metric being optimised is bytes.

## 3. Where the thinking goes wrong

### 3.1 "Lossless" preserves the wrong entropy

The promise is: same vertices in the same order, every coordinate bit for bit,
same triangles in the same order, each starting at the same corner. That is
STL's soup — an artefact of how exporters walk a mesh — frozen as a contract.
To keep it, v2 must reorder triangles for locality and then spend `log2 t`
bits per triangle storing the permutation back, plus 2 bits per triangle of
corner rotation, plus a residual coder that models float-bit noise rather than
shape.

Meanwhile facet normals are dropped, because they are "file data, not
geometry". So `.bread` refuses a one-ULP change to a coordinate but happily
recomputes the normals every STL reader trusted: the round trip is geometric,
not byte-identical. The format chose to preserve the accident and discard the
declaration.

The first consumer throws the rest away. Any geometry pass — island scan,
boolean, support routing, slicing — needs welded vertices and stable triangle
ids, so the app welds, indexes, classifies and re-quantises immediately. The
soup order that cost bits to preserve is gone within milliseconds of the file
being read. A 250 mm machine on a `u16` lattice resolves ~3.8 µm, thirteen
times finer than a 50 µm LCD pixel and a 50 µm layer; quantising to it (the
repo already does this on the slice path — the `quantized_u16` encoding with
its `mesh_quantization` box, see `dev/mesh-wire-formats.md`) removes the need
to model float noise at all.

Bit-exactness also buys nothing that identity needs: two writers may store the
same payload as different bytes (zstd level is the writer's choice, and so is
the codec), so "same file, same bytes on three platforms" is a property of the
reference implementation, not of the format. A canonical mesh plus a fixed
codec gives content addressing for free; `.bread` cannot be deduplicated or
cached by content across writers.

### 3.2 The predictor is a topology query, and the decode is a chain

v2's vertex prediction walks, for each vertex, every triangle that touches it,
and for the parallelogram case searches for another triangle sharing an edge
with the two neighbours. Readers must therefore materialise vertex→triangle
and edge→triangle adjacency before the vertex pass, in increasing vertex order,
from a single rANS stream whose state carries across every symbol. That is a
serial dependency chain that cannot be split across threads, cannot be entered
in the middle, and cannot produce half a model.

The same is true of the container: the spec forbids more than one Zstandard
frame per chunk, so a chunk is one indivisible decode unit and there is no
range read or partial view. (4.5's streaming allocation bounds are genuinely
good security engineering, but the same streaming rule is what enforces the
serial shape.)

The determinism requirement compounds it: the predictor is specified in `f64`
with no fused multiply-add and a fixed rounding order, so it cannot be
vectorised freely. The price of reproducible bits is a scalar inner loop.

### 3.3 The envelope is open; the payloads are not

The format, spec and code are Apache-2.0, and a reader that skips every
application chunk still gets the scene and the meshes. But:

- supports are an opaque document that only the writing program can rebuild —
  the support leaves are stored *empty*, and other readers show nothing unless
  the optional preview mesh happens to be there;
- `PROJ` is one program's TOML, and the spec tells other programs to keep
  their settings elsewhere;
- nothing carries the printer, the resin, the material set, or an object graph
  of build items and components.

That is the same shape as `.lys` and `.chitubox`/`.ctp`: an open outer layer
over a vendor's inner data. `.ctp` at least stores supports as parameters that
anyone can re-read, and VOXL carries the printer bundle whole. A "replacement
for STL" that cannot say what the file is for, what machine it is for, or what
the supports are without its author's code is a transport for a soup.

### 3.4 Borrowed shapes, severed reasons

The container is VOXL's: magic, chunk = tag + version + two lengths + checksum,
unknown tags skipped. The compression is LUMEN's: one Zstandard frame per
chunk. Both are good designs, for reasons `.bread` then removes.

| Donor | Why it is there | What `.bread` kept |
|---|---|---|
| VOXL's chunk directory (offset, compressed/uncompressed size, codec) | read one mesh's bytes by range and leave the rest packed on disk | dropped: "There is no index, no end marker and no padding between chunks" |
| VOXL's chunk as one decodable unit | a 13-model scene decodes the meshes it draws, when it draws them, in Rust | shape kept; every `MESH` the scene uses is decoded on open |
| LUMEN's independent zstd frames | the frame **is** the access unit — firmware decodes one run of 32–64 layers with bounded memory | shape kept; the frame is a wrapper, not an access unit |
| LUMEN's shared trained dictionary | most of the ratio across many small, similar payloads; written only when its ~110 KB pays for itself | forbidden: a writer MUST NOT write a frame that needs one |
| LUMEN's single `header.version` lineage, "no constraints kept for legacy compatibility" | one code path per reader, forever | per-chunk versions: a `MESH` reader MUST read v1 and v2 forever |
| LUMEN's boundary: "deliberately not a scene format (that is VOXL)" | each file owns one job and says so | v3 grows to 12 chunks and becomes a project format |

A chunk directory is not decoration; it is the thing that lets a reader touch
one mesh. LUMEN puts it at the end so a writer never seeks back; VOXL puts it
at the front so a reader can. Removing it is coherent only if the file is
always read whole — and it is, so the chunk layer buys nothing on the hot path
while its obligations (a permanent dual `MESH` reader) remain.

The frames have the same problem. LUMEN can compress one run of layers
independently because a printer wants layer 4,000 alone. `.bread` copies the
frame boundary to a payload nobody wants alone. LUMEN's dictionary is its
largest lever and its doc is explicit that it is written only when it beats
its own bytes; `.bread` bans dictionaries for the sake of universal decoders
and then has to win the ratio *inside* the frame, with a predictor and rANS.

And the deeper reason the two formats are shaped as they are: LUMEN's payload
is 149 GB of layer raster with no upstream file to be faithful to, so
"compression efficiency first" is a coherent first principle there. `.bread`'s
payload *is* an upstream file. "Compress it hard" and "keep it bit-exact" then
become the same instruction, and the only way to satisfy both is a mesh codec
under a general compressor under a chunk layer. LUMEN said out loud that it is
not a scene format and that VOXL is; `.bread` v3 is both, which is the one
line neither donor crossed.

## 4. Where each format spends its CPU

| Format | Stored form | Decode work | What it cannot do |
|---|---|---|---|
| STL | 50 B/triangle, no index | copy | anything but geometry |
| LYS | archive: JSON scene + `.bin` (`u32` indices, `f32` coords) | unpack, view | no compression of geometry |
| `.ctp` | chunked, indexed mesh region, parametric support records | copy, interpret | no entropy stage, no scene graph |
| 3MF | zip of XML + per-object meshes | inflate, parse XML, build items | 303 s to read their sample |
| VOXL | chunked, per-chunk zlib, directory of offsets | inflate one chunk, in Rust, by range | format is ours alone |
| `.bread` | one zstd frame per chunk under a mesh codec | full serial decode + weld | cannot be partially read or parallelised |

The VOXL row is the relevant one for this repo: the bytes never reach the
webview (the loader reads a range and inflates inside Rust, see
`dev/mesh-wire-formats.md`), so the decode is off the thread that must stay
responsive. `.bread`'s design assumes the opposite: the file is decoded where
it is opened, and in its own viewer that is the reference implementation
compiled to Wasm, in the webview.

## 5. What the trade should be

Store the mesh a tool can use, not the soup it arrived as:

1. Canonicalise on import: weld, quantise to the printer's lattice, fix
   winding and order deterministically.
2. Store per-object chunks with independent frames so decode is parallel and a
   range read is possible.
3. Keep topology as data: indexed triangles, `u16` per chunk for locality.
4. Keep supports and volumes parametric plus a baked preview, never
   empty placeholder meshes.
5. Carry the machine with the file — VOXL's `META.printer` is the model.
6. Offer bit-exactness as an opt-in sidecar for the rare consumer that needs
   it, not as the definition of the format.

That is roughly VOXL with a canonical mesh instead of a soup, and it costs a
memcpy and a generic inflate instead of a rANS decoder, a predictor, an
adjacency build and a permutation.

## 6. What `.bread` gets right

Worth stealing, separately from the objective:

- bit-for-bit verification as a standing test, on a public corpus anyone can
  re-download and re-measure;
- conformance files (27 valid, 37 invalid, each with its reason) and a second
  reader in another language;
- CRC per chunk, streaming decompression with bounds checked against bytes
  actually held;
- skip-unknown-chunk versioning, per-chunk versions, and a frozen tag;
- support leaves stored empty so the document, not a baked mesh, is the
  source of truth;
- a thumbnail chunk first, so a file browser reads 26 bytes and a PNG.

The engineering is careful. The objective is "smallest bytes for a given
soup", and every version gets better at it while the thing it is optimising
stops mattering.

## 7. What would settle it

Three measurements, none of which their pages contain:

1. The missing row: a binary indexed mesh (positions `f32`, indices `u32`)
   under zstd 19, on the same 229 models. [INFERENCE] it lands within ~2× of
   `.bread` and reads several times faster; it is the honest baseline.
2. Time to first frame for one 100–200 MB model, warm cache, `.bread` vs VOXL
   vs LYS on the same machine, single-threaded. If `.bread` is 3× ahead, this
   analysis is wrong and the file size was the bottleneck after all.
3. Save latency in a 15-model scene, `.bread` vs zlib-per-chunk. At 2.6 M
   triangles/s of encode this is the number an author feels.

## 8. Verdict

`.bread` is not badly built. It is a competent lossless recoder for STL's
accidents, and it is faster to read than the naive STL/OBJ/3MF readers it is
measured against. But it chooses to pay, on the write path and in the reader's
complexity, for bytes that local storage does not charge for, in order to
preserve an ordering and a bit pattern that the first consumer discards. The
formats it is compared with — LYS, `.ctp`, VOXL, 3MF — all spend their
complexity on the scene instead: what the parts are, what machine they go to,
how the supports are shaped. That is the part of a print file that is actually
expensive to re-derive, and it is the part `.bread` leaves to its author's
program. Its container is borrowed furniture — a chunk model with the index
removed, per-chunk versions that owe a permanent dual reader, and a frame
boundary inherited from a format whose consumer decodes one layer at a time.
