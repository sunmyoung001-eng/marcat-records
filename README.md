# marcat-records

Daily probability records for the Nasdaq Composite, published before the US open. Each file in `records/` is written once and never edited.

Each forecast day also gets `opinions/<same name>.json`: short rule-based opinions from each Cat and a MasterCat summary, written once before the open. Only 기준Cat and 변동Cat change the forecast numbers; the other Cats are reference opinions.
`news/latest.json` holds the newest day's main headlines (title, outlet, time and link only), picked by fixed rules; it is replaced each day and is not part of the forecast record.
Git history is the audit trail: a record's commit time is its publication time.

Records are model output only. Nothing here is investment advice.
