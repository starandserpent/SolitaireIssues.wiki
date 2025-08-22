# FAQ – English

## 🗂 Where is my game data stored?
**Windows**

%APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\


**Linux**

~/.local/share/godot/app_userdata/Star and Serpent Solitaire/


---

## 📁 What do the subfolders mean?

| Folder | What it contains | Safe to delete? | Notes |
|---|---|---|---|
| `custombackgrounds` | Your custom background image (`custom_background.png`) and optional shader (`custom_background.shader`). | **Yes**, but you’ll lose your custom background/shader. | Background must be real PNG, 1920×1080 recommended. |
| `GameLogs` | **Game logs** written by the game (useful for bug reports). | **Yes**, logs only. | Zip this folder and attach to issues for debugging. |
| `Data` | The **game database** (save data, settings, stats). | **No**, unless you want a **full reset**. | Back this up if you care about progress. |
| `logs` | **Godot engine logs**. | **Yes**, logs only. | Also useful to attach for crash reports. |
| `shader_cache` | Godot’s compiled shader cache. | **Yes**. | Rebuilt automatically. |
| `vulkan` | Godot’s Vulkan pipeline/cache data. | **Yes**. | Rebuilt automatically. |

> TL;DR: **Safe to delete** for cleanup: `GameLogs`, `logs`, `shader_cache`, `vulkan`.  
> Keep `Data` if you don’t want to lose saves. Keep `custombackgrounds` if you use a custom background.

---

## 🧹 How do I reset the game to factory defaults?
Delete the **Data** folder (and optionally `custombackgrounds` if you want to remove your custom background).  
See: **Troubleshooting & Data Reset** page for step-by-step.

---

## 🧾 What should I attach to a bug report?
- The **game version** (top-right corner in-game; press **ESC** if the menu bar is hidden).  
- A short description + steps to reproduce.  
- **Logs**: zip and attach `GameLogs` and `logs`.  
- If it looks like a save/setting issue, also attach a copy of the **Data** folder (or specific file) if you’re comfortable sharing it.

> Privacy note: the database stores game settings, stats, and similar gameplay data. It does **not** contain your OS account credentials.

---

## 👤 Do I need a GitHub account to report an issue?
Yes, a free GitHub account is required to create or comment on issues.  
If you prefer not to use GitHub, you can report via **Discord**: https://discord.starandserpent.com

---

## 🔢 Where do I find the game version?
In the **upper right corner** of the game when the menu bar is visible.  
Press **ESC** to toggle the menu bar.

---

## 🃏 Can every deal be won?
No. As with classic solitaire, some deals are unwinnable by design.

---

## 🖼 Where do I put custom backgrounds?
Place a **PNG** named `custom_background.png` in:

- Windows:  

%APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\custombackgrounds\

- Linux:  

~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custombackgrounds/


Optional advanced: add `custom_background.shader` (Godot 4 canvas_item shader) to the same folder.  
We don’t provide support for custom shaders.

---

# Usein kysytyt kysymykset – Suomi

## 🗂 Missä pelin tiedot sijaitsevat?
**Windows**

%APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\

**Linux**

~/.local/share/godot/app_userdata/Star and Serpent Solitaire/


---

## 📁 Mitä alikansiot tarkoittavat?

| Kansio | Mitä sisältää | Saako poistaa turvallisesti? | Huomiot |
|---|---|---|---|
| `custombackgrounds` | Oma taustakuva (`custom_background.png`) ja valinnainen shader (`custom_background.shader`). | **Kyllä**, mutta oma taustakuva/shader katoaa. | Taustan kannattaa olla oikea PNG, suositus 1920×1080. |
| `GameLogs` | **Pelin lokit** (hyödyllisiä bugiraporteissa). | **Kyllä**, pelkkiä lokitiedostoja. | Pakkaa zipiksi ja liitä ilmoitukseen. |
| `Data` | **Pelin tietokanta** (tallennukset, asetukset, tilastot). | **Ei**, ellet halua **täyttä nollausta**. | Varmuuskopioi, jos haluat säilyttää edistymisen. |
| `logs` | **Godot-moottorin lokit**. | **Kyllä**, pelkkiä lokitiedostoja. | Hyödyllisiä kaatumisten selvittelyssä. |
| `shader_cache` | Godotin käännetty shader-välimuisti. | **Kyllä**. | Rakentuu automaattisesti uudelleen. |
| `vulkan` | Godotin Vulkan-välimuisti/pipeline-data. | **Kyllä**. | Rakentuu automaattisesti uudelleen. |

> Yhteenveto: **Turvallisesti poistettavia** siivousta varten: `GameLogs`, `logs`, `shader_cache`, `vulkan`.  
> Säilytä `Data`, jos et halua menettää tallennuksia. Säilytä `custombackgrounds`, jos käytät omaa taustaa.

---

## 🧹 Miten palautan pelin alkuasetuksiin?
Poista **Data**-kansio (ja halutessasi myös `custombackgrounds`, jos haluat poistaa oman taustakuvan).  
Katso yksityiskohtaiset ohjeet sivulta **Vianetsintä ja tietojen nollaus**.

---

## 🧾 Mitä liitän bugiraporttiin?
- **Pelin versionumero** (oikea yläkulma; **ESC** tuo valikkopalkin näkyviin).  
- Lyhyt kuvaus + toistovaiheet.  
- **Logit**: pakkaa ja liitä `GameLogs` ja `logs`.  
- Jos ongelma liittyy tallennuksiin/asetuksiin, voit liittää kopion **Data**-kansiosta (tai yksittäisestä tiedostosta), jos se sopii sinulle.

> Yksityisyys: tietokanta sisältää peliasetuksia, tilastoja ja vastaavaa pelidataaa. Se ei sisällä käyttöjärjestelmäsi tunnuksia.

---

## 👤 Tarvitsenko GitHub-tilin?
Kyllä, ilmainen GitHub-tili tarvitaan ilmoitusten luontiin tai kommentointiin.  
Jos et halua käyttää GitHubia, voit raportoida myös **Discordissa**: https://discord.starandserpent.com

---

## 🔢 Mistä löydän versionumeron?
Pelin **oikeasta yläkulmasta**, kun valikkopalkki on näkyvissä.  
Paina **ESC**, jos valikkopalkki on piilossa.

---

## 🃏 Voiko kaikki jaot voittaa?
Ei. Kuten perinteisessä pasianssissa, osa jaoista on luonteeltaan voittojenvastaisia.

---

## 🖼 Mihin laitan oman taustakuvan?
Tallenna **PNG** nimellä `custom_background.png` kansioon:

- Windows:  

%APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\custombackgrounds\

- Linux:  

~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custombackgrounds/


Valinnainen edistynyt: `custom_background.shader` samaan kansioon (Godot 4 canvas_item -shader).  
Emme tarjoa tukea omille shadereille.


