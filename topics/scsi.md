# SCSI and SASI

Buses, controllers and targets on `nscsi` (`machine/nscsi_bus.h`, `machine/nscsi_hle.h`, `bus/nscsi/`), the only SCSI implementation since the legacy one was removed in 2026-11. mame-review has no SCSI rule; general device rules apply (D-1 finders, D-3/D-5 layout, D-7 signals, C-2 saving).

## TL;DR

- Use `NSCSI_BUS` with one `NSCSI_CONNECTOR` per free ID, filled from `default_scsi_devices` (`mac_scsi_devices` on Apple).
- Attach a controller chip with `set_external_device(7, m_ctrl)`. It is a sibling of the bus, not a connector option.
- A host with discrete SASI/SCSI logic implements `nscsi_device_interface` itself and drives `m_scsi_bus->ctrl_w`/`data_w`.
- An HLE target derives from `nscsi_full_device` (or `nscsi_harddisk_device`/`nscsi_cdrom_device`), overrides `scsi_command()`, and is added to `default_scsi_devices`.
- An error is `SS_CHECK_CONDITION` plus sense data (`report_condition`, `report_bad_cmd`), never an error code as the status byte.

## Rules

### The bus in machine configuration

**Do**

```cpp
	NSCSI_BUS(config, m_scsibus);                    // required_device<nscsi_bus_device> m_scsibus; tag "scsi"
	NSCSI_CONNECTOR(config, "scsi:0", default_scsi_devices, "harddisk");
	NSCSI_CONNECTOR(config, "scsi:1", default_scsi_devices, nullptr);
	// ... one connector per free ID, "scsi:2" … "scsi:6"
	WD33C93A(config, m_wdc, 28.37516_MHz_XTAL / 4);  // the controller is a sibling, not a card
	m_scsibus->set_external_device(7, m_wdc);
	m_wdc->irq_cb().set(m_irq, FUNC(input_merger_any_high_device::in_w<0>));
	m_wdc->drq_cb().set(m_dmac, FUNC(amiga_dmac_device::sdreq_w));
```

The connector tag is `bus:ID`. A card's full tag is `bus:ID:option`, as in `"scsi:0:harddisk"`. For a fixed drive, pass `true` as the last connector argument. To route a CD-ROM's CDDA audio or configure a drive, call `.option_set("cdrom", NSCSI_CDROM_APPLE).machine_config([] (device_t *device) { … })` on its connector (`apple/mac128.cpp`). A controller inside a PCI or bus card is reached during configuration through a `lookup()` accessor (`ncr.scripts()` in `be/bebox.cpp`; see object-finders).

**Legacy forms**:
- `SCSI_PORT(config, m_sasibus)` with `req_handler()`…`io_handler()` into `INPUT_BUFFER`/`OUTPUT_LATCH` and `set_slot_device(1, "harddisk", S1410, DEVICE_INPUT_DEFAULTS_NAME(SCSI_ID_0))` — the `bus/scsi` API, removed in `d4ea83f8eae`.
- A controller chip as a connector option: `NSCSI_CONNECTOR(config, "scsi:7").option_set("ncr5380", NCR5380).machine_config(…)` or `option_add_internal`. This no longer compiles: the controller chips in `machine/` were de-slotted, and only `nscsi_full_device`, `nscsi_cb` and LLE drives still implement `nscsi_slot_card_interface`.
- `MCFG_NSCSI_BUS_ADD`/`MCFG_NSCSI_ADD`, still shown in `nscsi.rst`.

**Since**: `nscsi` `d37f1bb316e` (2012-02-09); `set_external_device` `52ec86b8557` (2026-03-02, Olivier Galibert) and de-slotting `05d5c9adb5d`, `e65be1e9dea`, `77a3902b975` (2026-03-02/03); legacy SCSI removed `d4ea83f8eae` (2026-11-02, R. Belmont)
**Evidence**: [T1] `src/devices/machine/nscsi_bus.h` — `set_external_device(int id, T &&tag)`; `nscsi_connector` accepts only `nscsi_slot_card_interface`; [T3] the de-slotting commits; [T2] `docs/source/techspecs/nscsi.rst` — deviation: its configuration section predates both devcb3 and external devices; [T5] 15 of the 18 files added in the last year that create an `NSCSI_BUS` use `set_external_device`
**Key symbols**: `NSCSI_BUS`, `NSCSI_CONNECTOR`, `nscsi_bus_device`, `set_external_device`, `default_scsi_devices`, `mac_scsi_devices`

