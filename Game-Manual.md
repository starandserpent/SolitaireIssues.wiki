# Game Manual - English
                         
GREETINGS AND WELCOME, FRIEND!
------------------------------

Hey, thank you so much for buying our game. This is Star and Serpent game studio's first release,
so it means a lot to us that there are such awesome people who support a budding
game developer. Seriously, thank you. We hope you enjoy our game.

BUGS, PROGRAMMING ERRORS, PROBLEMS, GAME CRASHES
------------------------------------------------

If you have any problems at all with the game, please don't hesitate to contact us and we will do
our best to get the problems resolved. The game has been tested quite thoroughly, but
there can always be, for example, compatibility issues with different platforms that could not have been anticipated
or even imagined in advance.

SO HOW DO YOU PLAY THIS GAME?
-----------------------------

In short:
---------

Like regular Solitaire, but Star and Serpent Solitaire has 56 cards instead of the traditional 52.
The extra 4 cards are the Page cards, which have a value of 11, Jacks 12,
Queens 13 and Kings 14. If you know how to play regular Solitaire, then you now know how to play
Star and Serpent Solitaire. Just remember that it's not a ten that goes on top of the Jack, but a Page!

Longer explanation:
-------------------

The goal of Solitaire is to get all the cards into the four winning piles in the upper right corner.
Only Aces can be placed at the bottom of the winning piles, Twos go on top of Aces, Threes on top of Twos,
and so on up to the King.

The cards are placed in the winning piles by suit: Cups (i.e. Hearts) on top of Cups, Swords (i.e. Spades) on top of
Swords, Coins (i.e. Diamonds) on top of Coins, and Wands (i.e. Clubs) on top of Wands.

Aces are 1, Pages are 11, Jacks are 12, Queens are 13 and Kings are 14, and all other
cards have their normal numerical value, which is marked on the card.

In the tableau piles (7 piles at the bottom) the order is reversed compared to the winning piles: only a King can be placed
in an empty tableau space. A Queen goes on top of the King, a Jack on top of the Queen, a Page on top of the Jack, a Ten on top of the Page,
a Nine on top of the Ten, etc. - and an Ace goes on top of the Two.

In the tableau piles, the cards must alternate between black (Swords and Wands) and red (Cups and Coins). So if
you have a King of Cups on the table, which is a red card, then you can only place
a Queen of Swords or Coins on top of it, which are black cards. Then next comes a red Jack,
then a black Page, then a red Ten, then a black Nine - alternating black and red
cards in descending value.

Three cards at a time are turned from the deck to the waste pile, of which only the top card can be dragged
and moved to the appropriate pile or on top of the appropriate card. So only Aces can be dragged up to an empty
winning pile and only Kings can be dragged to an empty tableau pile. And cards can be dragged onto other cards
according to the rules, as explained above.

Cards can be dragged from tableau piles to tableau piles one or more at a time. Only one card at a time can be moved to the winning piles
and only one card at a time can be moved from the waste pile.

You can also move cards from the winning piles back to the tableau piles. This can sometimes be a tactical advantage
if cards cannot otherwise be freed or moved from the waste pile to the table.

The tableau piles are used to arrange and strategize the cards in order to move them to the
winning piles. Cards should be freed from under other cards as quickly as possible.

The deck is shuffled randomly, and just like in regular Solitaire, not every game can be won.
Sometimes a critical card may be stuck under other cards so that no matter what you do, the
game cannot be won. You will learn to recognize these situations from the fact that there don't seem to be
any sensible moves left, and then the best thing to do is just give up and start a new game.

Just like in regular Solitaire, Star and Serpent Solitaire does not automatically identify for you
games that cannot be won or games that have no sensible moves left.
That's your job.
Major Arcana

Star and Serpent Solitaire also features the Major Arcana cards from Tarot, of which there are 22.
The Major Arcana cards are opponents in the game. They cannot be actively played with.

BACKGROUNDS
-----------

You can browse the backgrounds conveniently with the arrow keys - left and right arrow keys.
The colors of the backgrounds can be changed with the up and down arrow keys.

