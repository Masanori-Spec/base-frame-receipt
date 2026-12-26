# BaseFrameReceipt 1.0

[配布ZIPをダウンロード](./BaseFrameReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Review binary interchange changes around GNU basenc: alphabet choice, padding and unpadded tails, wrapping, garbage handling, noncanonical tail bits and rejection of malformed input. Choose the smallest permitted policy edit preserving explicit observations; verify actual GNU output bytes and fail closed on invalid decoding or model/native disagreement. This is a bounded encoding audit, not cryptographic protection or an arbitrary file decoder.

日本語（配布ZIP内: README.ja.md） · Evidence and validation（配布ZIP内: VALIDATION.md） · [MIT](LICENSE)

## Try offline

Existing trusted GNU basenc **9.7**, LC_ALL=C and locale charmap ANSI_X3.4-1968, Python 3.10+ intended (3.12.16 verified). No installation, network, accounts, API fees, user file reads/writes or shell invocation; synthetic binary snapshots via stdin only. Other versions/locales held.

    python3 -B base_frame.py plan examples/01-standard-url-alphabet.json --out receipt.json --export replay
    python3 -B base_frame.py check examples/01-standard-url-alphabet.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir actual-bins > actual.json
    cmp actual.json replay/trace.json
    cmp actual-bins/Main.bin replay/Main.bin

Fresh outputs. First example synthetic bytes FB FF 00 produce standard Base64 symbols + and / rather than URL-safe - and _. One explicitly permitted edit restores old wire representation. More examples index and walkthrough.

## Actual GNU9.7/C boundaries

- Supported alphabets Base64, Base64url, Base32, Base32hex, Base16. Standard vs URL-safe alphabet changes only symbols 62/63 but other differing encodings change grouping and padding. Base32hex uses digits and uppercase A–V. Base16 emits uppercase hex, decoding accepts either case.
- Encode groups: Base64 3 input bytes→4 symbols, Base32 5→8, Base16 1→2. Short tail padded with = in Base64/32 families, no Base16 padding. Wrap0 no inserted LF. Positive width splits encoded symbols (even inside quantum) and terminates every nonempty line LF; empty input emits nothing.
- Decode accepts LF regardless of ignore-garbage. CR and foreign junk require ignore-garbage; recognized alphabet bytes and = are retained. The model conservatively rejects standard + and / for Base64url even with ignore-garbage. GNU can discard them with ignore-garbage and complete a valid decode (e.g. +/Zg== → 66 hex); this is a measured model/native disagreement and held, not replayed. Base16 = is invalid even with ignore-garbage in the tested profiles. Base32/hex lowercase is not its alphabet (ignore-garbage may remove it, not casefold it). Base16 lowercase is normalized in trace, not treated as garbage.
- Observed GNU9.7 accepts an unpadded final canonical Base64-quantum with2 or3 symbols, Base32 with2/4/5/7 symbols; exactly completed padded quanta can concatenate. Partial padding, extra padding, illegal tail length, or nonzero unused tail bits reject. Older implementations may differ.
- Malformed input can cause partial binary stdout before rc1. Example Zh== with nonzero tail bits emits 66 hex but rc1. A model-declared invalid input is still actually checked; its unsafe_hex and diagnostic are evidence only, never successful replay output. If model and native disagree on valid/invalid or exact safe bytes, hold_native. This does not claim universal canonicality or portability.
- Encoding is representation, not encryption or authentication; do not treat an encoded string as confidential or as proof of provenance.

## Contract

Exactly version, steps, fixtures, views:

    {
      "version":1,
      "steps":[{"old":{"alphabet":"base64","direction":"encode","wrap":0,"ignore_garbage":false,"source":"A","locale":"C"},
        "choices":[{"alphabet":"base64url","direction":"encode","wrap":0,"ignore_garbage":false,"source":"A","locale":"C"},
                   {"alphabet":"base64","direction":"encode","wrap":0,"ignore_garbage":false,"source":"A","locale":"C"}]}],
      "fixtures":{"Main":{"streams":{"A":"fbff00","B":"","C":"","S":"","O":""},"probes":["0a","3d","2b","2f"]}},
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
    }

Integer version1, steps1–48 each old/choices1–5 distinct permitted, index0 initial candidate; old not auto-permitted. Fixtures1–6 exactly streams/probes. A/B/C/S/O even lowercase hex, each ≤128 bytes, initial sum≤512. A/B/C/S fixed per step, O initially O then previous verified output.0–16 distinct nonempty lowercase hex probes1–8 bytes. IDs ASCII letter then up to31 ASCII alphanumeric/underscore/hyphen. UTF-8 JSON max6,000,000 bytes, invalid/unknown/duplicate keys and nonfinite constants rejected.

Policy exact alphabet (base64/base64url/base32/base32hex/base16), direction encode/decode, wrap strict integer0–128 (decode requires0), ignore_garbage strict Boolean (encode requires false), source one A/B/C/S/O, locale C. Only bounded options generated. No arbitrary path/program/shell, other encoding variants, token/secret processing or external network.

## Observations and evidence

Stage0 fixture O, stage n after nth step. status/output_hex (actual verified bytes)/size/valid_utf8/lf_count/nul_count/counts/padding_count/implicit_padding/ignored_count/wrap_count/frame_count/parts/diagnostic/mismatch/unsafe_hex. Encode parts: source, direction, unwrapped_hex canonical encoded stream; groups with input_span, encoded_span **in unwrapped symbols**, encoded_hex and explicit pad count; wrap_offsets inserted LF in actual output. Decode: unwrapped_hex retained normalized symbols, original lf_offsets/ignored_offsets/case_offsets; groups input_offsets into original bytes (may be discontiguous), normalized encoded_hex, padding and implicit_padding, output_span/decoded_hex; invalid reason and first bad offset. Implicit padding is model-supplied for an accepted unpadded tail, not added to actual input. When cleaning finds invalid byte it stops there; retained symbols and offsets are prefix only. For invalid grammar, group list and counts may cover only completed prior quanta. Partial native bytes are unsafe_hex, not modeled successful output. Independent bitstring oracle verifies canonical alphabet/tail bits and framing; successful byte stream and diagnostics matched actual GNU. 2,048 output-byte cap; no truncation.

1–60 unique views, at least one hard: id,fixture,stage,metric,target (+probe for count). old retains old, candidate retains initial candidate, soft ranking only. Metrics state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count/parts/padding_count/implicit_padding/ignored_count/wrap_count/frame_count/diagnostic/unsafe_hex. Exact equality including order. Wire output is distinct from decoded payload; lock intermediate stages when needed. Unsafe data is never selected even if user locks diagnostic.

## Minimum edit and fail-closed replay

Old/current replay first. Native/model discrepancy (including unexpected success/error) or unsupported runtime ⇒ hold_native. Old reference invalid ⇒ hold_reference_invalid; candidate invalid is evidence but may be repaired by a permitted valid choice. Reference scope limit ⇒ hold_reference_limit, other out-of-domain or invalid options excluded. Search increasing edited-site count, complete entire first feasible depth, tie-break by # observations changed from initial candidate, then full lexicographic vector. --cap1–10,000 includes initial candidate, old not counted. Interrupted depth hold_cap, all infeasible hold_infeasible. Four-second per-native timeout; no total runtime guarantee.

Exit0 match/repair, 3 hold, 2 invalid contract/I/O/check failure/receipt limit. Receipt contains canonical contract SHA256, runtime and reference evidence, hard targets, success selection only. check regenerates entire receipt including valid holds; not signature. Success export standalone replay.py, recipe/trace/observations JSON and raw .bin; invokes actual basenc again, no output bin from any invalid or held trace. Fresh paths only. Receipts contain all supplied bytes; do not provide secrets or user data.

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Bounded finite synthetic bytes, GNU9.7/C, five alphabets, controlled options. No huge files, environment portability, other basenc encodings, content extraction, security guarantee, market novelty/demand/performance claims. See VALIDATION.md.

Copyright: BaseFrameReceipt contributors. MIT planner/replay scaffold adapted through JoinFieldReceipt, WordShapeReceipt, NumfmtScaleReceipt, UniqRunReceipt, TabStopReceipt, FoldColumnReceipt, TacBoundaryReceipt and TailWindowReceipt; inherited notices retained.
