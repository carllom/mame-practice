# PCI

PCI cards, on-board functions, host bridges and system wiring on the current bus (`machine/pci.h`, `bus/pci/pci_slot.h`), the only PCI implementation since legacy PCI was removed in 2026-11. mame-review has no PCI rule; general device rules apply (D-1 finders, D-3/D-5 layout, D-6 maps, C-2 saving).

## TL;DR

- A card derives from `pci_card_device`. Call `set_ids` in the constructor, `add_map` (one call per BAR) and set `intr_pin` in start, and set `command`/`status` and call `remap_cb()` in reset.
- Extend configuration space by overriding `config_map` and calling the base first. Raise INTA with `irq_pin_w(0, state)`.
- An on-board function derives from `pci_device` and is tagged `"pci:DD.F"`. A host bridge derives from `pci_host_device`.
- A system is `PCI_ROOT(config, "pci")`, the host at `"pci:00.0"`, functions at `"pci:DD.F"`, and `PCI_SLOT(config, "pci:N", pci_cards, dev, a, b, c, d, dflt)`.

## Rules

### A PCI card or function

**Do**

```cpp
acme_nic_device::acme_nic_device(machine_config const &mconfig, char const *tag, device_t *owner, u32 clock) :
	pci_card_device(mconfig, ACME_NIC, tag, owner, clock)
{
	set_ids(0x1234'5678, 0x01, 0x020000, 0x1234'0001);   // vendor:device, revision, class (Ethernet), subsystem
}
void acme_nic_device::device_start()
{
	pci_card_device::device_start();
	add_map(0x100, M_IO, FUNC(acme_nic_device::regs_map));    // BAR0
	add_map(0x1000, M_MEM, FUNC(acme_nic_device::regs_map));  // BAR1
	intr_pin = 1;                                             // INTA#
}
void acme_nic_device::device_reset()
{
	pci_card_device::device_reset();
	command = 0;
	status = 0x0200;   // medium DEVSEL timing
	remap_cb();
}
void acme_nic_device::config_map(address_map &map)
{
	pci_card_device::config_map(map);
	map(0x40, 0x43).rw(FUNC(acme_nic_device::pmcsr_r), FUNC(acme_nic_device::pmcsr_w));   // device-specific
}
```

- **Configuration space**: override `config_map` entries only for registers the chip implements, and call the base first.
- **Bus mastering**: go through `get_pci_busmaster_space()`. To install anything beyond the BARs (VGA legacy ranges, the I/O space for a DMA engine), override `map_extra(...)`. The default `map_device` installs the BARs, then calls `map_extra`, then maps the expansion ROM; a bridge or host, whose `map_device` skips its own BARs, installs them with `map_bars(...)` from `map_extra` (`machine/mv6436x.cpp`).
- **On-board functions**: derive from `pci_device`. A `pci_card_device` placed directly at `"pci:DD.F"` takes its IRQ from `set_irq_map(n)` (`be/bebox.cpp`).
- **Host bridges**: derive from `pci_host_device`, call `set_spaces(memory, io)` in start and set the `memory_window_*`/`io_window_*` members (`machine/k033906.cpp`, converted in `ce12c0474a7`). They report a type 0 header without an override.

