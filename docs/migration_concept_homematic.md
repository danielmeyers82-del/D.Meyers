# Migration Concept: homematic → homematicip_local

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Current State Analysis](#2-current-state-analysis)
3. [Migration Scenarios](#3-migration-scenarios)
4. [Detection Strategy](#4-detection-strategy)
5. [Configuration Migration](#5-configuration-migration)
6. [Entity Unique ID Mapping](#6-entity-unique-id-mapping)
7. [User Flows](#7-user-flows)
8. [Technical Architecture](#8-technical-architecture)
9. [Repair Issue & Flow Design](#9-repair-issue--flow-design)
10. [Edge Cases & Error Handling](#10-edge-cases--error-handling)
11. [Open Questions](#11-open-questions)
12. [Implementation Phases](#12-implementation-phases)

---

## 1. Executive Summary

The old `homematic` integration in Home Assistant core is a YAML-based integration using
the `pyhomematic` library. The `homematicip_local` integration is a modern, config-flow-based
custom integration using the `aiohomematic` library. Both can connect to the same CCU hardware
(CCU2, CCU3, RaspberryMatic, etc.) via XML-RPC.

**Goal:** Provide an automated migration path from the old `homematic` integration to
`homematicip_local`, including:

- Configuration migration (YAML → config entry via import source)
- Entity migration (preserve entity_id, history, automations, dashboards)
- User-friendly repair flow with accept/decline options
- Detection of duplicate setups (warning only)

**Key Constraint:** The old integration has no config entries (pure YAML), so entities in
the entity registry have `config_entry_id = None` and `platform = "homematic"`.

**Key Enabler:** Home Assistant provides `async_update_entity_platform()` in the entity
registry, specifically designed for migrating entities between integrations. It can change
`platform`, `unique_id`, `config_entry_id`, and `device_id` in a single call. However,
the entity **must be unloaded** (old integration not running). This requires a two-phase
migration with one restart.

---

## 2. Current State Analysis

### 2.1 Old homematic Integration

**Domain:** `homematic`
**Library:** `pyhomematic` (v0.1.77)
**Configuration:** `configuration.yaml` only (no config flow)

#### YAML Configuration Schema

```yaml
homematic:
  interfaces:
    rf:                          # User-defined interface name
      host: 192.168.1.100       # CCU IP/hostname
      port: 2001                # XML-RPC port (default: 2001)
      resolvenames: json        # Name resolution method
      jsonport: 80              # JSON-RPC port
      username: Admin
      password: secret
      callback_ip: 192.168.1.50
      callback_port: 8300
      ssl: false
      verify_ssl: false
    ip:                          # Second interface (same CCU, different port)
      host: 192.168.1.100
      port: 2010
      resolvenames: json
      jsonport: 80
      username: Admin
      password: secret
  hosts:
    ccu:                         # Hub definition (for system variables)
      host: 192.168.1.100
      username: Admin
      password: secret
  local_ip: 192.168.1.50        # Callback server bind address
  local_port: 8300              # Callback server port
```

#### Key Configuration Characteristics

| Property | Description |
|----------|-------------|
| `interfaces` | Dict of user-named interfaces, each with host/port/credentials |
| `hosts` | Dict of hubs for system variable access |
| `local_ip` / `local_port` | Callback server settings |
| Multiple interfaces | Can point to same CCU on different ports (RF=2001, IP=2010, Wired=2000) |
| Multiple hosts | Typically one per CCU, used for sysvar/program access |

#### Standard Port Mapping (old → new)

| Interface Type | Old Port | New Interface Name |
|----------------|----------|--------------------|
| BidCos-RF | 2001 | `Interface.BIDCOS_RF` |
| HmIP-RF | 2010 | `Interface.HMIP_RF` |
| BidCos-Wired | 2000 | `Interface.BIDCOS_WIRED` |
| VirtualDevices | 9292 | `Interface.VIRTUAL_DEVICES` |
| CUxD | 8701 | `Interface.CUXD` |
| Homegear | 2001 | `Interface.BIDCOS_RF` (same port) |

#### Unique ID Generation (Old)

```python
def _create_ha_id(name, channel, param, count):
    """Generate a unique entity id."""
    if count == 1 and param is None:
        return name                         # "NEQ0123456"
    if count > 1 and param is None:
        return f"{name} {channel}"          # "NEQ0123456 2"
    if count == 1 and param is not None:
        return f"{name} {param}"            # "NEQ0123456 TEMPERATURE"
    if count > 1 and param is not None:
        return f"{name} {channel} {param}"  # "NEQ0123456 2 TEMPERATURE"

# unique_id property replaces spaces with underscores:
@property
def unique_id(self):
    return self._unique_id.replace(" ", "_")
```

**Resulting unique_id patterns:**

| Scenario | Raw ID | Stored unique_id |
|----------|--------|------------------|
| Single channel, no param | `NEQ0123456` | `NEQ0123456` |
| Multi channel, no param | `NEQ0123456 2` | `NEQ0123456_2` |
| Single channel, with param | `NEQ0123456 TEMPERATURE` | `NEQ0123456_TEMPERATURE` |
| Multi channel, with param | `NEQ0123456 2 TEMPERATURE` | `NEQ0123456_2_TEMPERATURE` |

**Important:** The `name` passed to `_create_ha_id` for the unique_id is `key`, which is
the **device address** (e.g., `NEQ0123456`, `00021BE9957782`). This is NOT the friendly
name.

#### Entity Registration

- Entities have `platform = "homematic"` in the entity registry
- Entities have `config_entry_id = None` (YAML-based, no config entries)
- Entity states are stored with `entity_id` like `sensor.living_room_temperature`
- Historical data (statistics, logbook) is tied to `entity_id`

#### Supported Platforms

| Platform | Entity Types |
|----------|-------------|
| `switch` | 24 device classes (Switch, IPSwitch, etc.) |
| `light` | 8 device classes (Dimmer, IPDimmer, etc.) |
| `cover` | 7 device classes (Blind, IPKeyBlind, etc.) |
| `binary_sensor` | 33 device classes + battery entities |
| `climate` | 10 device classes (Thermostat, IPThermostat, etc.) |
| `sensor` | 57 device classes |
| `lock` | 1 device class (KeyMatic) |

### 2.2 homematicip_local Integration

**Domain:** `homematicip_local`
**Library:** `aiohomematic` (v2026.2.1)
**Configuration:** Config flow (config entries)

#### Config Entry Data Structure

```python
entry.data = {
    "instance_name": "CCU3",
    "host": "192.168.1.100",
    "username": "Admin",
    "password": "secret",
    "tls": False,
    "verify_tls": False,
    "json_port": 80,
    "callback_host": "192.168.1.50",
    "callback_port_xml_rpc": None,       # Auto-assigned
    "interface": {
        "HmIP-RF":          {"port": 2010},
        "BidCos-RF":        {"port": 2001},
        "BidCos-Wired":     {"port": 2000},
        "VirtualDevices":   {"port": 9292, "path": "/groups"},
    },
    "advanced_config": { ... },
}
```

**Config entry unique_id:** CCU serial number (obtained via JSON-RPC system info query).

#### Unique ID Generation (New)

From aiohomematic's `generate_unique_id()`:

```python
def generate_unique_id(*, config_provider, address, parameter=None, prefix=None):
    unique_id = address.replace(":", "_").replace("-", "_")
    if parameter:
        unique_id = f"{unique_id}_{parameter}"
    if prefix:
        unique_id = f"{prefix}_{unique_id}"
    # Special addresses get central_id prefix
    if is_special_address(address):
        return f"{config_provider.config.central_id}_{unique_id}".lower()
    return unique_id.lower()
```

Then in the entity:

```python
self._attr_unique_id = f"homematicip_local_{data_point.unique_id}"
```

**Resulting unique_id patterns:**

| Input | data_point.unique_id | Entity unique_id |
|-------|---------------------|------------------|
| addr=`NEQ0123456:1`, param=`STATE` | `neq0123456_1_state` | `homematicip_local_neq0123456_1_state` |
| addr=`NEQ0123456:2`, param=`TEMPERATURE` | `neq0123456_2_temperature` | `homematicip_local_neq0123456_2_temperature` |
| addr=`VCU2128127:1`, param=`LEVEL` | `vcu2128127_1_level` | `homematicip_local_vcu2128127_1_level` |

**Critical difference:** The new integration **always** includes the channel number as part
of the address (e.g., `NEQ0123456:1`) and **always** includes the parameter name. The old
integration conditionally omits both.

### 2.3 Key Differences Summary

| Aspect | Old `homematic` | New `homematicip_local` |
|--------|----------------|------------------------|
| Config method | YAML | Config flow / config entry |
| Config entry | None | One per CCU |
| Unique ID composition | `{addr}[_{ch}][_{param}]` (uppercase) | `homematicip_local_{addr}_{ch}_{param}` (lowercase) |
| Channel in unique_id | Only if count > 1 | Always present |
| Parameter in unique_id | Only if param is not None | Always present |
| Case | Original case (uppercase) | Always lowercase |
| Domain prefix | None | `homematicip_local_` |
| Library | pyhomematic | aiohomematic |
| Entity platform | `homematic` | `homematicip_local` |
| Config entry on entity | None | Present |

---

## 3. Migration Scenarios

### Scenario A: Simple Migration (No Existing homematicip_local Entry)

**Condition:** Old `homematic` YAML config exists AND no `homematicip_local` config entry
exists for the same CCU host.

**Action:** Offer full migration (config + entity IDs).

### Scenario B: Duplicate Setup Detected

**Condition:** Old `homematic` YAML config exists AND a `homematicip_local` config entry
already exists for the same CCU (matched by host or serial).

**Action:** Create a **warning-only** repair issue. No entity migration is offered. The
repair issue informs the user that both integrations are configured for the same CCU and
recommends removing the old `homematic:` section from `configuration.yaml`. The user must
set up entities fresh with the existing `homematicip_local` integration.

### Scenario C: Multiple CCUs in Old Config

**Condition:** Old `homematic` YAML config has interfaces pointing to different hosts.

**Action:** Treat each unique host as a separate CCU. Offer migration for each one
individually. Each CCU gets its own config entry.

### Scenario D: User Declines Migration

**Condition:** User explicitly rejects the migration offer.

**Action:** Store a persistent "declined" flag. Do not show the migration offer again
unless the user resets it (e.g., via a service call or by removing the flag).

### Scenario E: Homegear Setup

**Condition:** Old config uses Homegear instead of CCU.

**Action:** Treated the same as a regular CCU. Homegear uses the same XML-RPC protocol
and standard ports. The migration proceeds normally.

---

## 4. Detection Strategy

### 4.1 When to Detect

Detection has two trigger points corresponding to the two migration phases:

**Phase 1 trigger — `async_setup_entry()`:** After the new integration has successfully
initialized and discovered devices. Checks for old YAML config and creates a repair issue
offering config migration (import). Also checks for duplicate setups (Scenario B).

**Phase 2 trigger — `async_setup_entry()`:** On subsequent startups (after the user removed
the old `homematic:` YAML config and restarted), checks for orphaned old entities in the
entity registry (platform="homematic", unloaded). If found and a matching config entry
exists, performs automatic entity migration.

### 4.2 How to Detect Old Configuration

**Option A: Check Entity Registry (Recommended)**

```python
ent_reg = er.async_get(hass)
old_entities = [
    entry for entry in ent_reg.entities.values()
    if entry.platform == "homematic"
]
```

This approach:
- Works even if the old integration is not currently loaded
- Works even if the YAML config has already been removed but entities remain
- Provides direct access to old unique_ids for mapping

**Option B: Check YAML Configuration**

```python
from homeassistant.helpers.reload import async_integration_yaml_config

old_config = await async_integration_yaml_config(hass, "homematic")
if old_config and "homematic" in old_config:
    homematic_config = old_config["homematic"]
    interfaces = homematic_config.get("interfaces", {})
    hosts = homematic_config.get("hosts", {})
```

This approach:
- Provides full connection details (host, port, credentials)
- Only works if the YAML config is still present
- Needed for configuration migration

**Recommended:** Use both approaches. Check entity registry first (to detect if migration
is needed), then parse YAML config (to extract connection settings for config entry
creation).

### 4.3 Matching Old Config to CCUs

Since the old integration doesn't store CCU serial numbers, we match by host IP/hostname:

```python
def _group_interfaces_by_host(interfaces: dict) -> dict[str, list]:
    """Group old interface configs by CCU host."""
    hosts: dict[str, list] = {}
    for iface_name, iface_config in interfaces.items():
        host = iface_config["host"]
        hosts.setdefault(host, []).append({
            "name": iface_name,
            "port": iface_config.get("port", 2001),
            "config": iface_config,
        })
    return hosts

def _check_existing_entry(hass, host: str) -> ConfigEntry | None:
    """Check if a homematicip_local entry already exists for this host."""
    for entry in hass.config_entries.async_entries("homematicip_local"):
        if entry.data.get("host") == host:
            return entry
    return None
```

### 4.4 Matching Old Entities to a Specific CCU

The old integration stores `ATTR_INTERFACE` on each entity's config dict, but this is the
user-defined interface name (like "rf", "ip"), not the host. Since entities in the entity
registry only store `unique_id`, `platform`, and `entity_id`, we cannot directly determine
which CCU an old entity belongs to.

**Solution:** After connecting to the CCU with the new integration, query all device
addresses. Then match old entity unique_ids (which start with the device address) against
the set of known device addresses for that CCU.

```python
def _extract_address_from_old_unique_id(unique_id: str) -> str:
    """Extract device address from old homematic unique_id."""
    # Unique ID format: ADDR[_CHANNEL][_PARAM]
    # Device addresses contain letters and digits (e.g., NEQ0123456, 00021BE9957782)
    # Channel is a single number
    # Param is all uppercase letters/underscores (e.g., TEMPERATURE, ACTUAL_TEMPERATURE)
    parts = unique_id.split("_")
    # The address is the first part (may contain hex characters)
    return parts[0]
```

---

## 5. Configuration Migration

### 5.1 Mapping Old Config to New Config Entry

```python
def _build_config_entry_data(
    *,
    old_interfaces: list[dict],
    old_host_config: dict | None,
    host: str,
) -> dict:
    """Build homematicip_local config entry data from old homematic config."""
    # Extract credentials from first interface or host config
    first_iface = old_interfaces[0]["config"]
    username = first_iface.get("username", "Admin")
    password = first_iface.get("password", "")
    ssl = first_iface.get("ssl", False)
    verify_ssl = first_iface.get("verify_ssl", False)
    json_port = first_iface.get("jsonport", 80)
    callback_ip = first_iface.get("callbackip")
    callback_port = first_iface.get("callbackport")

    # Override with host config if available
    if old_host_config:
        username = old_host_config.get("username", username)
        password = old_host_config.get("password", password)

    # Map old interface ports to new interface names
    interface_config = {}
    for iface in old_interfaces:
        port = iface["port"]
        new_interface = _map_port_to_interface(port)
        if new_interface:
            interface_config[new_interface] = {"port": port}

    return {
        "instance_name": f"CCU_{host.replace('.', '_')}",
        "host": host,
        "username": username,
        "password": password,
        "tls": ssl,
        "verify_tls": verify_ssl,
        "json_port": json_port if json_port != 80 else None,
        "callback_host": callback_ip,
        "callback_port_xml_rpc": callback_port,
        "interface": interface_config,
        "advanced_config": {},
    }


PORT_TO_INTERFACE = {
    2001: "BidCos-RF",
    2010: "HmIP-RF",
    2000: "BidCos-Wired",
    9292: "VirtualDevices",
    8701: "CUxD",
    # TLS variants
    42001: "BidCos-RF",
    42010: "HmIP-RF",
    42000: "BidCos-Wired",
    49292: "VirtualDevices",
}

def _map_port_to_interface(port: int) -> str | None:
    """Map old port number to new interface name."""
    return PORT_TO_INTERFACE.get(port)
```

### 5.2 Config Entry Creation via Import Source

The config migration uses the standard Home Assistant import source mechanism
(`context={"source": SOURCE_IMPORT}`). This follows HA conventions and enables the standard
"Detected configuration in configuration.yaml" notification.

The `config_flow.py` must implement an `async_step_import()` handler:

```python
# In config_flow.py
async def async_step_import(self, import_data: dict) -> FlowResult:
    """Handle import from old homematic YAML configuration."""
    # Validate connection to CCU
    system_info = await self._async_validate_connection(import_data)
    if system_info is None:
        return self.async_abort(reason="cannot_connect")

    # Set unique_id (CCU serial) to prevent duplicates
    await self.async_set_unique_id(system_info.serial)
    self._abort_if_unique_id_configured()

    # Create config entry
    return self.async_create_entry(
        title=import_data.get("instance_name", f"CCU {import_data['host']}"),
        data=import_data,
    )
```

The import flow is triggered from the repair flow after user acceptance:

```python
# In the repair flow, after user confirms migration
result = await hass.config_entries.flow.async_init(
    DOMAIN,
    context={"source": SOURCE_IMPORT},
    data=config_data,
)
```

### 5.3 Config Validation During Migration

Before creating the config entry, validate (in order):

1. **Credential consistency:** All interfaces for the same host must use the same
   username/password. **Block migration if credentials differ** — user must fix YAML first.
2. **Connection:** Can we reach the CCU at the given host?
3. **Credentials:** Are username/password valid?
4. **Interfaces:** Are the mapped interfaces available on this CCU?
5. **No duplicate:** Is there already a config entry for this CCU serial?

---

## 6. Entity Unique ID Mapping

### 6.1 The Mapping Challenge

The core challenge is that the old and new integrations use fundamentally different unique
ID schemes:

| Aspect | Old Format | New Format |
|--------|-----------|------------|
| Domain prefix | None | `homematicip_local_` |
| Case | Original (uppercase) | Always lowercase |
| Channel inclusion | Conditional (only if count > 1) | Always included |
| Parameter inclusion | Conditional (depends on platform) | Always included |
| Separator | `_` (from space replacement) | `_` (from `:` and `-` replacement) |

**Example - same physical entity:**

```
Old:  NEQ0123456_2_TEMPERATURE
New:  homematicip_local_neq0123456_2_temperature
       ↑ prefix          ↑ lowercase
```

**Problematic cases:**

```
Old:  NEQ0123456              (switch, single channel, no param)
New:  homematicip_local_neq0123456_1_state
       ↑ prefix          ↑ channel added  ↑ param added

Old:  NEQ0123456_TEMPERATURE  (sensor, single channel, param present)
New:  homematicip_local_neq0123456_1_temperature
       ↑ prefix          ↑ channel added  ↑ lowercase
```

### 6.2 Mapping Strategy

The mapping cannot be done by pure string transformation because:

1. The old unique_id may lack the channel number
2. The old unique_id may lack the parameter name
3. The platform (domain) may differ between old and new

**Solution:** Use the new integration's fully discovered device tree to build a lookup table.

#### Step 1: Build Lookup from New Integration

After the new integration has discovered all devices:

```python
def _build_new_entity_lookup(
    control_unit: ControlUnit,
) -> dict[tuple[str, int | None, str | None], list[DataPointInfo]]:
    """
    Build a lookup table indexed by (device_address, channel_no, parameter_name).

    Returns mapping from (address, channel, param) -> list of new data points.
    """
    lookup: dict[tuple, list] = {}
    for data_point in control_unit.all_data_points:
        device_address = data_point.device.address  # e.g., "NEQ0123456"
        channel_no = data_point.channel_no           # e.g., 1, 2
        parameter = data_point.parameter             # e.g., "TEMPERATURE"

        key = (device_address.upper(), channel_no, parameter.upper())
        lookup.setdefault(key, []).append(data_point)

        # Also index without channel for matching old entities that omit channel
        key_no_channel = (device_address.upper(), None, parameter.upper())
        lookup.setdefault(key_no_channel, []).append(data_point)

        # Also index without parameter for matching old entities that omit param
        key_no_param = (device_address.upper(), channel_no, None)
        lookup.setdefault(key_no_param, []).append(data_point)

    return lookup
```

#### Step 2: Parse Old Unique IDs

```python
def _parse_old_unique_id(
    unique_id: str,
    entity_domain: str,
) -> tuple[str, int | None, str | None]:
    """
    Parse an old homematic unique_id into (address, channel, parameter).

    Formats:
      - "ADDR"                    → (ADDR, None, None)
      - "ADDR_CH"                 → (ADDR, CH, None)
      - "ADDR_PARAM"              → (ADDR, None, PARAM)
      - "ADDR_CH_PARAM"           → (ADDR, CH, PARAM)
      - "ADDR_MULTI_WORD_PARAM"   → (ADDR, None, MULTI_WORD_PARAM)
      - "ADDR_CH_MULTI_WORD_PARAM"→ (ADDR, CH, MULTI_WORD_PARAM)

    The challenge: distinguishing a channel number from the first word of a
    multi-word parameter, and a single-word parameter from a channel number.
    """
    parts = unique_id.split("_")
    address = parts[0]

    if len(parts) == 1:
        return (address, None, None)

    # Check if second part is a channel number (pure digit)
    if parts[1].isdigit():
        channel = int(parts[1])
        if len(parts) == 2:
            return (address, channel, None)
        param = "_".join(parts[2:])
        return (address, channel, param)

    # Second part is not a digit → it's part of the parameter name
    param = "_".join(parts[1:])
    return (address, None, param)
```

#### Step 3: Match Old to New

```python
def _find_matching_new_entity(
    old_address: str,
    old_channel: int | None,
    old_param: str | None,
    old_domain: str,
    new_lookup: dict,
) -> str | None:
    """Find the new unique_id that matches the old entity."""

    # Try exact match first (address + channel + param)
    if old_channel is not None and old_param is not None:
        key = (old_address.upper(), old_channel, old_param.upper())
        matches = new_lookup.get(key, [])
        if len(matches) == 1:
            return f"homematicip_local_{matches[0].unique_id}"

    # Try address + param (no channel in old ID)
    if old_channel is None and old_param is not None:
        key = (old_address.upper(), None, old_param.upper())
        matches = new_lookup.get(key, [])
        # Filter by matching platform/domain
        matches = [m for m in matches if _domains_compatible(old_domain, m.category)]
        if len(matches) == 1:
            return f"homematicip_local_{matches[0].unique_id}"

    # Try address + channel (no param in old ID)
    if old_channel is not None and old_param is None:
        key = (old_address.upper(), old_channel, None)
        matches = new_lookup.get(key, [])
        matches = [m for m in matches if _domains_compatible(old_domain, m.category)]
        if len(matches) == 1:
            return f"homematicip_local_{matches[0].unique_id}"

    # Try address only (single-channel, single-param device)
    if old_channel is None and old_param is None:
        # Find all data points for this address that match the platform
        all_for_address = [
            dp for key, dps in new_lookup.items()
            if key[0] == old_address.upper()
            for dp in dps
        ]
        matches = [m for m in all_for_address if _domains_compatible(old_domain, m.category)]
        # Deduplicate
        seen = set()
        unique_matches = []
        for m in matches:
            if m.unique_id not in seen:
                seen.add(m.unique_id)
                unique_matches.append(m)
        if len(unique_matches) == 1:
            return f"homematicip_local_{unique_matches[0].unique_id}"

    # No unique match found
    return None
```

#### Step 4: Domain Compatibility

The entity platform (domain) may change between old and new:

```python
DOMAIN_COMPATIBILITY = {
    # old_domain: set of compatible new categories
    "switch":        {"switch"},
    "light":         {"light"},
    "cover":         {"cover"},
    "binary_sensor": {"binary_sensor"},
    "climate":       {"climate"},
    "sensor":        {"sensor", "number"},   # Some old sensors become numbers
    "lock":          {"lock"},
}

def _domains_compatible(old_domain: str, new_category: str) -> bool:
    """Check if old domain is compatible with new data point category."""
    compatible = DOMAIN_COMPATIBILITY.get(old_domain, set())
    return new_category in compatible
```

### 6.3 Entity Registry Update

Home Assistant provides `async_update_entity_platform()` specifically for migrating
entities between integrations. This method can change `platform`, `unique_id`,
`config_entry_id`, and `device_id` in a single atomic call.

**Critical requirement:** The entity **must be unloaded** (old integration not running).
This means entity migration can only happen **after** the user has removed the old
`homematic:` config from `configuration.yaml` and restarted HA.

```python
@callback
def _migrate_entity_registry(
    hass: HomeAssistant,
    mapping: list[EntityMapping],
    new_entry_id: str,
    device_mapping: dict[str, str],  # old_address -> new_device_id
) -> MigrationResult:
    """Update entity registry entries from old to new platform."""
    ent_reg = er.async_get(hass)
    results = MigrationResult()

    for entry_mapping in mapping:
        old_entry = ent_reg.async_get(entry_mapping.old_entity_id)
        if old_entry is None:
            results.not_found.append(entry_mapping.old_unique_id)
            continue

        # Skip entities where domain changed (e.g., sensor → number)
        if entry_mapping.old_domain != entry_mapping.new_domain:
            results.skipped.append((
                entry_mapping.old_unique_id,
                f"Domain changed: {entry_mapping.old_domain} → {entry_mapping.new_domain}"
            ))
            continue

        # Check if new unique_id already exists (conflict)
        if ent_reg.async_get_entity_id(
            entry_mapping.new_domain, DOMAIN, entry_mapping.new_unique_id
        ):
            results.conflicts.append((
                entry_mapping.old_unique_id,
                entry_mapping.new_unique_id,
            ))
            continue

        # Perform migration using async_update_entity_platform
        try:
            new_device_id = device_mapping.get(entry_mapping.device_address)
            ent_reg.async_update_entity_platform(
                entry_mapping.old_entity_id,
                new_platform=DOMAIN,  # "homematicip_local"
                new_config_entry_id=new_entry_id,
                new_unique_id=entry_mapping.new_unique_id,
                new_device_id=new_device_id,
            )
            results.migrated.append(entry_mapping)
        except ValueError as err:
            results.errors.append((entry_mapping.old_unique_id, str(err)))

    return results
```

**What this preserves:**
- `entity_id` (e.g., `sensor.living_room_temperature` stays the same)
- All entity history and statistics (tied to entity_id)
- Dashboard references (tied to entity_id)
- Automation references (tied to entity_id)
- Custom names, icons, areas, labels set by the user

**What changes:**
- `platform`: `"homematic"` → `"homematicip_local"`
- `unique_id`: old format → new format
- `config_entry_id`: `None` → new config entry ID
- `device_id`: old device → new device registry entry

### 6.4 Handling Ambiguous Matches

When the mapping produces multiple candidate matches (e.g., old entity `NEQ0123456` could
match several new data points), the migration should:

1. **Log a warning** with the ambiguous entity and candidates
2. **Skip the entity** (do not migrate)
3. **Include in migration report** for user review

---

## 7. User Flows

### Flow 1: Full Migration (Scenario A) — Two-Phase Process

#### Phase 1: Config Migration (First Run)

```
┌─────────────────────────────────────────────────────┐
│ 1. homematicip_local starts up (async_setup_entry)  │
│ 2. Detects old "homematic" entities in registry     │
│ 3. Parses old YAML config                           │
│ 4. Groups interfaces by CCU host                    │
│ 5. For each CCU without existing hmip_local entry:  │
│    → Creates repair issue                           │
└──────────────────────┬──────────────────────────────┘
                       │
          ┌────────────▼────────────┐
          │  Repair Issue Shown     │
          │  "Migration available   │
          │   for CCU at 192.168.x" │
          └────────────┬────────────┘
                       │
         ┌─────────────▼──────────────┐
         │  User clicks "Fix"         │
         └─────────────┬──────────────┘
                       │
         ┌─────────────▼──────────────┐
         │  Step 1: Confirmation      │
         │  "Migrate homematic to     │
         │   homematicip_local?"      │
         │                            │
         │  [Migrate] [Dismiss Once]  │
         │  [Never Ask Again]         │
         └─────────────┬──────────────┘
                       │ [Migrate]
         ┌─────────────▼──────────────┐
         │  Step 2: Validate & Import │
         │  - Connect to CCU          │
         │  - Verify credentials      │
         │  - Detect interfaces       │
         │  - Get CCU serial          │
         │  - Create config entry     │
         │    (via SOURCE_IMPORT)     │
         └─────────────┬──────────────┘
                       │ Success
         ┌─────────────▼──────────────┐
         │  Step 3: Restart Required  │
         │  "Config entry created!    │
         │   Now please:              │
         │   1. Remove 'homematic:'   │
         │      from configuration.   │
         │      yaml                  │
         │   2. Restart Home          │
         │      Assistant             │
         │                            │
         │   Entity migration will    │
         │   happen automatically     │
         │   on next startup."        │
         └────────────────────────────┘
```

#### Phase 2: Entity Migration (After Restart)

```
┌──────────────────────────────────────────────────────┐
│ 1. HA restarts (old homematic config removed)        │
│ 2. Old entities are in registry but UNLOADED         │
│ 3. homematicip_local starts (async_setup_entry)      │
│ 4. Discovers devices on CCU                          │
│ 5. Detects orphaned old entities (platform=homematic │
│    with no loaded state)                             │
│ 6. Builds unique_id mapping using device tree        │
│ 7. Calls async_update_entity_platform() for each     │
│    matching entity                                   │
│ 8. Creates persistent notification with results      │
└──────────────────────┬───────────────────────────────┘
                       │
         ┌─────────────▼──────────────┐
         │  Migration Report          │
         │  (persistent notification) │
         │                            │
         │  Migrated: 45 entities     │
         │  Skipped: 3 entities       │
         │  (domain changed)          │
         │  See logs for details      │
         └────────────────────────────┘
```

### Flow 2: Duplicate Setup Warning (Scenario B) — Warning Only

```
┌────────────────────────────────────────────────────┐
│ 1. homematicip_local starts up                     │
│ 2. Detects old "homematic" entities in registry    │
│ 3. Finds existing hmip_local entry for same CCU    │
│    → Creates warning repair issue (not fixable)    │
└──────────────────────┬─────────────────────────────┘
                       │
         ┌─────────────▼──────────────┐
         │  Repair Issue (Warning)    │
         │  NOT fixable — info only   │
         │                            │
         │  "Duplicate CCU setup      │
         │   detected. Both the       │
         │   legacy 'homematic' and   │
         │   'homematicip_local' are  │
         │   configured for the CCU   │
         │   at {host}.               │
         │                            │
         │   Please remove the        │
         │   'homematic:' section     │
         │   from configuration.yaml  │
         │   to avoid conflicts."     │
         └────────────────────────────┘
```

### Flow 3: User Declines Migration

```
         ┌─────────────────────────────┐
         │  Step 1: Confirmation       │
         │  [Migrate] [Dismiss Once]   │
         │  [Never Ask Again]          │
         └─────────────┬───────────────┘
                       │ [Never Ask Again]
         ┌─────────────▼───────────────┐
         │  Store decline flag in      │
         │  persistent storage         │
         │  (hass.data + store file)   │
         │  Delete repair issue        │
         │  Never show again           │
         └─────────────────────────────┘
```

---

## 8. Technical Architecture

### 8.1 New Files

```
custom_components/homematicip_local/
├── migration.py            # Migration logic (detection, mapping, execution)
├── migration_const.py      # Port mappings, domain compatibility tables
```

### 8.2 Modified Files

```
custom_components/homematicip_local/
├── __init__.py             # Add migration check in async_setup_entry()
├── repairs.py              # Add migration repair flows
├── strings.json            # Add migration-related UI strings
├── translations/en.json    # English translations
├── translations/de.json    # German translations
```

### 8.3 Module Structure

```python
# migration.py

@dataclass
class MigrationCandidate:
    """Represents a CCU that can be migrated."""
    host: str
    old_interfaces: list[dict]
    old_host_config: dict | None
    old_entities: list[er.RegistryEntry]
    existing_entry: ConfigEntry | None  # None = needs full migration
    proposed_config: dict

@dataclass
class EntityMapping:
    """Mapping between old and new entity unique IDs."""
    old_unique_id: str
    new_unique_id: str
    old_entity_id: str
    old_domain: str
    new_domain: str
    device_address: str
    confidence: float  # 1.0 = exact match, 0.5 = ambiguous

@dataclass
class MigrationResult:
    """Result of a migration attempt."""
    migrated: list[EntityMapping]
    skipped: list[tuple[str, str]]    # (old_uid, reason)
    conflicts: list[tuple[str, str]]  # (old_uid, conflicting_entity_id)
    errors: list[tuple[str, str]]     # (old_uid, error_message)


async def async_detect_migration_candidates(
    hass: HomeAssistant,
) -> list[MigrationCandidate]:
    """Detect old homematic configurations that can be migrated."""
    ...

async def async_build_entity_mapping(
    hass: HomeAssistant,
    control_unit: ControlUnit,
    old_entities: list[er.RegistryEntry],
) -> list[EntityMapping]:
    """Build the mapping between old and new entity unique IDs."""
    ...

async def async_execute_config_migration(
    hass: HomeAssistant,
    candidate: MigrationCandidate,
) -> ConfigEntry:
    """Create a new config entry from old configuration."""
    ...

async def async_execute_entity_migration(
    hass: HomeAssistant,
    mapping: list[EntityMapping],
    new_entry_id: str,
) -> MigrationResult:
    """Migrate entity registry entries from old to new unique IDs."""
    ...
```

### 8.4 Persistent Storage for Decline Flag

```python
STORAGE_KEY = f"{DOMAIN}_migration"
STORAGE_VERSION = 1

@dataclass
class MigrationStorage:
    """Persistent storage for migration preferences."""
    declined_hosts: list[str]  # List of CCU hosts the user declined to migrate

async def async_load_migration_preferences(hass: HomeAssistant) -> MigrationStorage:
    """Load migration preferences from persistent storage."""
    store = Store(hass, STORAGE_VERSION, STORAGE_KEY)
    data = await store.async_load()
    if data is None:
        return MigrationStorage(declined_hosts=[])
    return MigrationStorage(**data)

async def async_save_migration_preferences(
    hass: HomeAssistant, prefs: MigrationStorage
) -> None:
    """Save migration preferences to persistent storage."""
    store = Store(hass, STORAGE_VERSION, STORAGE_KEY)
    await store.async_save(asdict(prefs))
```

### 8.5 Integration Point in `__init__.py`

```python
async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up homematicip_local from a config entry."""
    # ... existing setup code ...

    # After successful setup and device discovery:
    control_unit: ControlUnit = entry.runtime_data

    # Phase 2: Try automatic entity migration (orphaned old entities)
    await _async_try_entity_migration(hass, entry, control_unit)

    # Phase 1: Detect old config and offer migration
    hass.async_create_task(
        _async_check_migration_offer(hass, entry),
        "homematicip_local_migration_check",
    )

    return True


async def _async_try_entity_migration(
    hass: HomeAssistant,
    entry: ConfigEntry,
    control_unit: ControlUnit,
) -> None:
    """Phase 2: Migrate orphaned old homematic entities automatically."""
    from .migration import (
        async_find_orphaned_old_entities,
        async_build_entity_mapping,
        async_execute_entity_migration,
    )

    # Find old entities that are unloaded (old integration removed)
    orphaned = async_find_orphaned_old_entities(hass, control_unit)
    if not orphaned:
        return

    # Build mapping and execute migration
    mapping = async_build_entity_mapping(hass, control_unit, orphaned)
    result = await async_execute_entity_migration(hass, mapping, entry.entry_id)

    # Log results and create persistent notification
    _LOGGER.info(
        "Entity migration from homematic: %d migrated, %d skipped, %d errors",
        len(result.migrated), len(result.skipped), len(result.errors),
    )


async def _async_check_migration_offer(
    hass: HomeAssistant,
    entry: ConfigEntry,
) -> None:
    """Phase 1: Check for old homematic config and offer migration."""
    from .migration import async_detect_migration_candidates

    candidates = await async_detect_migration_candidates(hass)
    prefs = await async_load_migration_preferences(hass)

    for candidate in candidates:
        if candidate.host in prefs.declined_hosts:
            continue

        if candidate.existing_entry is not None:
            # Scenario B: Duplicate setup — warning only, not fixable
            issue_id = f"migration_duplicate|{candidate.host}"
            ir.async_create_issue(
                hass,
                DOMAIN,
                issue_id,
                is_fixable=False,
                is_persistent=True,
                severity=ir.IssueSeverity.WARNING,
                translation_key="migration_duplicate_setup",
                translation_placeholders={"host": candidate.host},
            )
        else:
            # Scenario A: Full migration available — fixable via repair flow
            issue_id = f"migration_available|{candidate.host}"
            ir.async_create_issue(
                hass,
                DOMAIN,
                issue_id,
                is_fixable=True,
                is_persistent=True,
                severity=ir.IssueSeverity.WARNING,
                translation_key="migration_available",
                translation_placeholders={"host": candidate.host},
                data={"host": candidate.host, "candidate": candidate},
            )
```

---

## 9. Repair Issue & Flow Design

### 9.1 Repair Flow for Full Migration (Phase 1)

This repair flow handles Scenario A (no existing homematicip_local entry). It creates a
config entry via the import source and instructs the user to remove old config and restart.

```python
class MigrationRepairFlow(RepairsFlow):
    """Repair flow for migrating from old homematic integration."""

    def __init__(self, candidate: MigrationCandidate) -> None:
        self._candidate = candidate

    async def async_step_init(self, user_input=None) -> FlowResult:
        """Show migration options."""
        if user_input is not None:
            action = user_input.get("action")
            if action == "migrate":
                return await self.async_step_validate()
            if action == "never":
                return await self.async_step_decline_permanently()
            # "dismiss" = just close the flow
            return self.async_abort(reason="dismissed")

        return self.async_show_form(
            step_id="init",
            data_schema=vol.Schema({
                vol.Required("action", default="migrate"): vol.In({
                    "migrate": "Migrate to homematicip_local",
                    "dismiss": "Dismiss (ask again later)",
                    "never": "Never ask again for this CCU",
                }),
            }),
            description_placeholders={"host": self._candidate.host},
        )

    async def async_step_validate(self, user_input=None) -> FlowResult:
        """Validate connection and create config entry via import."""
        config_data = self._candidate.proposed_config

        # Trigger import flow to create config entry
        result = await self.hass.config_entries.flow.async_init(
            DOMAIN,
            context={"source": SOURCE_IMPORT},
            data=config_data,
        )

        if result.get("type") == "create_entry":
            return await self.async_step_restart_required()

        # Import failed
        return self.async_show_form(
            step_id="validate",
            errors={"base": "cannot_connect"},
            description_placeholders={"host": self._candidate.host},
        )

    async def async_step_restart_required(self, user_input=None) -> FlowResult:
        """Show restart instructions."""
        if user_input is not None:
            return self.async_create_entry(data={})

        return self.async_show_form(
            step_id="restart_required",
            description_placeholders={"host": self._candidate.host},
        )

    async def async_step_decline_permanently(self, user_input=None) -> FlowResult:
        """Store permanent decline and close."""
        prefs = await async_load_migration_preferences(self.hass)
        prefs.declined_hosts.append(self._candidate.host)
        await async_save_migration_preferences(self.hass, prefs)
        return self.async_create_entry(data={})
```

### 9.2 Scenario B: No Repair Flow Needed

For Scenario B (duplicate setup), the repair issue is **not fixable** (`is_fixable=False`).
It is a pure informational warning. The user dismisses it by removing the old
`homematic:` config from `configuration.yaml`. The issue is automatically cleaned up on
the next startup if no old entities are detected anymore.

### 9.3 Translation Strings

```json
{
  "issues": {
    "migration_available": {
      "title": "Migration available for CCU at {host}",
      "description": "A legacy 'homematic' integration was detected for the CCU at **{host}**. You can migrate to the modern 'homematicip_local' integration to get improved device support, a modern UI, and continued updates."
    },
    "migration_duplicate_setup": {
      "title": "Duplicate CCU setup detected at {host}",
      "description": "Both the legacy 'homematic' and the modern 'homematicip_local' integration are configured for the CCU at **{host}**. This may cause conflicts. You can migrate your entity history from the old integration to preserve automations and dashboards."
    }
  }
}
```

---

## 10. Edge Cases & Error Handling

### 10.1 Device Address Formats

Different CCU types may use different address formats:

| CCU Type | Address Format | Example |
|----------|---------------|---------|
| CCU2/3 | Alpha + digits | `NEQ0123456` |
| HomematicIP | Hex string | `00021BE9957782` |
| Virtual devices | VCU prefix | `VCU2128127` |
| CUxD | CUX prefix | `CUX0000001` |
| Homegear | Various | Depends on config |

All formats should be handled correctly by the address extraction logic.

### 10.2 Entities That Cannot Be Migrated

Some entities may not have a match in the new integration:

1. **Battery entities:** Old integration creates separate battery binary_sensor entities.
   New integration may expose battery as a device diagnostic sensor with a different
   parameter name (e.g., `OPERATING_VOLTAGE` instead of `LOWBAT`).

2. **Deprecated device types:** Some old device types may not be supported in aiohomematic.

3. **Custom entities:** Entities created via `homematic.set_device_value` service calls
   that don't correspond to standard data points.

4. **System variable entities:** The old integration does not create entities for system
   variables. If the user set up template sensors for sysvars, those are unrelated to this
   migration.

**Handling:** Log all unmigrated entities clearly and include them in the migration report.

### 10.3 Platform/Domain Changes

Some entities may change platform between old and new:

| Old Platform | New Platform | Reason |
|-------------|-------------|--------|
| `sensor` | `number` | Writable numeric parameters become number entities |
| `sensor` | `select` | Enum-type parameters become select entities |
| `binary_sensor` | `sensor` | Some binary values exposed differently |
| `switch` | `button` | Momentary actions become button entities |

**Handling: Skip and Log.** Entities where the domain changes between old and new are
**not migrated**. They are logged with a clear message identifying the old entity_id, the
old domain, and the new domain. The new integration will create fresh entities for these
data points. The user must update automations and dashboards manually.

```
WARNING: Entity 'sensor.my_writable_param' (homematic) cannot be migrated.
  Domain changed: sensor → number.
  New entity will be created as 'number.my_writable_param' by homematicip_local.
  Please update automations and dashboards referencing the old entity.
```

### 10.4 Multiple Entities per Device Address

A single device may produce different numbers of entities between old and new:

- Old: 1 climate entity for a thermostat
- New: 1 climate + 3 sensor + 2 number + 1 binary_sensor for the same thermostat

Only the entities that have a 1:1 match can be migrated. Additional new entities will be
created fresh by the new integration.

### 10.5 Concurrent Operation

During migration, both the old and new integration may be running simultaneously:

- The old integration uses `pyhomematic` which registers XML-RPC callbacks
- The new integration uses `aiohomematic` which also registers XML-RPC callbacks
- Both cannot use the same callback port

**Mitigation:** The new integration auto-detects free callback ports, so port conflicts
are unlikely. However, the CCU may send state updates to both integrations, causing
duplicate state changes during the transition period.

**Recommendation:** After migration, the user should restart HA with the old `homematic:`
section removed from `configuration.yaml`.

### 10.6 Failed Migration Recovery

If migration fails midway:

1. **Config entry created but entity migration failed:**
   - The new config entry exists and works
   - Old entities remain with old unique_ids
   - User can retry entity migration via a new repair issue

2. **Config validation failed:**
   - No changes made
   - Repair issue remains for retry
   - Error details shown to user

3. **Partial entity migration:**
   - Some entities migrated, some failed
   - Migration report shows what succeeded/failed
   - Failed entities keep their old unique_ids
   - User can manually adjust or retry

---

## 11. Resolved Decisions & Remaining Open Questions

### Resolved Decisions

| # | Question | Decision | Rationale |
|---|----------|----------|-----------|
| 1 | Entity Registry Platform Change | **Use `async_update_entity_platform()`** | HA provides this method specifically for inter-integration migration. Changes platform, unique_id, config_entry_id, device_id atomically. Requires entity to be unloaded. |
| 2 | Entity_id Preservation | **Yes, preserve entity_id** | entity_id is what users reference in automations and dashboards. `async_update_entity_platform()` preserves it. |
| 3 | Homegear Support | **Yes, treated normally** | Homegear uses standard XML-RPC protocol. No special handling needed. |
| 4 | Configuration Import Source | **Use `SOURCE_IMPORT`** | Follows HA conventions for YAML-to-config-entry migration. |
| 5 | Timing of Entity Migration | **Two-phase with restart** | Phase 1: Create config entry + instruct user to remove old config. Phase 2: After restart, migrate unloaded entities automatically. Required because `async_update_entity_platform()` needs entities to be unloaded. |
| 6 | Domain Change Handling | **Skip and log** | Entities where domain changes (e.g., sensor → number) are not migrated. Logged for user awareness. |
| 7 | Scenario B (Duplicate Setup) | **Warning only, no migration** | Non-fixable repair issue informing user to remove old config. |

### Additionally Resolved

| # | Question | Decision | Rationale |
|---|----------|----------|-----------|
| 8 | Scan automations/dashboards | **No** | Out of scope. Users handle this manually for the few entities that couldn't be migrated (domain changes). |
| 9 | Different credentials per interface | **Block migration** | If interfaces on the same CCU IP have different credentials, the migration is blocked. User must fix YAML config first (unify credentials). See details below. |

### Credential Conflict Handling

When grouping old interfaces by host, the migration checks that all interfaces for the
same IP use identical credentials. If credentials differ, the migration is blocked with a
clear error message:

```python
def _validate_credentials_consistent(interfaces: list[dict]) -> str | None:
    """Check that all interfaces for the same host use the same credentials.

    Return error message if inconsistent, None if OK.
    """
    credentials = set()
    for iface in interfaces:
        config = iface["config"]
        cred = (config.get("username", "Admin"), config.get("password", ""))
        credentials.add(cred)

    if len(credentials) > 1:
        return (
            "Different credentials found for interfaces on the same CCU. "
            "Please update your configuration.yaml so all interfaces for "
            "the same host use the same username and password, then restart."
        )
    return None
```

The repair flow shows this as an error in the validation step, instructing the user to
fix their YAML config before retrying.

### Remaining Open Question: Parse Ambiguity in Old Unique IDs

**Question:** For an old unique_id like `NEQ0123456_10`, is `10` a channel number or a
parameter name?

**Current approach:** The parsing function uses `isdigit()` to detect channel numbers.
This works because:
- Channel numbers are always pure digits (1, 2, 3, ...)
- Parameter names always contain letters (TEMPERATURE, STATE, LEVEL, ...)
- Device addresses contain a mix of letters and digits

This should be safe in practice since no known Homematic parameter names are pure numbers.
However, during implementation we should verify this assumption against the full parameter
list from pyhomematic/aiohomematic. If any pure-numeric parameter names exist, we would
need to cross-reference with the new integration's device tree to disambiguate.

---

## 12. Implementation Phases

### Phase 1: Detection & Repair Issue (Foundation)

**Goal:** Detect old homematic configuration and show repair issues.

**Tasks:**
1. Create `migration.py` with detection logic (entity registry scan + YAML parse)
2. Create `migration_const.py` with port/domain mappings
3. Add Phase 1 migration check to `__init__.py` (`async_setup_entry`)
4. Add `MigrationRepairFlow` to `repairs.py`
5. Add translation strings for repair issues and flow steps
6. Add persistent storage for decline flag
7. Write tests for detection logic

**Deliverable:** Users see a repair issue when old homematic config is detected.

### Phase 2: Configuration Migration (Import Source)

**Goal:** Automatically create a config entry from old YAML config.

**Tasks:**
1. Implement YAML config parsing and mapping to new format
2. Add `async_step_import()` to `config_flow.py`
3. Implement config validation in import flow (connect, verify, get serial)
4. Wire repair flow to trigger import flow
5. Add "restart required" step in repair flow
6. Write tests for config mapping and import flow

**Deliverable:** Users can create a homematicip_local config entry from old config via
repair flow. Instructed to remove old config and restart.

### Phase 3: Entity Unique ID Mapping & Migration (Phase 2 of Runtime)

**Goal:** Automatically migrate orphaned old entities after restart.

**Tasks:**
1. Implement old unique_id parser (`_parse_old_unique_id`)
2. Implement new entity lookup builder (`_build_new_entity_lookup`)
3. Implement matching algorithm with domain compatibility check
4. Implement `async_update_entity_platform()` migration calls
5. Handle domain changes (skip and log)
6. Handle ambiguous matches (skip and log)
7. Handle conflicts (new entity already exists)
8. Generate migration report (persistent notification + logs)
9. Add Phase 2 trigger to `__init__.py` (`_async_try_entity_migration`)
10. Write comprehensive tests with real device address examples

**Deliverable:** After restart, entities are automatically migrated with preserved
entity_ids and history.

### Phase 4: Polish & Edge Cases

**Goal:** Handle all edge cases and improve user experience.

**Tasks:**
1. Handle partial migration failures (some entities succeed, some fail)
2. Add detailed logging for debugging
3. Handle multi-CCU setups (separate repair issue per CCU)
4. Handle edge case: user restarts without removing old config (Phase 2 skips
   because entities are still loaded)
5. Clean up repair issues automatically when migration is complete
6. Test with real hardware
7. Update documentation (README, changelog)

**Deliverable:** Production-ready migration feature.

---

## Appendix A: Unique ID Mapping Examples

### Example 1: Simple Switch (HM-LC-Sw1-Pl)

```
Old Integration:
  Device: NEQ0123456 (1 channel, 1 element)
  Entity: switch.living_room_light
  unique_id: "NEQ0123456"

New Integration:
  Device: NEQ0123456 (address NEQ0123456:1)
  DataPoint: parameter=STATE, channel=1
  unique_id: "homematicip_local_neq0123456_1_state"

Mapping:
  "NEQ0123456" → "homematicip_local_neq0123456_1_state"
  Confidence: Medium (address match, platform match, single candidate)
```

### Example 2: Multi-Channel Switch (HM-LC-Sw4-DR)

```
Old Integration:
  Device: NEQ0123456 (4 channels, 4 elements)
  Entities:
    switch.kitchen_ch1  → unique_id: "NEQ0123456_1"
    switch.kitchen_ch2  → unique_id: "NEQ0123456_2"
    switch.kitchen_ch3  → unique_id: "NEQ0123456_3"
    switch.kitchen_ch4  → unique_id: "NEQ0123456_4"

New Integration:
  DataPoints:
    NEQ0123456:1/STATE → unique_id: "neq0123456_1_state"
    NEQ0123456:2/STATE → unique_id: "neq0123456_2_state"
    NEQ0123456:3/STATE → unique_id: "neq0123456_3_state"
    NEQ0123456:4/STATE → unique_id: "neq0123456_4_state"

Mapping:
  "NEQ0123456_1" → "homematicip_local_neq0123456_1_state"
  "NEQ0123456_2" → "homematicip_local_neq0123456_2_state"
  etc.
  Confidence: High (address+channel match, single candidate per channel)
```

### Example 3: Weather Sensor (HM-WDS40-TH-I)

```
Old Integration:
  Device: NEQ0123456
  Entities:
    sensor.outdoor_temperature → unique_id: "NEQ0123456_TEMPERATURE"
    sensor.outdoor_humidity    → unique_id: "NEQ0123456_HUMIDITY"

New Integration:
  DataPoints:
    NEQ0123456:1/TEMPERATURE → unique_id: "neq0123456_1_temperature"
    NEQ0123456:1/HUMIDITY    → unique_id: "neq0123456_1_humidity"

Mapping:
  "NEQ0123456_TEMPERATURE" → "homematicip_local_neq0123456_1_temperature"
  "NEQ0123456_HUMIDITY"    → "homematicip_local_neq0123456_1_humidity"
  Confidence: High (address+param match, single candidate)
```

### Example 4: Thermostat (HM-CC-RT-DN)

```
Old Integration:
  Device: NEQ0123456
  Entities:
    climate.bedroom_thermostat     → unique_id: "NEQ0123456"
    sensor.bedroom_temperature     → unique_id: "NEQ0123456_ACTUAL_TEMPERATURE"
    sensor.bedroom_valve           → unique_id: "NEQ0123456_VALVE_STATE"
    binary_sensor.bedroom_battery  → unique_id: "NEQ0123456_LOWBAT"

New Integration:
  DataPoints:
    NEQ0123456:4/SET_POINT_TEMPERATURE → climate entity
    NEQ0123456:4/ACTUAL_TEMPERATURE    → sensor entity
    NEQ0123456:4/VALVE_STATE           → sensor entity
    NEQ0123456:0/LOW_BAT               → binary_sensor or diagnostic

Mapping:
  "NEQ0123456" (climate) → "homematicip_local_neq0123456_4_set_point_temperature"
  "NEQ0123456_ACTUAL_TEMPERATURE" → "homematicip_local_neq0123456_4_actual_temperature"
  "NEQ0123456_VALVE_STATE" → "homematicip_local_neq0123456_4_valve_state"
  "NEQ0123456_LOWBAT" → depends on new parameter name (LOW_BAT vs LOWBAT)
  Confidence: Medium (climate entity has no param, needs platform-based matching)
```

### Example 5: HomematicIP Device (HmIP-SMI55)

```
Old Integration:
  Device: 00021BE9957782
  Entities:
    binary_sensor.hallway_motion → unique_id: "00021BE9957782_MOTION"
    sensor.hallway_brightness    → unique_id: "00021BE9957782_ILLUMINATION"

New Integration:
  DataPoints:
    00021BE9957782:3/MOTION         → binary_sensor
    00021BE9957782:3/ILLUMINATION   → sensor

Mapping:
  "00021BE9957782_MOTION"       → "homematicip_local_00021be9957782_3_motion"
  "00021BE9957782_ILLUMINATION" → "homematicip_local_00021be9957782_3_illumination"
  Confidence: High (address+param match)
```

---

## Appendix B: Parameter Name Differences

Both `pyhomematic` and `aiohomematic` communicate with the CCU via the same XML-RPC
protocol and receive the same parameter names from the device descriptions. Therefore,
parameter names like `TEMPERATURE`, `STATE`, `LEVEL`, `HUMIDITY`, etc. should be
**identical** between the two libraries.

However, there may be differences in:

1. **Battery parameters:** Old uses `LOWBAT`, new might use `LOW_BAT` (depends on device
   firmware version and HomematicIP vs BidCos)
2. **Control mode:** Old uses `CONTROL_MODE`, new uses `SET_POINT_MODE` (for IP devices)
3. **Derived/virtual parameters:** aiohomematic may expose additional derived data points
   that don't exist in pyhomematic

These differences need to be verified with real device data during implementation.

---

## Appendix C: Decision Matrix

| Decision | Options | **Decision** | Rationale |
|----------|---------|-------------|-----------|
| Detection trigger | async_setup vs async_setup_entry | **`async_setup_entry`** | Need device list for mapping |
| Config creation | Import flow vs direct creation | **Import flow (`SOURCE_IMPORT`)** | Follows HA conventions |
| Entity migration timing | During repair flow vs after restart | **After restart (two-phase)** | `async_update_entity_platform()` requires entities to be unloaded |
| Platform change handling | `async_update_entity_platform()` vs delete+recreate | **`async_update_entity_platform()`** | Preserves entity_id, history, and all user customizations |
| Domain change handling | Migrate anyway vs skip | **Skip and log** | Cannot preserve entity_id when domain changes |
| Duplicate setup (Scenario B) | Offer entity migration vs warning only | **Warning only** | Simpler, avoids complexity of partial migration |
| Homegear handling | Special case vs treat normally | **Treat normally** | Same XML-RPC protocol, standard ports |
| Decline persistence | Config entry option vs store file | **Store file** | Independent of config entries |
| Multi-CCU handling | Single repair per CCU vs batch | **Single per CCU** | Simpler user experience |
| Ambiguous match handling | Skip vs best guess | **Skip with log** | Avoid data corruption |
