# PR 1165: codec-independent invalid-input regression

Reported by dceejay: https://github.com/node-red/node-red-nodes/pull/1165#issuecomment-7422240444

Baseline: merged master `57e6fafa7df3c635db3d54d5ec74b1adcd30ec24`.
Correction: [3d7751d1e3cbb1cee0ba2637c268d7d216c5c6bb](https://github.com/Solarboaters/node-red-nodes/commit/3d7751d1e3cbb1cee0ba2637c268d7d216c5c6bb). Cherry-pick this code-only commit to omit the evidence directory.

## Result

The original test yields exactly 15 passing / 1 failing with cbor-x 1.6.0, 1.6.3, 1.6.4, 1.6.5, 1.6.6, 1.6.7 and 1.6.8. It passes all 16 with 1.6.9. Older releases return the internal break marker for a standalone 0xff rather than throwing; 1.6.9 rejects it.

The corrected fixture is a truncated uint32 (`1a 00`), rejected by all eight releases. The test retains its error/status checks and adds a wired output plus an assertion that no message was sent. All 62 parser tests pass separately with each of the eight released 1.6 versions above. This is the same 62-test suite across a dependency matrix, not 496 distinct tests. Production lint passes (86 files); test syntax and whitespace checks pass. Production code and dependency requirements are unchanged.

## Environment and commands

Linux x86_64, Node v24.22.3, Node-RED 4.1.8, node-red-node-test-helper 0.3.2, Mocha 6.2.3. Other dependencies were reused read-only from the original validation installation. Official npm cbor-x tarballs were checked against registry SHA-512 integrity, extracted without install scripts, and symlinked into both the production node and test directories so both resolved exactly the selected codec. Each matrix entry ran in a fresh Node process; native codec acceleration was not required.

Before, on the unchanged merged test:

```sh
node node_modules/mocha/bin/_mocha --timeout 3000 test/parsers/cbor/70-cbor_spec.js
```

After, with the selected cbor-x version installed/resolved by both the test and production node:

```sh
node node_modules/mocha/bin/_mocha --timeout 3000 'test/parsers/*/*_spec.js'
```

The JSON results record commands and exit codes; corresponding logs are alongside this file. No mocks replace cbor-x or the production Node-RED CBOR node. No macOS run, device test or full repository test-suite pass is claimed. The full suite's previously documented unrelated feedparser failure was not rerun for this test-only change.
