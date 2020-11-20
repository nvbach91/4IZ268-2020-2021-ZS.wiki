# Vývoj webových aplikací - JavaScript

## Oprava domácího úkolu (JavaScript)
- Pokud byste chtěli dostat nějakou hodnotu současného datumu, lze využít `new Date()`
- new Date().getFullYear()
- použít jen jeden z následujících 2 způsobů deklarace funkce
```js
var add = function () {} 
//vs 
function add() {}
```
- nešetřit s názvy proměnných stylem S, V, ... ale area, volume, ...
- nezapomenout na ukončení příkazu pomocí středníku
- nezapomenout na vrácení výsledku z funkce pro další použití jinde (úlohy 9 a 10)
- vždy používat === pro porovnávání hodnot
- naformátovat kód
- pokud funkce vrátí true/false, je možné vynechat === true
- názvy proměnných i funkcí v angličtině a podle doporučené konvence
- kontrola číselných argumentů isNaN, typeof
- `if { return ...}` pak netreba `else`
- `var` nepouzivat, nezapomenout na `let`, `const`
- přepoužít funkci
- camelCase vs PascalCase


## Obsah
- String operations and methods
- DOM manipulation
- JavaScript events
- Formulář: button a input
- DEMO: todo list/pokedex
- Domácí úkol

## String operations and methods

![image](https://user-images.githubusercontent.com/20724910/67966253-daf37300-fc03-11e9-99e0-404a783bb941.png)

![image](https://user-images.githubusercontent.com/20724910/67966304-f5c5e780-fc03-11e9-9bd8-321d4c3c923c.png)

## DOM manipulation

![image](https://user-images.githubusercontent.com/20724910/67966374-155d1000-fc04-11e9-834a-bd1b3d8d1df2.png)

![image](https://user-images.githubusercontent.com/20724910/69390600-17c8fc00-0cd0-11ea-8446-f408e87dd19c.png)


## JavaScript events

![image](https://user-images.githubusercontent.com/20724910/67966584-6b31b800-fc04-11e9-8177-01084ea6e462.png)

## Formulář: form, input, button
```html
<form id="registration-form">
  <div class="form-row">
    <label>E-mail</label>
    <input type="email" name="email" placeholder="Your email">
  </div>
  <div class="form-row">
    <label>E-mail</label>
    <input type="password" name="password" placeholder="Your password">
  </div>
  <button class="submit-button">Submit</button>
</form>
```

## Demo: todo list/pokedex
- Create a TODO list
  - Create new todo items with custom names
  - Show item name after clicking on an item
  - Highlight the clicked item
  - Remove individual items
  - Remove all items
  - https://github.com/nvbach91/4IZ268-2020-2021-ZS/tree/master/www/nguv03/cv09x/pokedex

## Domácí úkol
- Vyřešte následující úlohu a nahrajte řešení na server eso tak, aby bylo dostupné přes odkaz (doplňte xname) https://eso.vse.cz/~xname/cv09/homework/ + odevzdat přes GitHub PullRequest - [návod](https://github.com/nvbach91/4IZ268-2020-2021-ZS/wiki/Postup-odevzdani-DU-pres-Pull-Request)
- Zadání: https://github.com/nvbach91/4IZ268-2020-2021-ZS/tree/master/www/nguv03/cv09x/homework
- Termín odevzdání **26.11.2020 23:59:59**

## Příště
- Formuláře jejich prvky
- JSON, AJAX
- API služby
- jQuery
