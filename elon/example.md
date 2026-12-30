# Example lab result

Fictional trial with synthetic weekly reports. One reviewer ran both passes.

**Retain the receipt check.** The report owner uses it to stop duplicate deliveries after a retry.

- **Prediction** — Sending directly after approval would save a lookup. A timeout after delivery could cause a second send.
- **Baseline** — One test report, one simulated timeout, one delivery. The check caught a deliberately duplicated delivery.
- **Trial** — Removing the lookup produced two deliveries. Restoring it brought the count back to one. No savings proved.

**Next decision** — Test combining the lookup with the approval record in a fixture. Keep approval mandatory. Revert to separate records if retry or audit checks fail.
