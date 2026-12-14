# Inkless

Print photos, notes and labels on **Phomemo** thermal printers straight from your browser. No app, no account, no install: open the page, connect over Bluetooth, print.

**Open the app:** https://labtoso.github.io/phomemo-Web-Print/

## Features

**Editor**
- Place images and text freely on the label: drag to move, pinch to zoom and rotate
- Handles to delete, lock, rotate and scale, plus side handles to stretch or squash
- Crop with presets (original, free, 3:4, 1:1, 4:3, 9:16, 16:9), flip and rotate by 90°
- Image filters made for thermal paper: Auto, Portrait, Pet, Line+, Halftone, B/W
- Brightness and contrast, white on black for images, text or the whole label
- Text with fonts, size, alignment, bold, italic, frame
- Shapes (rectangle, circle, line), stickers, duplicate, bring to front, undo and redo
- Automatic or fixed label length

**Templates and extras**
- To-do list, date, fortune cookie, name tag, moving box, price tag
- Banner mode for long vertical prints, test print

**Printing**
- Print preview that reflects the chosen density
- Density, copies, feed before and after printing
- Battery level plus alerts for missing paper, open cover and overheating

**General**
- Automatic printer model detection, can be changed in settings
- English and German, chosen from the browser language and switchable in settings
- Dark design, mobile first, installable as an app (PWA), works offline once loaded

## Supported printers

| Model | Width | Resolution |
| --- | --- | --- |
| T02 | 48 mm | 203 dpi |
| M02 / M02S / M02X | 48 mm | 203 dpi |
| M02 Pro | 53 mm | 300 dpi |
| M03 | 54 mm | 203 dpi |
| M04S / M04AS (53 mm paper) | 51 mm | 300 dpi |
| M110 / M120 | 48 mm | 203 dpi |
| M200, M220 / M221, M250 / M260 | 72–76 mm | 203 dpi |

The T02 protocol follows a Bluetooth capture of the official app. The other models use protocols documented by the projects listed below. They have not been tested on real hardware here. The D30/D35, P12 and shipping label printers are not supported yet.

## Requirements

A browser with Web Bluetooth: Chrome or Edge on Android, Windows, macOS, ChromeOS or Linux. Safari on iPhone and iPad does not support Web Bluetooth; the Bluefy browser app works as a workaround.

## Troubleshooting

- **Printer not listed:** switch it on, make sure no other app is connected to it, then try "Show all Bluetooth devices" in settings.
- **Stripes or missing parts:** set the transfer speed to "Slow" in settings.
- **Nothing prints:** try a different protocol in settings and check the protocol log there.

## Protocol (T02 / M02 family)

- BLE service `0xFF00`, write characteristic `0xFF02` (write without response), notifications on `0xFF03`
- Start: `1B 40`, `1B 61 01`, density `1F 11 02 <n>`
- Image: `1D 76 30 00 <bytes per line, 16 bit LE> <lines, 16 bit LE>` with at most 255 lines per block
- End: feed `1B 4A <n>`, then `1B 64 02 1B 64 02 1F 11 08 1F 11 0E 1F 11 07 1F 11 09`
- Battery: send `1F 11 08`, reply `1A 04 <percent>`
- Data goes out in 128-byte packets with a 20 ms pause

## Credits

Protocol details come from [vivier/phomemo-tools](https://github.com/vivier/phomemo-tools) and [transcriptionstream/phomymo](https://github.com/transcriptionstream/phomymo).

Inkless is an independent project. It is not affiliated with or endorsed by Phomemo.