### A controller or discrete-logic host

**Do**

```cpp
class acme_sasi_device : public device_t, public nscsi_device_interface, public device_isa8_card_interface
// constructor: device_t(…), nscsi_device_interface(mconfig, *this), …, m_sasibus(*this, "sasi")
void acme_sasi_device::device_add_mconfig(machine_config &config)
{
	NSCSI_BUS(config, m_sasibus);
	NSCSI_CONNECTOR(config, "sasi:0", default_scsi_devices, "s1410");
	m_sasibus->set_external_device(7, *this);
}
u8 acme_sasi_device::status_r()
{
	u32 const ctrl = m_scsi_bus->ctrl_r();
	return (BIT(ctrl, 5) << 7) | ((ctrl & S_PHASE_MASK) << 4) | (BIT(ctrl, 3) << 3);  // REQ, I/O-C/D-MSG, BSY
}
void acme_sasi_device::ctrl_w(u8 data)
{
	m_scsi_bus->ctrl_w(m_scsi_refid, (BIT(data, 7) ? S_SEL : 0) | (BIT(data, 5) ? S_RST : 0), S_SEL | S_RST);
}
```

`ctrl_w(refid, value, mask)` changes only the masked lines, and the bus ORs together what every device drives. To be called back when lines change instead of polling, override `scsi_ctrl_changed()` and pick the lines with `m_scsi_bus->ctrl_wait(m_scsi_refid, lines, mask)` (`machine/ncr5380.cpp`). A controller chip uses the same base list without a card interface: `class ncr5380_device : public device_t, public nscsi_device_interface`.

**Legacy forms**: `NSCSI_CONNECTOR(config, "sasi:7", default_scsi_devices, "scsicb", true).option_add_internal("scsicb", NSCSI_CB)`, then `m_sasi->req_r()`/`ack_w()` through `nscsi_callback_device`. 20 hosts still use it, including the 2026-11 conversions (`visual/v1050.cpp`, `rm/rmnimbus.cpp`). It isn't deprecated, but Olivier Galibert, the bus author, removed it from `a2bus/sider.cpp` (`7ec9aa81e1c`) and `lux4105` (`dfcd3c48ad9`).
**Since**: `7ec9aa81e1c` (2026-03-02)
**Evidence**: [T1] `nscsi_bus.h` `nscsi_device_interface` (`S_*`, `m_scsi_bus`, `m_scsi_refid`); [T2] `nscsi.rst` § Creating a new SCSI device using nscsi_device; [T3] `7ec9aa81e1c`
**Key symbols**: `nscsi_device_interface`, `scsi_ctrl_changed`, `ctrl_w`, `data_w`, `ctrl_r`, `data_r`, `ctrl_wait`, `S_PHASE_MASK`, `nscsi_callback_device`, `NSCSI_CB`

### An HLE target

**Do**

```cpp
class nscsi_acme_hd_device : public nscsi_harddisk_device
{
public:
	nscsi_acme_hd_device(machine_config const &mconfig, char const *tag, device_t *owner, u32 clock = 0);
protected:
	virtual void scsi_command() override;
	virtual bool scsi_command_done(u8 command, u8 length) override;
private:
	enum : u8 { SC_DRIVE_DIAGNOSTICS = 0xe3 };   // vendor command
};
nscsi_acme_hd_device::nscsi_acme_hd_device(machine_config const &mconfig, char const *tag, device_t *owner, u32 clock) :
	nscsi_harddisk_device(mconfig, NSCSI_ACME_HD, tag, owner, clock)
{
}
bool nscsi_acme_hd_device::scsi_command_done(u8 command, u8 length)
{
	return ((command >> 5) >= 6) ? (length == 6) : nscsi_harddisk_device::scsi_command_done(command, length);   // vendor groups: 6-byte CDBs
}
void nscsi_acme_hd_device::scsi_command()
{
	switch (m_scsi_cmdbuf[0])
	{
	case SC_DRIVE_DIAGNOSTICS:
		scsi_status_complete(SS_GOOD);
		break;
	default:
		nscsi_harddisk_device::scsi_command();   // the standard set, sense handling included
		break;
	}
}
```

