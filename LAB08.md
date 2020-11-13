# Vývoj webových aplikací - JavaScript

## Obsah
- JavaScript - úvod
- JavaScript - jak ho použít
- Základy programování v JS
- Domácí úkol, způsob odevzdání kódu

## JavaScript - úvod
- programovací jazyk, který může být spuštěn přímo v browseru (tip: také na serveru)
- dynamicky typovaný = typ proměnné se může měnit a vyhodnocuje se za běhu (protiklad je staticky typovaný jazyk, např. Java)
- 100% podpora v moderních prohlížečích
- pomocí JS lze:
  - dynamicky manipulovat s HTML elementy, atributy, texty, apod., 
  - ovládat některé funkcionality prohlížeče,
  - volat HTTP požadavky pro získávání dat ze serveru, ...
- verze JS: ECMASCript 6 (2015) -  http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf
- compatibility table: https://kangax.github.io/compat-table/es6/
- ECMAScript 6 features: http://es6-features.org/
- JavaScript není Java. Nenechte se zmást tím názvem. Většina syntaxí a konvence psaní kódu není stejná. 
- budeme se učit:
  - syntax, data types, variables
  - strings, arrays, objects, methods
  - loops, conditionals, functions
  - DOM, Events, Form validation
  - Browser API, AJAX...

## JavaScript v prohlížeči - jak ho použít
- v konzoli - hlavně pro manuální testování přes výstupy a ladění chyb
- vkládáním skriptu do HTML - tím se skript spustí při načtení stránky
- způsoby
  - `inline` - do určitých atributů, např. `onclick="..."` - **není povoleno ve studentských pracích**
  - `head` - do tagu `<script>` v headu - **není povoleno ve studentských pracích**
  - `body` - do tagu `<script>` v body - **není povoleno ve studentských pracích**
  - `external` - odkaz na JS soubor pomocí tagu `<script src="...">`, který se dává na konci tagu `<body>`
- příklad:
```js
// soubor ./js/main.js      <-- tenhle řádek je komentář
console.log('Ahoj světe');
```
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>One-punch example</title>
</head>
<body>
  <h1>One-punch page</h1>
  <p>One-punch paragraph</p>
  <script src="./js/main.js"></script>
</body>
</html>
```

## Základy programování v JS
- http://www.w3schools.com/js/js_syntax.asp
- https://developer.mozilla.org/en-US/docs/Web/JavaScript
- https://github.com/4iz268/cviceni/tree/master/08-js-uvod/

![image](https://user-images.githubusercontent.com/20724910/67956758-e7240400-fbf4-11e9-8ed7-98e4c2e4bd48.png)

![image](https://user-images.githubusercontent.com/20724910/98307503-2cc49b00-1fc6-11eb-844e-fdf1b2c10fd4.png)

![image](https://user-images.githubusercontent.com/20724910/67991249-d7c6aa00-fc38-11e9-8301-6d7a9c7d4ada.png)

![image](https://user-images.githubusercontent.com/20724910/67956973-35390780-fbf5-11e9-993f-2822e41d39bd.png)

![image](https://user-images.githubusercontent.com/20724910/67957217-9234bd80-fbf5-11e9-8b72-8ceaa771a6ec.png)

![image](https://user-images.githubusercontent.com/20724910/67957630-2f8ff180-fbf6-11e9-81ca-6d50f8277eeb.png)

- https://hackernoon.com/the-art-of-naming-variables-52f44de00aad
- Práce na cvičení: 
  - vytvořte soubor `main.js` a nalinkujte ho na stránku `index.html`
  - vyzkoušejte si deklaraci všech zmíněných datových typů společně s vytvořením proměnných
  - pro kontrolu datového typu vypište na konzoli hodnoty všech deklarovaných proměnných včetně názvů jejich typů (pomocí `typeof`)
  - vytvořte si funkci, která dokáže vynásobit 3 čísla `a`, `b`, a `c` (pokud to jde) a vrátit výsledek
  - sepište si sezam alespoň 5 ovocí, zvířat nebo měst, a uložte je do pole pod odpovídající proměnnou
  - vytvořte si objekt s informacemi o nějakém prodejním artiklu (kniha, auto, mobil, rohlík, ...), tj. bude obsahovat např. následující údaje: název, cena, měna, hmotnost, měrná jednotka, počet skladem, dostupnost, ...
  - vypište na konzoli výsledek porovnávání dvou číselných hodnot, zda jsou si rovny, nebo jedna je menší/větší než druhá
  - vypište na konzoli výsledek porovnávání dvou retězcových hodnot
  - vytvořte funkci, která dokáže vypsat na konzoli smysluplnou oznamovací větu o Vašem jménu, věku, kde a co studujete, přičemž Tyto informace budou předány do parametru této funkce v podobě objektu

![image](https://user-images.githubusercontent.com/20724910/67957377-c7d9a680-fbf5-11e9-8f7c-7c88bf1dddde.png)

![image](https://user-images.githubusercontent.com/20724910/67957521-096a5180-fbf6-11e9-840e-4bc74eaa9140.png)

- Práce na cvičení:
  - vytvořte funkci, která vypíše kategorii věku člověka podle zadaného věku v argumentu funkce. https://www.statcan.gc.ca/eng/concepts/definitions/age2
  - vytvořte funkci, která vypíše na konzoli pod sebou všechny položky pole, které dostane na argumentu
  - vytvořte funkci, která odebere první a poslední prvek z pole, a toto změněné pole vrátí

## Domácí úkol
- Vyřešte úlohy, které jsou uvedené v následujícím souboru:
  - https://github.com/nvbach91/4IZ268-2020-2021-ZS/blob/master/www/nguv03/cv08x/homework.js
- Vypracovaný JS soubor připojte do HTML stránky s nadpisem "JavaScript is awesome!". Tuto stránku společně s JS souborem nahrajte na server eso a na GitHub přes Pull Request - [Návod](https://github.com/nvbach91/4IZ268-2020-2021-ZS/wiki/Postup-odevzdani-DU-pres-Pull-Request)
- Termín odevzdání **19.11.2020 23:59:59**

## Příště
- operace nad řetězci (string)
- dokumentový objekt DOM
- event handlery
- browser API, globální objekty a funkce
- manipulace s elementy v DOM
- formuláře a jejich prvky
