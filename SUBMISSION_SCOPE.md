# VitaLedger contracts submission scope

The default Cargo workspace intentionally contains the verified root `Contracts` package plus `shared` and `ttl-config` dependencies.

The root contract provides the focused healthcare registry and appointment flow used for the submission, with its test suite covering registration, authorization, admin transfer, and appointment lifecycle behavior.

The other contract directories remain in the repository as legacy source. They are excluded from the default workspace because the inherited tree contains unresolved merge artifacts and incompatible cross-contract APIs. They must not be presented as part of the verified submission surface until migrated and tested independently.
