## Analyseren
> maandag 4 december 2023

Afgelopen maandag starten we met de deeltaak creative coding. Uit de conceptroulette generator kwam de volgende combinatie uit:

`Grumpy Risoprint scroll animation`

<img width="1463" alt="Scherm­afbeelding 2023-12-04 om 15 06 01" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/bb4dff15-7f84-43eb-919f-b3335f5d49c1">

Vervolgens ben ik op Pinterest inspiratie gaan zoeken over risoprint en misschien wat scroll animaties.

<img width="1352" alt="Scherm­afbeelding 2023-12-08 om 11 41 01" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/d04e0e73-5c9d-4663-b78a-2568c574a4cd">

## Ontwerpen

Na het onderzoeken ben ik gaan ontwerpen. Zo heb ik wat schetsen gemaakt.


Ook heb ik een figma ontwerp gebouwd.

<img width="1325" alt="Scherm­afbeelding 2023-12-08 om 11 50 15" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/130c909e-83b9-4eca-a000-e9ebf28e6107">

[Bekijk het prototype](https://www.figma.com/proto/VAZhSc3c7BV0v56uAOQ79S/2023-s17-creative-coding?page-id=0%3A1&type=design&node-id=19-334&viewport=-60%2C-471%2C0.45&t=VtnCIYTCIQSJfzO0-1&scaling=scale-down&starting-point-node-id=19%3A334)

## Bouwen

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

## Testen