CUSTOM BACKGROUND
-----------------

You can also add your own 1920 x 1080 pixel background image to the game by copying your desired
image to the "custombackgrounds" folder of Star and Serpent Solitaire. The image must be a .png image and its name
must be "custom_background.png" (without the quotes).

Detailed instructions for Windows 10/11 operating systems:
----------------------------------------------------------

1) Open Windows File Explorer. It's the one with the yellow folder icon. Click it.
2) Then, when it's open, click the address bar of the file explorer. You should be able to write in it, so write without the quotes:
"%APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\custombackgrounds" and press enter, and it will throw you to the right folder.
3) Copy the 1920 x 1080 .png image file you want to the folder and name it "custom_background.png".
4) Done.

Detailed instructions for Ubuntu Linux operating system:
--------------------------------------------------------

1) Copy your desired 1920 x 1080 .png image to the folder: "~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custombackgrounds/" and name the image "custom_background.png". You can copy the image using your file manager or you can do it directly from the command line with the command:

cp "/home/Keijo/someimage.png" "~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custombackgrounds/custom_background.png"

Change "/home/Keijo/someimage.png" to the path and name of your image file. Do not remove the quotation marks.

2) Done.

General information about backgrounds:
--------------------------------------

Don't rename any .jpg or .gif or other image file to a .png file, because it won't work
that way. The image must actually be a .png image, and not just named as a .png image.

Then just start the game and if you did everything correctly, the image should appear in the game. If it's the wrong
size - that is, if it's not 1920 x 1080 pixels in size, then it may look strange in the game.
So the image should be 1920 x 1080 in size. 1920 pixels is the width of the image and 1080 pixels is the height of the image.

ADDING A SHADER TO YOUR CUSTOM BACKGROUND
-----------------------------------------

If you are a technically skilled PROGRAMMER who is not afraid of shader code
(or you are otherwise just good at copy-pasting),
then you can add a Godot 4.3 canvas_item shader to your custom background by
copying your Godot 4.3 shader here:

Windows 10/11:
--------------

"%APPDATA%\Godot\app_userdata\Star and Serpent
Solitaire\custombackgrounds\custom_background.shader"

Ubuntu Linux:
-------------

"~/.local/share/godot/app_userdata/Star and Serpent
Solitaire/custombackgrounds/custom_background.shader"

If the game finds this text file, it will try to load the shader code and
add it to the material of your own TextureRect
image. If you coded the shader correctly, the effect you coded will be
visible when you set your custom background as the background in the game.

AVAILABLE SHADER UNIFORM VARIABLES
----------------------------------

The game automatically provides several uniform variables that you can use
in your custom shader:

Mouse and Input:
----------------
- uniform vec2 mouse_position; - Normalized mouse position (0.0 to 1.0)
relative to screen size
Example: color = mix(color, vec4(1.0, 0.0, 0.0, 1.0), mouse_position.x);

Time Variables:
---------------
- uniform float time; - Time elapsed since the game started (in seconds)
- uniform float delta_time; - Time between frames (useful for smooth
animations)
Example: vec2 offset = vec2(sin(time * 2.0), cos(time * 1.5)) * 0.1;

Screen Information:
-------------------

- uniform vec2 screen_size; - Current viewport dimensions in pixels
- uniform float aspect_ratio; - Screen width/height ratio
Example: vec2 centered_uv = (UV - 0.5) * aspect_ratio + 0.5;

Game Integration:
-----------------

- uniform vec4 selected_color; - Current background color theme as RGBA
(0.0-1.0)
- uniform bool is_game_active; - True when a solitaire game is in progress
- uniform int cards_remaining; - Total number of cards remaining in play
Example: color = mix(color, selected_color, 0.5);
Example: float intensity = float(cards_remaining) / 52.0; // Normalize to 
0-1

SHADER EXAMPLES:
----------------

Simple color pulse with mouse interaction:
shader_type canvas_item;

uniform vec2 mouse_position;
uniform float time;
uniform vec4 selected_color;

