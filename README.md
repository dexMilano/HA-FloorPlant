# Floor plan editor for Home Assistant

A small local web app that lets you place Home Assistant entities on a floor plan image and generates the YAML for a `picture-elements` dashboard. No server, no build step, no account.

## What's in the folder

| File | Purpose |
|------|---------|
| `index.html` | The application. Open this file. |
| `icons.js` | The Material Design Icons (mdi) suggested for each device type. |
| `mdi-all.js` | The full Material Design Icons set (loaded only when needed, for the icon browser and custom icons). |
| `js-yaml.min.js` | YAML parser/writer (js-yaml). |
| `pianta.png` | Your floor plan image (not included in this repository: add your own, or use **File > Load background PNG...**). |

Keep these files together in the same folder.

## Installation

1. Copy the whole folder anywhere on your PC (for example `D:\Home Assistant\YAML-editor`).
2. Double-click `index.html`. It opens in your browser (Chrome or Edge recommended).

That's it. Nothing is installed and nothing is sent anywhere. Your work is stored in the browser (local storage) and survives closing the page.

Everything works offline: the full icon set is in `mdi-all.js` (Material Design Icons, Apache-2.0 license).

### Put the floor plan in Home Assistant

The generated YAML refers to the image as `/local/<file name>`. Copy the image to the `www` folder of your Home Assistant configuration (`config/www/`, for example through the Samba share). `config/www/pianta.png` is served as `/local/pianta.png`. You may need to restart Home Assistant the first time the `www` folder is created.

## Using the editor

### Add a device

1. In **Add device**, type the entity id (for example `light.living_room` or `sensor.kitchen_temperature`) and press **Add**.
   The entity id is the unique name Home Assistant gives to each device or sensor, and it must match exactly. To find it, open Home Assistant, go to **Settings > Devices & services > Entities** and search for the device: the **Entity ID** column shows it (it is also in the entity's settings dialog, under the cog icon, and in **Developer tools > States**). Copy it from there and paste it into the editor. The part before the dot is the domain (`light`, `switch`, `cover`, `sensor`, ...) and is used to guess the type.
2. The type (temperature, light, cover, ...) is guessed from the entity id. Change it with the **Type** list if the guess is wrong.
3. Drag the new element on the plan to place it. The position is stored as a percentage of the image, so it keeps working at any dashboard size.

### Edit a device

Select a device on the plan or in the **Devices** list, then use **Selected device**:

- **Show**: icon + value, icon only or value only.
- **Tap action**: what happens when you tap the element in Home Assistant.
  - *Open HA dialog*: opens the entity's more-info dialog (default for sensors).
  - *Toggle switch*: toggles the entity (default for lights, switches, outlets and fans). A round on/off switch is drawn under the icon: green when on, grey when off.
  - *Cover: up / stop / down*: draws three small round buttons that call `cover.open_cover`, `cover.stop_cover` and `cover.close_cover` (default for covers/shutters).
  - *None*: no action.
- **Attribute**: optional. Shows an attribute of the entity instead of its state. Useful for entities whose state is not the number you want, for example a `water_heater` whose real water temperature is in `current_temperature` (you can see the attributes in **Developer tools > States**).
- **Text prefix** and **Text suffix**: optional text before and after the value (for example a suffix ` °C`).
- **Text position**: put the value below, above, to the right or to the left of the icon (when showing icon + value).
- **Icon size** and **Font size**: set independently, each with its own color swatch on the same row (icon color and text color). Clicking a swatch opens a single dialog with a color square, hue slider, preset swatches and the HTML hex code (type it or pick it); press OK to apply or Cancel to leave the color unchanged.
- **Position**: fine-tune x / y in percent.
- **Icon**: for every new type of sensor the editor proposes 5 monochrome mdi icons in the icon color. Your choice is remembered for the next devices of the same type. You can also type any `mdi:` icon name. To browse every available icon, press **Browse...** next to the Icon field (or use **File > All icons...**). Click an icon to select it, then press **Copy** (copies `mdi:name`), **Assign** (sets it on the selected device; only available when opened from the Icon field) or **Close**.

To remove a device, press the ✕ next to it in the **Devices** list.

### Resizing the sidebar

Drag the thin vertical bar between the sidebar and the map to make the sidebar wider or narrower. The width is remembered; double-click the bar to reset it.

### Background image and zoom

- **File > Load background PNG...** replaces the floor plan. The dashboard width is set automatically from the image width.
- The **Transparency** slider (next to the zoom buttons) fades the background image towards white, from 0% (fully visible) to 90%. It is shown in the editor and exported to the YAML, so the dashboard looks the same. Home Assistant's `picture-elements` card has no plain opacity option, and a real `opacity` would fade the plan into the (often dark) card background instead of white. So the YAML uses the card's `state_filter` with the always-present `sun.sun` entity and the filter `invert(100%) brightness(NN%) invert(100%)`; nothing needs to be installed. This requires the default `sun` integration; at 0% nothing is added.
- The **+** and **-** buttons at the top left of the map (or the `+` and `-` keys) zoom the editor view in and out, and the zoom level between them updates. Click the zoom level to see the original size of the background image, which is also the dashboard size (it cannot be edited); click it again to go back. Text and icon sizes in the preview are in the same pixels as the image. Zoom changes only the editor view: positions and YAML are not affected. Use the scroll bars to move around the map.

### YAML: copy, save, open, import

- The **📋 YAML** button (top bar, next to the File menu) copies the YAML to the clipboard.
- **File > View YAML** shows the generated YAML. You can edit it there and press **Import from text** to load it back.
- **File > Save...** saves `pianta.yaml` (a Save dialog in Chrome/Edge, otherwise a download).
- **File > Open .yaml file...** loads a previously saved file. The editor reads the first `picture-elements` card it finds.

### Use the YAML in Home Assistant

1. Open your dashboard, then the three-dot menu > **Edit dashboard**.
2. Three-dot menu > **Raw configuration editor**.
3. Paste the YAML (or add the `views:` entry to your existing configuration), then save.

The exported view looks like this:

```yaml
views:
  - title: Floor plan
    path: pianta
    panel: true
    cards:
      - type: picture-elements
        image: /local/pianta.png
        elements:
          - type: state-icon
            entity: light.living_room
            ...
```

Notes:

- Positions use `top` / `left` in percent.
- Icons are colored with `--state-icon-color` and `state_color: false`, so the color you pick is always used (Home Assistant's automatic on/off state colors are disabled).
- Cover buttons use `perform-action`, which needs Home Assistant 2024.8 or newer.
- If the dashboard does not update after pasting, reload the page with Ctrl+F5 to clear the browser cache.

## Limitations

- The editor does not talk to Home Assistant. The preview shows sample values, not live states, and it does not check that an entity exists.
- Only entities, icons, colors and tap actions described above are supported. Any other keys in an imported YAML are ignored and will be lost when you export again.
