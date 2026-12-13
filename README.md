# Thermal print

A one-page web app that prints photos, PDFs and text to a C80 (LuckPrinter-family) Bluetooth thermal printer from an iPhone or iPad, without the SharpFox app.

## Use
1. Install **Bluefy** from the App Store. Safari can't use Web Bluetooth.
2. Open this site's GitHub Pages address in Bluefy.
3. Fully close SharpFox, then tap **Connect printer** and pick `C80_…`.
4. Print the **Test page** first. If nothing comes out, open *Printer settings* and try the other **Command set**, then another **Print width**.

Protocol notes come from the reverse-engineered LuckPrinter/AiYin protocol: https://github.com/0xMH/fichero-printer/blob/main/docs/PROTOCOL.md
