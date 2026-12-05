# Crozier runtime findings

These findings were recorded against CK3 1.20.0.3 in October 2026. They cover the tested contracts, not all new-game, succession or save-migration behavior. Read the installed schemas and current callers before adapting them.

## Custom theocratic government

`common/religion/religion_types/_religion_types.info` places `theocracy_government_type` inside the religion definition's `defaults` block. Native Christianity provides a caller in `00_christianity.txt`.

In the tested custom government, a faith-level assignment did not select the government. The religion-level mapping corrected all seven starting rulers and survived cold loading. This result does not establish ordinary ruler creation or later succession. Verify those paths separately when the mod supports them. A religion-level mapping also affects its other faiths, so account for that boundary before using it.

## Task-contract initialization

`common/task_contracts/_task_contracts.info` distinguishes `on_create`, `on_accepted` and `on_completed`. In the tested custom mission, `on_create` did not inherit the caller's saved applicant scope. Initialize the contract returned through `create_task_contract`'s `save_scope_as` before acceptance checks need that state:

```
save_scope_as = my_applicant
create_task_contract = {
    task_contract_type = my_contract
    task_contract_tier = 1
    task_contract_employer = scope:my_employer
    location = scope:my_destination
    save_scope_as = my_new_contract
}
scope:my_new_contract = {
    set_variable = { name = my_applicant_ref value = scope:my_applicant }
}
```

Supply valid employer and destination scopes and a defined contract type before this fragment. Store any institutional reference on the returned contract as well. The mission's completion, cancellation and treasury checks passed, but a survey journey was not sampled. Do not use the successful creation fixture as proof of travel completion.

The native county iterator used by that survey supplied landed titles, not provinces. Save the caller explicitly before iteration and use `title_province` where a province or location is required. Verify the current iterator's exact scope contract in `script_docs` rather than relying on its name.

## Two domicile objects

A character simultaneously owned a personal domicile and a regional institutional domicile. Cold save/reload retained both. The character's `domicile` getter selected the personal object; the regional title's `title_domicile` selected the institutional object. Both actual HUD buttons opened the correct building window. Leaving and rejoining the institution retained the exact personal object.

Store or resolve the intended title before targeting an institutional building or project. A generic character domicile lookup can select another valid property. Office succession, ancestral succession and Great Project construction against the institutional object remained unverified in this record.

## Native balances and institution-specific credit

The tested native Merit balance received passive imperial income. It could not represent completed service for one institution without mixing unrelated income into that record. An independent ledger per institution preserved each service record through a departure and return; its cold-loaded display passed. Keep the native balance separate when the requested system also uses its native benefits.