void fragment() {
vec2 center = vec2(0.5, 0.5);
float dist = distance(UV, center);
float pulse = sin(time * 3.0) * 0.5 + 0.5;

// Mix between selected color and mouse-based color
vec4 mouse_color = vec4(mouse_position, 1.0, 1.0);
COLOR = mix(selected_color, mouse_color, pulse * dist);
}

Game-reactive background:
shader_type canvas_item;

uniform bool is_game_active;
uniform int cards_remaining;
uniform vec4 selected_color;
uniform float time;

void fragment() {
float card_intensity = float(cards_remaining) / 52.0;

if (is_game_active) {
// Animate when game is active
float wave = sin(UV.x * 10.0 + time * 2.0) * 0.1;
COLOR = selected_color * (0.8 + wave) * card_intensity;
} else {
// Static when no game active
COLOR = selected_color * 0.5;
}
}

NOTE! We do NOT offer support for problems related to custom shaders. This
is just a fun little feature for those who have the required technical skills.

CUSTOM CARD BACK
----------------

You can also add your own custom card back design to the game by copying
your desired
image to the "customcardbacks" folder of Star and Serpent Solitaire. The
image must be a .png image and its name
must be "custom_card_back.png" (without the quotes).

Detailed instructions for Windows 10/11 operating systems:
----------------------------------------------------------

1) Open Windows File Explorer. It's the one with the yellow folder icon.
Click it.
2) Then, when it's open, click the address bar of the file explorer. You
should be able to write in it, so write without the quotes:
"%APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\customcardbacks" 
and press enter, and it will throw you to the right folder.
3) Copy the .png image file you want to the folder and name it 
"custom_card_back.png".
4) Done.

Detailed instructions for Ubuntu Linux operating system:
--------------------------------------------------------

1) Copy your desired .png image to the folder: 
"~/.local/share/godot/app_userdata/Star and Serpent
Solitaire/customcardbacks/" and name the image "custom_card_back.png". You
can copy the image using your file manager or you can do it directly from
the command line with the command:

cp "/home/Keijo/someimage.png" "~/.local/share/godot/app_userdata/Star and 
Serpent Solitaire/customcardbacks/custom_card_back.png"

Change "/home/Keijo/someimage.png" to the path and name of your image file. 
Do not remove the quotation marks.

2) Done.

General information about custom card backs:
--------------------------------------------

Don't rename any .jpg or .gif or other image file to a .png file, because it
won't work
that way. The image must actually be a .png image, and not just named as a 
.png image.

The best way to create your custom card back is to open the existing 
custom_card_back.png file in a paint program 
and edit it to your liking. The image should be 440 x 708 pixels in size. 
440 pixels is the width of the image 
and 708 pixels is the height of the image.

Then just start the game and if you did everything correctly, your custom 
card back design should appear as the last option in Settings > Deck Back 
Designs menu, labeled "Custom Card Back". The game will automatically create
a template file for you if none exists, which you can then replace with 
your own design.

For best results, maintain the 440 x 708 pixel dimensions and keep the 
portrait orientation to match the other card backs in the game.

# Peliopas - Suomi
                     
TERVEHDYS JA TERVETULOA, YSTÄVÄ!
--------------------------------

Hei, kiitti tosi paljon, kun ostit meidän pelin. Tää on Tähti ja käärme pelistudion eka julkaisu,
joten se merkitsee meille erityisen paljon, että on noin mahtavia tyyppejä, jotka tukee aloittelevaa
pelinkehittäjää. Oikeasti, kiitos. Toivottavasti tykkäät meidän pelistä.


BUGIT, OHJELMOINTIVIRHEET, ONGELMAT, PELIN KAATUILU
---------------------------------------------------

Jos sulla on yhtään mitään ongelmia pelin kanssa, niin ota meihin yhteyttä epäröimättä ja me tehdään
parhaamme, että saadaan ongelmat ratkaistua. Peli on kyllä testattu melko perusteellisesti, mutta
aina voi olla esim. yhteensopivuusongelmia eri alustoilla, joita ei ole pystynyt ennakoimaan
tai edes kuvittelemaan etukäteen.


