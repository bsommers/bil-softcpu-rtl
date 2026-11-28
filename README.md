# bil-softcpu-rtl

Out-of-tree SoftISA + MMIO RTL for [bilkrnl](https://github.com/nonont1010/bilkrnl). **Not** part of bilkrnl stock `verify.sh`.

## Contracts (source of truth in bilkrnl)

| Doc | Role |
|-----|------|
| [`docs/SOFTISA.md`](https://github.com/nonont1010/bilkrnl/blob/main/docs/SOFTISA.md) | Opcode / machine model |
| [`softcpu/DEVICE.md`](https://github.com/nonont1010/bilkrnl/blob/main/softcpu/DEVICE.md) | 64 KiB MMIO map, STATUS/CMD |
| [`softcpu/PARITY.md`](https://github.com/nonont1010/bilkrnl/blob/main/softcpu/PARITY.md) | Digest goldens |
| [`softcpu/qemu/bil_isa.c`](https://github.com/nonont1010/bilkrnl/blob/main/softcpu/qemu/bil_isa.c) | Reference 1C SoftISA body to port from |
| [`docs/roadmap/1d-fpga.md`](https://github.com/nonont1010/bilkrnl/blob/main/docs/roadmap/1d-fpga.md) | Milestone plan |

See [`CONTRACTS.md`](CONTRACTS.md) for the pinned bilkrnl revision.

## Layout

```text
rtl/     SoftISA core + MMIO + SHA-256 (stubs today)
tb/      Verilator/cocotb + PARITY fixtures (planned)
sim/     sim build
synth/   Yosys/nextpnr or vendor (later)
docs/    bus / board / HW_CAPS notes
```

## Status

Scaffold only. Next: SV SoftISA step FSM matching `bil_isa.c`, then Verilator TB against PARITY `halt` / `host_escape_e0`.

## License

GPL-3.0-or-later (aligned with bilkrnl) unless a board BSP forces otherwise — record exceptions in `docs/`.
