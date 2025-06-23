Welcome to the Mangrove Atlas wiki!

Important sections:
* Specs:
  * [Layers](Layer-Specifications)
  * [Widgets](Widget-Specifications)
  * [Charts](Chart-Specifications)

# 🧩 Presets and Layer Ordering

## Context

In the application, users interact with a **widget deck** that allows them to customize what they see in terms of **widgets** and **map layers**. To support quick access to common configurations, we offer **presets** — predefined combinations of widgets and layers tailored to specific use cases or themes.

Presets help streamline the experience by loading relevant widgets and layers automatically. Additionally, presets support a defined **order of layers**, allowing for consistent and meaningful visualization.

---

## 🗂️ Layer Ordering in Presets

Each preset includes a list of **layers**. These layers will be rendered on the map in the exact order they appear in the preset definition.

- The first layer in the list will appear **on top** of the others.
- The last layer will be rendered **at the bottom**.
- This allows precise control over how overlapping layers are displayed, improving clarity and usability.

---

## 🧩 Preset Widgets and Layers (by default order)

### Distribution & Change

**Widgets**
- mangrove_national_dashboard
- mangrove_habitat_extent
- mangrove_net_change
- mangrove_habitat_change
- mangrove_alerts
- mangrove_species_location
- mangrove_species_distribution
- mangrove_species_threatened
- mangrove_iucn_ecoregion

**Layers activated by default when activating this preset (by order)**
- mangrove_alerts
- mangrove_net_change
- mangrove_habitat_extent

---

### Restoration & Conservation

**Widgets**
- mangrove_rest_sites
- mangrove_habitat_extent
- mangrove_net_change
- mangrove_alerts
- mangrove_species_location
- mangrove_species_distribution
- mangrove_species_threatened
- mangrove_protection
- mangrove_restoration
- mangrove_drivers_change
- mangrove_iucn_ecoregion

**Layers**
- mangrove_restoration_sites
- mangrove_alerts
- mangrove_net_change
- mangrove_habitat_extent

---

### Climate & Policy

**Widgets**
- mangrove_blue_carbon
- mangrove_emissions_mitigation
- mangrove_international_status

**Layers**
- mangrove_blue_carbon

---

### Ecosystem Services

**Widgets**
- mangrove_biomass
- mangrove_height
- mangrove_blue_carbon
- mangrove_fisheries
- mangrove_flood_protection

**Layers**
- mangrove_biomass
- mangrove_height
- mangrove_blue_carbon

---

### Contextual Layers

**Widgets**
- mangrove_protected_areas
- mangrove_allen_coral_reef
- mangrove_salt_marsh
- mangrove_tidal_flats
- mangrove_global_tidal_wetland_change

**Layers**
- mangrove_allen_coral_reef
- mangrove_salt_marsh
- mangrove_tidal_flats

---

### Custom

This preset allows users to create their own combination of widgets and layers. No default widgets or layers are defined.

---

## 🧠 Notes

- **Widgets** and **layers** in the preset must exist in the global configuration; otherwise, they will be ignored or trigger a warning (depending on implementation).
- Preset definitions should be kept up to date as widgets and layers evolve.
- Layer ordering is optional but highly recommended for presets involving multiple overlapping layers.
