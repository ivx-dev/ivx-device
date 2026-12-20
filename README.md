# ivx-device
Hardware design, CAD, schematics, BOM and assembly

## M0 inventory

[Prototype BOM](bom/prototype.csv) transcribes [IVX-DEV v0.3 §03](https://github.com/ivx-dev/ivx-docs/blob/1a5bb29e74c4acdc362b3057d0e99ca6edbacbb1/design/IVX-DEV/IVX_Device_Design_v0.3.md).
Run `scripts/ci host` to reconcile historical line totals. Ordered status is
historical. Receipt, electrical fit and operation remain unverified.

Pi 4 is a second development host outside the quoted subtotal. Its board
revision and availability are unknown. Protected power, enclosure, harness,
cooling, acoustic gaskets, antenna, USB hub and audio output need measured
specification and costing. No camera or hazard-control integration is planned.

For each board record its inventory identifier, firmware, image digest, wiring,
supply limits, measured temperatures, USB topology and the per-row observations.
Use separate PLT-T01–03 records for Pi 4 and Q6A. Keep device serial numbers out
of public logs. The cluster and vehicle hazard controls remain independent.
