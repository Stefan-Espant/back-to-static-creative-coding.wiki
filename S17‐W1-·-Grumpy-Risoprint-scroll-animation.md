## Analyseren
> maandag 4 december 2023

Afgelopen maandag starten we met de deeltaak creative coding. Uit de conceptroulette generator kwam de volgende combinatie uit:

`Grumpy Risoprint scroll animation`

<img width="1463" alt="Scherm­afbeelding 2023-12-04 om 15 06 01" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/bb4dff15-7f84-43eb-919f-b3335f5d49c1">

Vervolgens ben ik op Pinterest inspiratie gaan zoeken over risoprint en misschien wat scroll animaties.

<img width="1352" alt="Scherm­afbeelding 2023-12-08 om 11 41 01" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/d04e0e73-5c9d-4663-b78a-2568c574a4cd">

## Ontwerpen
> maandag 4 december 2023

Na het onderzoeken ben ik gaan ontwerpen. Zo heb ik wat schetsen gemaakt.


Ook heb ik een figma ontwerp gebouwd.

<img width="1325" alt="Scherm­afbeelding 2023-12-08 om 11 50 15" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/130c909e-83b9-4eca-a000-e9ebf28e6107">

[Bekijk het prototype](https://www.figma.com/proto/VAZhSc3c7BV0v56uAOQ79S/2023-s17-creative-coding?page-id=0%3A1&type=design&node-id=19-334&viewport=-60%2C-471%2C0.45&t=VtnCIYTCIQSJfzO0-1&scaling=scale-down&starting-point-node-id=19%3A334)

## Bouwen
> woensdag 6 december 2023

Voor het bouwen heb ik gebruik gemaakt van diverse practices. 
Onder anderen:
* mix-blend-mode
* scroll animation
* grain effect 

```css
.circles div span {
    animation: linear fade-in-on-enter--fade-out-on-exit;
    animation-timeline: view();
    aspect-ratio: 1/1;
    border-radius: 50%;
    display: block;
    filter: blur(4px);
    height: auto;
    mix-blend-mode: color-burn;
    position: absolute;
    transform: translateY();
    z-index: 10;
}
```

De cirkel en vierkanten maken gebruik van de mix blend mode om het doorschijnende effect te krijgen.

```css
    mix-blend-mode: color-burn;
```

Om het grain effect te krijgen, had ik een ruis afbeelding op de main gezet.

```css
main {
    background-attachment: local;
    background-image: url(/assets/noise.png);
    background-repeat: repeat-y;
    background-size: contain;
    height: 100vh;
    opacity: 1;
    overflow-x: hidden;
    overflow-y: scroll;
    position: relative;
    width: 100%;
}
```

Tot slot probeerde ik een nieuwe scroll animation uit. Mijn docent Krijn herinnerde mij aan een website van Brammus van Damme met verschillende voorbeelden van scroll animations. Ik koos de fly-in, fly-out effect om de cirkels te laten verschijnen.

In pakte deze functie in een `supports` query

```css
    animation: linear fade-in-on-enter--fade-out-on-exit;
    animation-timeline: view();
```

```css
@supports(animation-timeline: view()) {
    @keyframes fade-in-on-enter--fade-out-on-exit {
        entry 0%  {
            opacity: 0;
            transform: translateY(100%);
        }
        entry 100%  {
            opacity: 1;
            transform: translateY(0);
        }
        exit 0% {
            opacity: 1;
            transform: translateY(0);
        }
        exit 100% {
            opacity: 0;
            transform: translateY(-100%);
        }
    }
    .circles div span {
        animation: linear fade-in-on-enter--fade-out-on-exit;
        animation-timeline: view();
    }
}
```

Ik deelde de bron waar ik de scroll animatie vandaan had met iedereen in Teams.

<img width="849" alt="Scherm­afbeelding 2023-12-08 om 13 06 28" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/b02eb9f4-434b-48e6-8850-45621af5756a">



## Testen
> donderdag 7 december 2023

Tot slot was ik nog benieuwd hoe goed mijn pagina scoorde, dus voerde ik nog een Lighthouse test uit.
Volgens de opdracht was het geen must, maar de bevindingen uit die test zijn wel interessant.

<img width="217" alt="Scherm­afbeelding 2023-12-08 om 12 27 06" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/e1b81837-a219-46c4-b256-c2c2b4c1104e">

## Presentatie Design critique
> woensdag 6 december 2023 

Afgelopen woensdag presenteerde ik mijn werk. Ik liet ze mijn pinterest verzameling en figma ontwerp zien hoe ik mijn spike omzetten in een ontwerp.

De feedback die ik kreeg legde ik vast.

<img width="1039" alt="Scherm­afbeelding 2023-12-08 om 13 38 25" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/51f4c938-757f-45e9-ae3b-b86c20ece714">