**Legacy forms**: `PCI_BUS_LEGACY(config, "pcibus", 0, 0)` with `set_device(n, FUNC(x::pci_r), FUNC(x::pci_w))` and per-driver `pci_r(int function, int reg, u32 mem_mask)` configuration decoders; the `bus/lpci` northbridge and southbridge devices (legacy `i82371sb`, `i82439tx`). All were removed in `cabb909b380`. A `config_map` entry that merges `mem_mask` into `address_base_w` by hand: it takes `mem_mask` itself since `ca2f4d16d17`. A `header_type_r` override returning 0 in a host bridge, dropped in `fc81fbe1caa`.
**Since**: current PCI `f975ef079a1` (2014-11-03, Olivier Galibert); legacy PCI removed `cabb909b380` (2026-11-03, Miodrag Milanović); `map_bars` `ca2f4d16d17` (2026-11-15, Dirk Best); host header type `fc81fbe1caa` (2026-11-07, Miodrag Milanović)
**Evidence**: [T1] `src/devices/machine/pci.h` — `set_ids`, protected `add_map`, `M_IO`/`M_MEM`/`M_PREF`, `remap_cb`, `map_extra`; [T1] `src/devices/bus/pci/pci_slot.h` — `pci_card_device::irq_pin_w`, `set_irq_map`; [T3] `6df80b69e1e` (`bus/pci/ncr53c810.cpp`); [T5] 13 PCI device classes in files added in the last year
**Key symbols**: `pci_device`, `pci_card_device`, `pci_host_device`, `set_ids`, `add_map`, `config_map`, `remap_cb`, `map_extra`, `map_bars`, `irq_pin_w`, `set_irq_map`, `intr_pin`, `set_spaces`, `get_pci_busmaster_space`

### A PCI system

**Do**

```cpp
	PCI_ROOT(config, "pci");
	I82439HX(config, "pci:00.0", "maincpu", 256*1024*1024);   // host bridge: device 0, function 0
	I82371SB_ISA(config, "pci:07.0", "maincpu");               // functions are "pci:DD.F", DD in hex
	I82371SB_IDE(config, "pci:07.1", "maincpu");
	PCI_SLOT(config, "pci:1", pci_cards, 15, 0, 1, 2, 3, nullptr);   // device 15; INTA–D to root pins 0–3
	PCI_SLOT(config, "pci:2", pci_cards, 16, 1, 2, 3, 0, nullptr);   // next slot rotates the pins
```

The root finds its devices by tag: children tagged `:DD.F` are functions, and each `PCI_SLOT` supplies its card at device number `slot`. Any other child is logged as unhandled. A system with no southbridge to route interrupts gives the root `set_pin_mapper(pci_pin_mapper(*this, FUNC(x::map_pin)))` and `set_irq_handler(pci_irq_handler(*this, FUNC(x::pci_irq_w)))`. The card lists are `pci_cards` and `agp_cards` (`bus/pci/pci_slot.cpp`).
**Legacy forms**: `PCI_BUS_LEGACY` with a driver-side `pci_bus_legacy_device` lookup.
**Since**: as above
**Evidence**: [T1] `src/devices/machine/pci.cpp` `find_functions`; [T1] `pci_slot.h` constructor `(…, opts, slot, irqa, irqb, irqc, irqd, dflt)`; [T5] 16 systems with `PCI_ROOT` in files added in the last year
**Key symbols**: `PCI_ROOT`, `PCI_SLOT`, `pci_cards`, `agp_cards`, `set_pin_mapper`, `set_irq_handler`, `find_functions`

## Superseded

- Legacy PCI (`PCI_BUS_LEGACY`, `bus/lpci`, `machine/lpci`): superseded by `machine/pci.h`, removed in `cabb909b380` (2026-11-03).

## Examples

- `src/devices/bus/pci/ncr53c810.cpp` @ `ca2f4d16d17`: R. Belmont's `pci_card_device` with two BARs over one register map, `config_map` overrides that call the base, bus-master reads through `get_pci_busmaster_space()`, and a `lookup()` accessor so `be/bebox.cpp` can attach its SCRIPTS core to an `NSCSI_BUS` (scsi topic).
- `src/mame/pc/pcipc.cpp` @ `e1ff15862c4`: an Intel 430HX PC. The host and southbridge functions sit at `"pci:00.0"`/`"pci:07.x"`, there are four `PCI_SLOT`s with rotated interrupt pins, and ISA slots hang off `"pci:07.0:isabus"`. The southbridge's PIC supplies the CPU's IRQ vector (`set_irq_acknowledge_callback("pci:07.0:pic8259_master", …)`).
