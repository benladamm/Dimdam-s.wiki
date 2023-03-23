The advantage of our translator is that it uses the cache to respond faster to translations already made without going through the api but directly through the cache !
To use the package's ``translator`` function you must first declare ``translator``:
```js
const { translator } = require("dimdams")
```
once done to translate your text you must use the ``translator`` function with your text and the output language:
```js
await translator("your text", { to: "en"})
```
you need to replace ``your text`` with your text and ``en`` with the output language abbreviation.
Exemple:
```js
const { translator } = require("dimdams")

let text = "Hi, I am using dimdam's translation !"
let lang = "fr"
let result = await translator(text, { to: lang })
console.log(result.text)
```
what will get you:
```
Salut, j'utilise la traduction dimdam's !
```

To use the loader you must do the following before translating your text (preferably in the main file of your project):
```js
const { translator } = require("dimdams")

await translator.loadLanguages(["en", "es"], ["Salut", "Comment vas tu ?"])
```
In this code I loaded "Salut" and "Comment vas tu ?" in English and Spanish.
You can use this code as a base and adapt it, for example, to load data from a json file in all the languages you need.

List of available languages:
```
    af: Afrikaans,
    sq: Albanian,
    am: Amharic,
    ar: Arabic,
    hy: Armenian,
    az: Azerbaijani,
    eu: Basque,
    be: Belarusian,
    bn: Bengali,
    bs: Bosnian,
    bg: Bulgarian,
    ca: Catalan,
    ce: Cebuano,
    ny: Chichewa,
    zh-cn: Chinese Simplified,
    zh-tw: Chinese Traditional,
    co: Corsican,
    hr: Croatian,
    cs: Czech,
    da: Danish,
    nl: Dutch,
    en: English,
    eo: Esperanto,
    et: Estonian,
    tl: Filipino,
    fi: Finnish,
    fr: French,
    fy: Frisian,
    gl: Galician,
    ka: Georgian,
    de: German,
    el: Greek,
    gu: Gujarati,
    ht: Haitian Creole,
    ha: Hausa,
    haw: Hawaiian,
    iw: Hebrew,
    hi: Hindi,
    hmn: Hmong,
    hu: Hungarian,
    is: Icelandic,
    ig: Igbo,
    id: Indonesian,
    ga: Irish,
    it: Italian,
    ja: Japanese,
    jw: Javanese,
    kn: "Kannada,
    kk: Kazakh,
    km: Khmer,
    ko: Korean,
    ku: Kurdish (Kurmanji),
    ky: Kyrgyz,
    lo: Lao,
    la: Latin,
    lv: Latvian,
    lt: Lithuanian,
    lb: Luxembourgish,
    mk: Macedonian,
    mg: Malagasy,
    ms: Malay,
    ml: Malayalam,
    mt: Maltese,
    mi: Maori,
    mr: Marathi,
    mn: Mongolian,
    my: Myanmar (Burmese),
    ne: Nepali,
    no: Norwegian,
    ps: Pashto,
    fa: Persian,
    pl: Polish,
    pt: Portuguese,
    pa: Punjabi,
    ro: Romanian,
    ru: Russian,
    sm: Samoan,
    gd: Scots Gaelic,
    sr: Serbian,
    st: Sesotho,
    sn: Shona,
    sd: Sindhi,
    si: Sinhala,
    sk: Slovak,
    sl: Slovenian,
    so: Somali,
    es: Spanish,
    su: Sundanese,
    sw: Swahili,
    sv: Swedish,
    tg: Tajik,
    ta: Tamil,
    te: Telugu,
    th: Thai,
    tr: Turkish,
    uk: Ukrainian,
    ur: Urdu,
    uz: Uzbek,
    vi: Vietnamese,
    cy: Welsh,
    xh: Xhosa,
    yi: Yiddish,
    yo: Yoruba,
    zu: Zulu
```