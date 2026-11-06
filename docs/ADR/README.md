# Architecture Decision Records

This directory records the technical decisions made for the
`maximize-new-windows` extension, using a lightweight ADR format
(Context / Decision / Consequences).

## Index

| ID                                                  | Title                                      | Status             |
| --------------------------------------------------- | ------------------------------------------ | ------------------ |
| [0001](0001-maximize-on-first-frame.md)             | Maximize on first-frame, deferred via idle | Accepted           |
| [0002](0002-gnome-49-maximize-api-change.md)        | Handle the GNOME 49 maximize API change    | Accepted           |
| [0003](0003-maximize-existing-windows-on-enable.md) | Maximize existing windows on enable        | Accepted           |
| [0004](0004-uuid-namespace.md)                      | Use `@VitalyOstanin` as the uuid namespace | Accepted           |
| [0005](0005-resource-cleanup-on-disable.md)         | Track and release all resources on disable | Accepted           |
| [0006](0006-support-gnome-45-to-50.md)              | Declare and verify support for GNOME 45-50 | Superseded by 0007 |
| [0007](0007-support-gnome-45-to-51.md)              | Declare and verify support for GNOME 45-51 | Accepted           |
