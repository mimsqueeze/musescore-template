# MuseScore Studio Config & Style Template

My personal MuseScore Studio 4 configuration, score style, fonts, paper color, and playback setup — organized so anyone can replicate the same look and sound on **Windows** or **macOS**.

## What's Included

| Resource | Path / Value | Description |
| --- | --- | --- |
| **Score Style** | `styles/style.mss` | MuseScore 4.7 style sheet using *Beaufort for LOL* (Heavy for titles, Medium for lyrics/markings/headers) with *Leland* musical symbols on US Letter pages |
| **Fonts** | `fonts/BeaufortForLoL/` | 10 OpenType (`.otf`) font files covering Light through Heavy + Italics |
| **Paper Color** | `#f8f4e8` | Warm off-white on-screen page background (`RGB 248, 244, 232`) |
| **Default Sounds** | `MuseSounds` | High-quality orchestral/instrument libraries installed via Muse Hub |

## Repository Structure

```text
musescore-template/
├── fonts/
│   └── BeaufortForLoL/          # Beaufort for LOL (.otf) font family
├── styles/
│   └── style.mss                # MuseScore Studio 4.7 score & part style
└── README.md
```

---

## Setup Guide (Windows & macOS)

> **Prerequisites:** Install [MuseScore Studio 4](https://musescore.org/) (v4.7+ recommended, matching `style.mss`). Close MuseScore Studio before installing the fonts so it detects them on next launch.

### 1. Install the Fonts

Install all 10 `.otf` files in `fonts/BeaufortForLoL/` **before** loading the style file so MuseScore doesn't fall back to a substitute font.

#### Windows
1. Open the `fonts/BeaufortForLoL/` folder.
2. Select all `.otf` files (`Ctrl + A`).
3. Right-click the selection and choose **Install** (or **Show more options → Install for all users**).
4. Restart MuseScore Studio if it was already running.

#### macOS
1. Open the `fonts/BeaufortForLoL/` folder in Finder.
2. Select all `.otf` files (`Cmd + A`).
3. Double-click (or right-click → **Open With → Font Book**) and click **Install**.
   - Alternatively, copy all `.otf` files directly into `~/Library/Fonts/`.
4. Restart MuseScore Studio if it was already running.

---

### 2. Import & Set the Default Score Style (`style.mss`)

First, copy `styles/style.mss` into your MuseScore Styles folder so it stays available even if you move or delete this repository:

- **Windows:** `%USERPROFILE%\Documents\MuseScore4\Styles\style.mss` *(or your OneDrive `Documents\MuseScore4\Styles\` folder if OneDrive Desktop/Documents backup is enabled)*
- **macOS:** `~/Documents/MuseScore4/Styles/style.mss`

#### Set as Default for All New Scores & Parts
1. Open **Preferences**:
   - **Windows:** `Edit → Preferences` (`Ctrl + ,`)
   - **macOS:** `MuseScore → Preferences` (`Cmd + ,`)
2. Select the **Score** tab in the left sidebar.
3. Under style defaults, point both **Default style** and **Style for parts** to your copied `style.mss` file.
4. Click **OK**.

#### Apply to an Existing Score
1. Open the score in MuseScore Studio.
2. Go to **Format → Load style...** and select `style.mss`.

---

### 3. Set the Warm Off-White Paper Color (`#f8f4e8`)

1. Open **Preferences**:
   - **Windows:** `Edit → Preferences` (`Ctrl + ,`)
   - **macOS:** `MuseScore → Preferences` (`Cmd + ,`)
2. Select the **Appearance** tab.
3. *(Optional)* Choose the **Dark** theme under **Theme and colors** to match my UI setup.
4. Click the **Paper** color swatch and set it to **`#f8f4e8`** (RGB `248, 244, 232`):
   - **Windows:** Enter `#f8f4e8` in the hex field (or `248`, `244`, `232` for R, G, B).
   - **macOS:** In the macOS Colors window, select the **Color Sliders** tab (second icon) → choose **RGB Sliders** → enter `f8f4e8` in **Hex Color #**.
5. Click **OK**.

> **Note:** Paper color is an on-screen viewing preference only to reduce glare—exported PDFs and printed sheet music still render on standard white pages.

---

### 4. Install MuseSounds & Set as Default Playback

1. Download and install **Muse Hub** from [musehub.com](https://www.musehub.com/) (available for both Windows and macOS).
2. Open Muse Hub and download the **Muse Sounds** packs you want (e.g., Muse Keys, Muse Strings, Muse Woodwinds, Muse Brass, Muse Percussion, etc.).
3. Restart MuseScore Studio.
4. Open **View → Playback setup**.
5. Under **Profiles**, select **MuseSounds**.
6. Check **Set as default for new scores** and click **OK**.

*(To switch an already-created score from MS Basic to MuseSounds, open the score, go to **View → Playback setup**, select **MuseSounds**, and click **OK**.)*

---

## Notes & Credits

- **Compatibility:** `styles/style.mss` was exported from MuseScore Studio `4.70`. Newer 4.x versions load it automatically; older 4.x builds may warn about a newer version tag.
- **Font Notice:** *Beaufort for LOL* is a typeface designed for *League of Legends* (Riot Games) and is included here for personal, non-commercial sheet music formatting.
