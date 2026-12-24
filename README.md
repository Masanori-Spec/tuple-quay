# TupleQuay 1.0

[配布ZIPをダウンロード](./TupleQuay-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline JSON tuple contract migration

An inventory row ["BOX","EA",5] follows the Draft 7 order SKU, unit, quantity. A new Draft 2020-12 schema declares unit, SKU, quantity. Both first fields are strings, so validating the original array against the new schema may succeed while assigning the wrong meaning. For a one-element row ["BOX"], SKU should move to the second position, yet the omitted unit cannot be represented as an absent first slot. Adding null would invent a supplied value.

TupleQuay uses **two explicit tuple schemas and a user-confirmed stable field-ID permutation**. It validates original and proposed arrays with the real jsonschema dialects, reports positional drift even when both validations pass, and emits the complete reordered batch only when every row preserves the exact typed values, omissions, IDs and unchanged tail. It never fills missing fields, discards rows, changes schemas, or coerces types.

## Run

Python 3.10+ / jsonschema 4.26.0 (requirements.txt; 4.19.2 also tested), free official package. Use a trusted existing environment or official registry. No accounts, network, remote references, or external services at runtime. jq is needed only for the separate synthetic fixture replay.

    python tuple_quay.py catalog examples/old-schema.json examples/new-schema.json examples/ready-records.json
    python tuple_quay.py audit examples/old-schema.json examples/new-schema.json examples/ready-records.json examples/ready-plan.json
    python tuple_quay.py export examples/old-schema.json examples/new-schema.json examples/ready-records.json examples/ready-plan.json --output migrated.json

Records are a JSON array of objects with exactly id and tuple members:

    [
      {"id":"R01","tuple":["BOX","EA",5,"dock-A"]},
      {"id":"R02","tuple":["TRAY","CASE",2]}
    ]

Catalog gives exact SHA-256 of the old schema, new schema and records, prefix counts and position schemas. Copy hashes into a separate plan and supply field IDs from the intended contracts:

    {
      "old_schema_sha256":"OLD_HASH",
      "new_schema_sha256":"NEW_HASH",
      "records_sha256":"RECORDS_HASH",
      "old_fields":["sku","unit","qty"],
      "new_fields":["unit","sku","qty"]
    }

Replace hashes, audit, then use the same reviewed plan to export to a new path. The mappings must enumerate the same unique IDs in the respective prefix order, length matching each schema. IDs are not inferred from data types or labels; correctness of the human mapping and unchanged meaning of tail items are scope assumptions. Review them first.

Results are JSON with record IDs, field IDs and validation error paths, not underlying ordinary data values. Keep reports local if confidential. Exit 0 means audit succeeded (which may report blocked) or export verified, 2 means export withheld because a row is blocked or output exceeds size limit, 1 means malformed/unsupported data/schema, stale hashes or I/O failure. Source files remain unchanged, outputs require a new path. Failed I/O may leave a partial new file.

## Read the result

- old_valid / raw_new_valid: native Draft7Validator and Draft202012Validator results for the original positional array.
- raw_meaning_drift_fields: IDs whose old versus raw-new interpretation differs, including missing vs explicit null, and Boolean vs integer. raw_validation_accepts_semantic_drift is true when both validators pass but some meaning changes. moved_present_fields also lists changed positions with coincidentally equal values.
- old_present_fields and old_explicit_null_fields distinguish actual null and omission.
- missing_target_fields_before_present / present_target_fields_after_hole: absent target positions before supplied fields. JSON arrays cannot have holes, so no candidate is emitted.
- candidate_new_valid and error lists: native validator result for the reordered proposal, null if unrepresentable; keyword and instance/schema path are recorded without error messages containing data.
- status priority: source_invalid, missing_prefix_hole, target_invalid_after_reorder, ready. A single non-ready row blocks the entire batch.

For a permutation of a fixed field set, the old present prefix must become a contiguous prefix of the new order. If target present positions are exactly the first n, copying their values in target order represents the same supplied fields. Otherwise a missing earlier slot would need an invented value. Null is supplied, not missing. Tail order and values remain unchanged. The result is reparsed, all new arrays revalidated, and exact typed logical mappings and IDs compared. When physical array values do not change, the complete original records file is returned byte-for-byte; changed output uses JSON reserialization (not whitespace/escape preservation).

## Examples

- ready: 4 rows, 3 meaning drifts, 2 accepted by both validators despite drift; R03 has equal strings at moved positions; R04 moves an explicitly supplied null; dock-A tail remains. Actual jq independently reproduces all 4 output rows.
- hole: R05 only SKU; old/new validators accept its original shape but the new unit slot is missing before SKU. Entire output blocked.
- target-invalid: new quantity ≥1, old quantity 0 validated; reordering cannot satisfy the tighter constraint.
- source-invalid: source quantity is a string, no conversion.
- no-op: unchanged field order across dialects, original data bytes identical.

## Scope and limits

Strict UTF-8 JSON without BOM or duplicate members; scalars only null, Boolean, int64 and strings ≤4096 UTF-8 bytes. No decimal/exponent lexical numbers, nonfinite, compound values, or unpaired surrogates. IDs unique 1–64 ASCII letters/digits/dot/underscore/hyphen, starting alphanumeric. Use separately agreed integer/string encoding for money or dates.

Source root explicitly Draft 7 (http://json-schema.org/draft-07/schema#), type array with 1–12 array-form items and optional additionalItems. Target explicitly Draft 2020-12 (https://json-schema.org/draft/2020-12/schema), prefixItems and optional items. Supported root: minItems/maxItems/uniqueItems/contains, target minContains/maxContains, title/description. Item schemas: Boolean or scalar type (string/integer/number for integer inputs/Boolean/null, or union), enum/const, integer numeric bounds and positive multiples, minLength/maxLength, title/description. No refs, patterns, formats, logical composition, nested schemas, unevaluated items, or added/removed prefix IDs. Native check_schema required. Schema each ≤64 KiB, plan ≤32 KiB, records/output ≤1 MiB, ≤2,000 rows, 32 values per row / 20,000 total values, root array bounds 0–32.

A verified supplied batch does not prove whole-schema equivalence, semantic correctness of user IDs, or production API acceptance. Tested Linux Python 3.12.16 / jsonschema 4.26.0, Python 3.13.5 / jsonschema 4.19.2, and small actual jq fixture. Other OS, other parsers' numeric precision, external APIs/custom validators and real business data not verified.

## Difference / primary sources

[JSON Schema 2020-12 release notes](https://json-schema.org/draft/2020-12/release-notes) describe replacing array-form items/additionalItems with prefixItems/items. The [array guide](https://json-schema.org/understanding-json-schema/reference/array) explains tuple position and tail restrictions. [jsonschema validation](https://python-jsonschema.readthedocs.io/en/stable/validate/) documents versioned validators and error enumeration. TupleQuay adds explicit field-identity comparison, silently accepted positional drift, missing-prefix nonrepresentability, and all-or-nothing typed-value preservation.

Existing ClosureReceipt is object additionalProperties/unevaluatedProperties analysis; RecordTether is TOML array-table ownership; KeyQuay is YAML key resolution. TupleQuay addresses JSON array positional migration across named draft validators. Masanori-Spec repository search JSON/tuple/prefixItems found no matches (limited search, not proof of novelty or demand).

## Verification

    python tests/oracle.py
    python tests/guards.py

Each engine: 196 batches / 3297 rows, 1705 silently accepted meaning-drift rows, 162 missing-prefix holds, 28 migrated-target invalid rows, 858 invalid-source rows; 112 batch outputs / 1896 rows with 2196 unchanged tail values, 28 exact no-op batches, 84 blocked. Independent scalar/array validation, inverse mapping, native dialect check (11411 checks), exact typed output verification and 162 guard/control CLI invocations per engine. See verification/. Actual jq reproduces 4 synthetic rows. Run tests/fixtures.py in a fresh copy without existing example outputs (move examples aside first).