- **Data and status**: queue data phases with `scsi_data_in(buf, size)`/`scsi_data_out(buf, size)`, then finish with `scsi_status_complete(SS_GOOD)`. Serve your own buffer ids from `scsi_get_data(int id, int pos)`/`scsi_put_data(...)` and pass other ids to the base.
- **Errors**: an error is `SS_CHECK_CONDITION` with the sense data set. `report_condition(key, code)`, `report_bad_cmd(cmd)` and the other `report_*` helpers do both. Never send an error code as the status byte (`s1410.cpp`, fixed in `da991d92958`).
- **Registration**: add the option to `default_scsi_devices` (`bus/nscsi/devices.cpp`).
- **LLE drives**: a drive with its own MCU and controller chip is `device_t, nscsi_slot_card_interface(mconfig, *this, "scsic")`, naming the chip's tag (`cw7501.cpp`).
- **Clock**: targets are clock-less, so `clock = 0` is right (D-5).

**Legacy forms**: `scsihle_device` subclasses with `ExecCommand()`/`ReadData()`/`WriteData()`, plugged in as `SCSI_PORT_DEVICE` cards; `t10sbc` as the legacy disk base (removed). `t10mmc`/`t10spc` survive for ATAPI drives (`bus/ata`), not as a base for SCSI targets.
**Since**: `nscsi_full_device` established; the remaining legacy-only targets were ported in `858069f3240` (2026-11-01, R. Belmont: ACB-4070, OMTI 5100, D9060, CDU-76S)
**Evidence**: [T1] `src/devices/machine/nscsi_hle.h` — protected `scsi_command`, `scsi_command_done`, `scsi_data_in`/`scsi_data_out`, `report_*`; [T1] `nscsi_hle.cpp` `report_condition` sets the sense data and completes with `SS_CHECK_CONDITION`; [T2] `nscsi.rst` § nscsi_full_device; [T5] 10 HLE targets in files added in the last year
**Key symbols**: `nscsi_full_device`, `nscsi_harddisk_device`, `nscsi_cdrom_device`, `scsi_command`, `scsi_command_done`, `scsi_data_in`, `scsi_data_out`, `scsi_status_complete`, `scsi_get_data`, `scsi_put_data`, `report_condition`, `m_scsi_cmdbuf`, `nscsi_slot_card_interface`

## Superseded

- Legacy SCSI (`bus/scsi`: `SCSI_PORT`, `scsihle`, `legscsi`, `t10sbc`): superseded by `nscsi`, removed in `d4ea83f8eae` (2026-11-02).
- Controller chips as `NSCSI_CONNECTOR` options: superseded by `set_external_device` in `52ec86b8557` (2026-03-02).

## Examples

- `src/devices/bus/amiga/cpuslot/a590.cpp` @ `d066f161341`: a card that owns an `NSCSI_BUS`, attaches its WD33C93A with `set_external_device(7, m_wdc)`, and merges the controller's IRQ with another source. Deviation: on-card RAM is `make_unique_clear` + `save_pointer` rather than a `memory_share_creator` (D-6).
- `src/devices/bus/nscsi/acb4070.cpp` @ `da991d92958`: R. Belmont's HLE target on `nscsi_harddisk_device`. It handles vendor CDBs in `scsi_command_done`, uses its own buffer ids in `scsi_get_data`/`scsi_put_data`, saves state in `device_start` after calling the base, and passes everything else up.