NO MITEN TÄTÄ PELATAAN?
-----------------------

Lyhyesti:
---------

Niinkuin normaalia pasianssia, mutta Tähti ja Käärme Pasianssissa on perinteisen 52 kortin
sijaan 56 korttia. Ylimääräiset 4 korttia ovat hovipoika kortit, joiden arvo on 11, jätkien 12,
rouvien 13 ja kunkkujen 14. Jos osaat pelata tavallista pasianssia, niin osaat nyt pelata
Tähti ja Käärme Pasianssia. Muista vaan, että sen jätkän päälle ei tule kymppiä vaan hovipoika!

Pidempi selitys:
----------------

Pasianssin tavoitteena on saada kaikki kortit neljään oikeassa ylänurkassa olevaan voittopinoon.
Vain ässät voi laittaa voittopinojen pohjalle, kakkoset tulee ässien päälle, kolmoset kakkosten päälle
ja niin edelleen aina kuninkaaseen asti.

Kortit laitetaan voittopinoihin maittain: kupit (eli hertat) kuppien päälle, miekat (eli padat) miekkojen
päälle, lantit (eli ruudut) lanttien päälle ja sauvat (eli ristit) sauvojen päälle.

Ässät on ykkösiä, hovipojat on 11, jätkät on 12, rouvat on 13 ja kunkut on 14, ja kaikilla muilla
korteilla on normaali oma numeroarvonsa, joka on merkitty korttiin.

Pöytäpinoissa (7 pinoa alhaalla) järjestys on käänteinen voittopinoihin nähden: vain kunkun voi laittaa
tyhjään pöytäpaikkaan. Kunkun päälle tulee rouva, rouvan päälle jätkä, jätkän päälle hovipoika, hovipojan
päälle kymppi, kympin päälle ysi jne. - ja kakkosen päälle tulee ässä.

Pöytäpinoissa tulee vuorotellen musta (miekat ja sauvat) tai punainen (maljat ja lantit) kortti. Eli jos
sulla on maljojen kuningas pöydässä, joka on punainen kortti, niin sen päälle voi laittaa ainoastaan
miekkojen tai lanttien rouvan, jotka on mustia kortteja. Sitten seuraavaksi tulee taas punainen jätkä,
sitten musta hovipoika, sitten punainen kymppi, sitten musta ysi - vuorotellen musta ja punainen
arvossa aleneva kortti.

Pakasta käännetään poistopakkaan kolme korttia kerrallaan, joista vain päällimmäisen kortin voi raahata
ja siirtää sille sopivaan pinoon tai sopivan kortin päälle. Eli vain ässät voi raahata ylös tyhjään
voittopinoon ja vain kunkut voi raahata tyhjään pöytäpinoon. Ja kortit voi raahata muiden korttien
päälle sääntöjen mukaan, kuten tuossa yllä selitettiin.

Pöytäpinoista pöytäpinoihin kortteja voi raahata yhden tai useampia kerralla. Voittopinoihin voi siirtää
vain yhden kortin kerrallaan ja poistopakasta voi siirtää yhden kortin kerrallaan.

Voittopinoista voi myös siirtää kortteja takaisin pöytäpinoihin. Siitä voi joskus olla taktista etua
jos kortteja ei muutoin saa vapautettua tai siirrettyä poistopakasta pöytään.

Pöytäpinoja käytetään korttien järjestelyyn ja taktikointiin, jotta niitä saadaan siirrettyä
voittopinoihin. Kortit kannattaa vapauttaa muiden korttien alta mahdollisimman nopeasti.

Pakka sekoitetaan satunnaisesti ja aivan kuten tavallisessa pasianssissa, jokaista peliä ei voi voittaa.
Joskus joku kriittinen kortti saattaa jäädä muiden korttien alle niin, että vaikka tekisit mitä, niin
peliä ei pysty voittamaan. Tällaiset tilanteet oppii tunnistamaan siitä, että jäljellä ei näytä olevan
mitään järkeviä siirtoja ja silloin parasta on vain luovuttaa ja aloittaa uusi peli.

