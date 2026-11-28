# Testbench plan

1. Drive MMIO: BEGIN_LOAD → stream BIL1 → COMMIT_LOAD → RUN → read digests → RESET_ZEROIZE.
2. First vectors from bilkrnl `softcpu/PARITY.md`: `halt`, `budget_exceed`, `host_escape_e0`.
3. Prefer Verilator + cocotb; optional DPI link to `bil_isa.c` for differential STEP.

No TB checked in yet.
