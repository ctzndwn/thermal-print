# Thermal print

A one-page web app that prints photos, PDFs and text to a C80 (LuckPrinter-family) Bluetooth thermal printer from an iPhone or iPad, without the SharpFox app.

## Use
1. Install **Bluefy** from the App Store. Safari can't use Web Bluetooth.
2. Open this site's GitHub Pages address in Bluefy.
3. Fully close SharpFox, then tap **Connect printer** and pick `C80_…`.
4. Print the **Test page** first. If nothing comes out, open *Printer settings* and try the other **Command set**, then another **Print width**.

Protocol notes come from the reverse-engineered LuckPrinter/AiYin protocol: https://github.com/0xMH/fichero-printer/blob/main/docs/PROTOCOL.md

## Print from the share sheet

iOS only lets Bluetooth printers be reached from an app that has Bluetooth access, and Safari, Shortcuts and the share sheet don't have it. So Bluefy still does the printing. A Shortcut does the rest: it takes what you shared, copies it, and switches to Bluefy, where one tap on **Paste & print** prints it. After the first time, the page reconnects to the printer by itself.

### Set up once
1. In Bluefy, open this page and connect the printer once. Leave this page as the open tab.
2. Open the **Shortcuts** app, tap **+**, and name the shortcut **Thermal print**.
3. Tap the **ⓘ** button (or the name at the top, then **Details**) and turn on **Show in Share Sheet**. Set the input types to **Images**, **PDFs**, **Text**, **Rich Text** and **URLs**.
4. Add these actions, in order:
   1. **If** — *Shortcut Input* → tap it and pick **File Extension** → **is** → `pdf`
      - **Make Image from PDF Page** (input: *Shortcut Input*)
      - **Combine Images** — *Images from PDF*, **Vertically**
      - **Copy to Clipboard** — *Combined Image*
   2. **Otherwise**
      - **Get Images from Input** (input: *Shortcut Input*)
      - **If** *Images* **has any value**
        - **Convert Image** — *Images* to **PNG**
        - **Combine Images** — *Converted Image*, **Vertically** (several photos print as one strip)
        - **Copy to Clipboard** — *Combined Image*
      - **Otherwise**
        - **Get Text from Input** (input: *Shortcut Input*)
        - **Copy to Clipboard** — *Text*
      - **End If**
   3. **End If**
   4. **Open App** — **Bluefy**

### Each time
Share a photo, screenshot, PDF or text → **Thermal print**. Bluefy opens on this page. Tap **Paste & print**, and tap **Paste** if iOS asks. If iOS shows no Paste button, a dashed box appears: touch and hold it, then tap **Paste**.

Turn off **Print right after pasting** to check the preview first. **Paste only** never prints.

Text can also come in the address, which is handy for other Shortcuts: `…/#text=Hello%20there`.

## Fonts
The Text tab's **Font** menu includes the openly licensed fonts in [`fonts/`](fonts/README.md). To print with any other font, tap **Load font from this device** and pick a TTF, OTF, WOFF or WOFF2 file. It's used for that visit only and never uploaded.