Aivan kuten tavallisessa pasianssissa, Tähti ja Käärme Pasianssi ei tunnista automaattisesti sinun
puolestasi pelejä joita ei voi voittaa tai pelejä, joissa ei ole enää järkeviä siirtoja jäljellä.
Se on sun homma. 

Iso arkana
----------

Tähti ja Käärme Pasianssissa on myös tarotista tutut ison arkanan kortit joita on 22 kappaletta.
Ison arkanan kortit ovat pelissä vastustajia. Niillä ei voi aktiivisesti pelata.


TAUSTAKUVAT
-----------

Taustakuvia voi selata näppärästi nuolinäppimillä - vasen ja oikea nuolinäppäin.
Taustakuvien värejä voi vaihtaa ylös ja alas nuolinäppäimillä.

OMA TAUSTAKUVA
--------------

Pystyt lisäämään peliin myös oman 1920 x 1080 pikseliä kooltaan olevan taustakuvan kopioimalla haluamasi
kuvan Tähti ja Käärme Pasianssin "custombackgrounds" kansioon. Kuvan pitää olla .png kuva ja sen nimenä
tulee olla "custom_background.png" (ilman lainausmerkkejä).

Tarkemmat ohjeet Windows 10/11 käyttöjärjestelmille:
----------------------------------------------------

1) Avaa Windowsin tiedostoselain eli enklanniksi Windows File Exporer. Se on se missä on se keltainen
kansio kuvakkeena. Klikkaa sitä.
2) Sit, kun se on auki, niin klikkaa sen tiedostoselaimen osoitepalkkia. Siihen pitäis pystyä sitten 
kirjoittamaan, niin kirjoita siihen ilman lainausmerkkejä:
"%APPDATA%\Godot\app_userdata\Star and Serpent Solitaire\custombackgrounds" ja paina enteriä, niin se
heittää sut oikeaan kansioon.
3) Kopioi kansioon haluamasi 1920 x 1080 kokoinen .png kuvatiedosto ja anna sille nimeksi
"custom_background.png".
4) Valmis.

Tarkemmat ohjeet Ubuntu Linux käyttöjärjestelmälle:
---------------------------------------------------

1) Kopioi haluamasi 1920 x 1080 kokoinen .png kuva kansioon:
"~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custombackgrounds/" kansioon ja anna kuvalle nimeksi
"custom_background.png". Voit kopioida kuvan käyttämälläsi tiedostonhallintaohjelmalla tai voit tehdä sen suoraan
komentoriviltä komennolla:

cp "/home/Keijo/jokukuva.png" "~/.local/share/godot/app_userdata/Star and Serpent Solitaire/custombackgrounds/custom_background.png"

Vaihda "/home/Keijo/jokukuva.png" tilalle kuvatiedostosi polku ja nimi. Älä poista lainausmerkkejä.

2) Valmis.

Yleistä taustakuvista:
----------------------

Älä sitten nimeä uusiksi mitään .jpg tai .gif tai muuta kuvatiedostoa .png tiedostoksi, koska se ei toimi
silleen. Sen kuvan pitää olla oikeasti .png kuva, eikä vaan nimetty .png kuvaksi.

Sit vaan peli käyntiin ja jos teit kaiken oikein, niin sen kuvan pitäis näkyä pelissä. Jos se on väärän
kokoinen - eli jos se ei ole 1920 x 1080 pikseliä kooltaan, niin se sit voi näyttää oudolta pelissä.
Eli kuvan kannattaa olla 1920 x 1080 kokoinen. 1920 pikseliä on kuvan leveys ja 1080 pikseliä on kuvan korkeus.

OMAN TAUSTAKUVAN SHADERIN LISÄÄMINEN
------------------------------------

