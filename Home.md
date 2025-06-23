Welcome to the Mangrove Atlas wiki!

Important sections:
* Specs:
  * [Layers](Layer-Specifications)
  * [Widgets](Widget-Specifications)
  * [Charts](Chart-Specifications)
# 🧩 Presets and Layer Ordering

## Layers and widgets

In the application, users interact with a **widget deck** that allows them to customize what they see in terms of **widgets** and **map layers**. To support quick access to common configurations, we offer **presets** — predefined combinations of widgets and layers tailored to specific use cases or themes.

Presets help streamline the experience by loading relevant widgets and layers automatically. Additionally, presets support a defined **order of layers**, allowing for consistent and meaningful visualization.

---

## 🗂️ Layer Ordering in Presets

Each preset includes a list of **layers**. These layers will be rendered on the map in the exact order they appear in the preset definition.

- The first layer in the list will appear **on top** of the others (highest Z-index).
- The last layer will be rendered **at the bottom** (lowest Z-index).
- This allows precise control over how overlapping layers are displayed, improving clarity and usability.

---

## ✅ Example

```json
{
  "id": "preset-coastal-impact",
  "name": "Coastal Impact",
  "widgets": ["population-growth", "sea-level-rise"],
  "layers": ["shoreline-erosion", "population-density", "protected-areas"]
}