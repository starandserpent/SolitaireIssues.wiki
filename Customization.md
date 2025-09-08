# Customization – English

## 🌌 Backgrounds

You can switch between built-in backgrounds in the game settings.

### Add Your Own Background

1. Create an image called `custom_background.png`.
2. Place it in the game’s data folder:

   * **Windows:**

     ```
     %APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\
     ```
   * **Linux:**

     ```
     ~/.local/share/godot/app_userdata/Star and Serpent Solitaire/
     ```
3. Restart the game.

✅ Requirements:

* Must be **1920x1080 PNG**
* Real `.png`, not renamed `.jpg`

---

## 🂠 Card Backs

You can switch between built-in card backs in the game settings.

### Add Your Own Card Back

1. Create an image called `custom_card_back.png`.
2. Place it in the game’s data folder inside the `customcardbacks` folder:

   * **Windows:**

     ```
     %APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\customcardbacks\
     ```
   * **Linux:**

     ```
     ~/.local/share/godot/app_userdata/Star and Serpent Solitaire/customcardbacks/
     ```
3. Restart the game.

✅ Requirements:

* Must be **440x708 PNG**
* Real `.png`, not renamed `.jpg`
* Portrait orientation recommended

---

## ✨ Shaders

Advanced players can add custom shaders to backgrounds for unique visual effects.

### Add Your Own Shader

Save your shader as a file named:

```
custom_background.shader
```

and place it in the same data folder as backgrounds.

* **Windows:**

  ```
  %APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\custom_background.shader
  ```
* **Linux:**

  ```
  ~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custom_background.shader
  ```

If the game finds this file, it will automatically apply it to your custom background.

✅ Requirements:

* Must be a **Godot 4.x canvas\_item shader**
* File name must be exactly `custom_background.shader`

---

### Example Shader: Grayscale

```glsl
shader_type canvas_item;

void fragment() {
    vec4 c = texture(TEXTURE, UV);
    float g = (c.r + c.g + c.b) / 3.0;
    COLOR = vec4(vec3(g), c.a);
}
```

### Example Shader: Pixelation

```glsl
shader_type canvas_item;

uniform int pixel_size = 4;

void fragment() {
    vec2 uv = floor(UV * vec2(pixel_size)) / vec2(pixel_size);
    COLOR = texture(TEXTURE, uv);
}
```

⚠️ This is an advanced feature, and we cannot provide support for writing or debugging custom shaders.

---

# Mukauttaminen – Suomi

## 🌌 Taustakuvat

Voit vaihtaa sisäänrakennettujen taustojen välillä pelin asetuksista.

### Oman taustan lisääminen

1. Luo kuva nimellä `custom_background.png`.
2. Laita se pelin datakansioon:

   * **Windows:**

     ```
     %APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\
     ```
   * **Linux:**

     ```
     ~/.local/share/godot/app_userdata/Star and Serpent Solitaire/
     ```
3. Käynnistä peli uudelleen.

✅ Vaatimukset:

* Täytyy olla **1920x1080 PNG**
* Oikea `.png`, ei uudelleennimetty `.jpg`

---

## 🂠 Korttien taustat

Voit vaihtaa sisäänrakennettujen korttien taustojen välillä pelin asetuksista.

### Oman kortin taustan lisääminen

1. Luo kuva nimellä `custom_card_back.png`.
2. Laita se pelin datakansioon `customcardbacks`-kansioon:

   * **Windows:**

     ```
     %APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\customcardbacks\
     ```
   * **Linux:**

     ```
     ~/.local/share/godot/app_userdata/Star and Serpent Solitaire/customcardbacks/
     ```
3. Käynnistä peli uudelleen.

✅ Vaatimukset:

* Täytyy olla **440x708 PNG**
* Oikea `.png`, ei uudelleennimetty `.jpg`
* Pystysuuntainen kuva suositeltu

---

## ✨ Shaderit

Kokeneet käyttäjät voivat lisätä omia shadereita taustoihin erityistehosteiden luomiseksi.

### Oman shaderin lisääminen

Tallenna shader-tiedosto nimellä:

```
custom_background.shader
```

ja laita se samaan kansioon kuin taustakuvat.

* **Windows:**

  ```
  %APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\custom_background.shader
  ```
* **Linux:**

  ```
  ~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custom_background.shader
  ```

Jos peli löytää tämän tiedoston, se liitetään automaattisesti omaan taustakuvaan.

✅ Vaatimukset:

* Täytyy olla **Godot 4.x canvas\_item -shader**
* Tiedoston nimi oltava täsmälleen `custom_background.shader`

---

### Esimerkkishader: Harmaasävy

```glsl
shader_type canvas_item;

void fragment() {
    vec4 c = texture(TEXTURE, UV);
    float g = (c.r + c.g + c.b) / 3.0;
    COLOR = vec4(vec3(g), c.a);
}
```

### Esimerkkishader: Pikselöinti

```glsl
shader_type canvas_item;

uniform int pixel_size = 4;

void fragment() {
    vec2 uv = floor(UV * vec2(pixel_size)) / vec2(pixel_size);
    COLOR = texture(TEXTURE, uv);
}
```

⚠️ Tämä on edistynyt ominaisuus, emmekä tarjoa tukea omille shadereille.