Jos olet teknisesti taitava OHJELMOIJA, joka ei pelkää shader-koodia  
(tai olet muuten vain hyvä copy-pasteamaan),  
voit lisätä Godot 4.3 canvas_item -shaderin omaan taustakuvaasi  
kopioimalla Godot 4.3 shaderisi tänne:

Windows 10/11:
--------------

"%APPDATA%\Godot\app_userdata\Star and Serpent  
Solitaire\custombackgrounds\custom_background.shader"

Ubuntu Linux:
-------------

"~/.local/share/godot/app_userdata/Star and Serpent  
Solitaire/custombackgrounds/custom_background.shader"

Jos peli löytää tämän tekstitiedoston, se yrittää ladata shader-koodin ja  
lisätä sen oman TextureRect-kuvasi materiaaliin.  
Jos koodasit shaderin oikein, tekemäsi efekti näkyy, kun asetat oman  
taustakuvasi pelissä taustaksi.

KÄYTETTÄVISSÄ OLEVAT SHADERIN UNIFORM-MUUTTUJAT
-----------------------------------------------

Peli tarjoaa automaattisesti useita uniform-muuttujia, joita voit käyttää  
omassa shaderissasi:

Hiiri ja syöte:
---------------
- uniform vec2 mouse_position; – Normalisoitu hiiren sijainti (0.0 – 1.0)  
suhteessa näytön kokoon  
Esimerkki: color = mix(color, vec4(1.0, 0.0, 0.0, 1.0), mouse_position.x);

Aikamuuttujat:
--------------
- uniform float time; – Aika, joka on kulunut pelin käynnistymisestä (sekunteina)  
- uniform float delta_time; – Kehysten välinen aika (hyödyllinen sulaville animaatioille)  
Esimerkki: vec2 offset = vec2(sin(time * 2.0), cos(time * 1.5)) * 0.1;

Näytön tiedot:
--------------

- uniform vec2 screen_size; – Nykyisen näkymän koko pikseleinä  
- uniform float aspect_ratio; – Näytön leveys/korkeus-suhde  
Esimerkki: vec2 centered_uv = (UV - 0.5) * aspect_ratio + 0.5;

Peli-integraatio:
-----------------

- uniform vec4 selected_color; – Nykyinen taustavärin teema RGBA-muodossa  
(0.0–1.0)  
- uniform bool is_game_active; – True, kun pasianssipeli on käynnissä  
- uniform int cards_remaining; – Korttien kokonaismäärä, jotka ovat vielä pelissä  
Esimerkki: color = mix(color, selected_color, 0.5);  
Esimerkki: float intensity = float(cards_remaining) / 52.0; // Normalisoitu välille 0–1

SHADER-ESIMERKKEJÄ:
-------------------

Yksinkertainen väripulssi hiiren liikkeellä:  
--------------------------------------------

shader_type canvas_item;

uniform vec2 mouse_position;
uniform float time;
uniform vec4 selected_color;

void fragment() {
    vec2 center = vec2(0.5, 0.5);
    float dist = distance(UV, center);
    float pulse = sin(time * 3.0) * 0.5 + 0.5;

    // Sekoitus valitun värin ja hiireen perustuvan värin välillä
    vec4 mouse_color = vec4(mouse_position, 1.0, 1.0);
    COLOR = mix(selected_color, mouse_color, pulse * dist);
}

Peliin reagoiva tausta:
-----------------------

shader_type canvas_item;

uniform bool is_game_active;
uniform int cards_remaining;
uniform vec4 selected_color;
uniform float time;

void fragment() {
    float card_intensity = float(cards_remaining) / 52.0;

    if (is_game_active) {
        // Animaatio kun peli on aktiivinen
        float wave = sin(UV.x * 10.0 + time * 2.0) * 0.1;
        COLOR = selected_color * (0.8 + wave) * card_intensity;
    } else {
        // Staattinen, kun peli ei ole käynnissä
        COLOR = selected_color * 0.5;
    }
}

HUOM! Emme tarjoa tukea ongelmiin, jotka liittyvät omiin shadereihin.
Tämä on vain pieni hauska lisäominaisuus niille, joilla on tarvittavat tekniset taidot.

