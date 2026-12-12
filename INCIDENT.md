# PA4 - Pipeline Incident Audit

Seed: 18

## Fault 1: Incorrect uptime percentage

Symptom: The uptime function returned 1.0 instead of 100.0 when all devices were up.

Cause: The function returned a decimal ratio instead of a percentage.

Fix: In linkwatch.py, I multiplied the division result by 100 before rounding.

Prevent: Run automated unit tests to verify percentage calculations before merging code.
