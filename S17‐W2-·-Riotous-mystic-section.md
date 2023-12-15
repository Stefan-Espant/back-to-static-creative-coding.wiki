# Output Conceptroulette 🎁
> maandag 11 december 2023

Tijdens de tweede spike schotelde de generator de volgende combinatie:

`Riotous mystic section`

<img width="1464" alt="Scherm­afbeelding 2023-12-11 om 15 08 57" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/0a7d2e9e-99cf-4237-a489-8b60ab432498">

# Onderzoek 🔬
> maandag 11 december 2023

Om een concept te creëren ben ik vervolgens op Pinterest op zoek gegaan naar inspiratie.

<img width="1352" alt="Scherm­afbeelding 2023-12-13 om 13 03 03" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/734e314e-66c0-4e98-8a98-311db8d277e5">

<img width="1348" alt="Scherm­afbeelding 2023-12-13 om 13 02 49" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/e22515c9-63ff-4390-9ca2-7a87ee701780">

# Ontwerp 🎨
> maandag 11 december 2023

## Schetsen ✍️

Daarna ben ik gaan schetsen. Ik maakte drie verschillende variaties en koos daaruit de eerste.

<img width="477" alt="Scherm­afbeelding 2023-12-13 om 13 31 44" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/d47fcdc9-a213-4838-b438-0875c6332f84">

<img width="503" alt="Scherm­afbeelding 2023-12-13 om 13 31 54" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/05bcf347-4b59-4f4c-9a13-3d92fb7d8d61">

<img width="500" alt="Scherm­afbeelding 2023-12-13 om 13 31 47" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/d5194109-f3fa-4260-99df-92d4d8409b45">

## Figma 💻
> maandag 11 december 2023

Nadat ik mijn schets had gekozen dook in Figma en werkte ik het verder uit.

<img width="740" alt="Scherm­afbeelding 2023-12-11 om 16 42 06" src="https://github.com/Stefan-Espant/back-to-static-creative-coding/assets/89298385/9dfd31ea-9ef8-4119-a87b-34f5052bb998">

# Bouwen 🏗️
> dinsdag 12 december 2023

Na het ontwerpen ben ik overgegaan in het bouwen. Voor de vlammen vond ik een codepen die door Three.js mogelijk was gemaakt.

[Bekijk de inspiratie](https://codepen.io/janeRivas/pen/xxRoOxa)

## HTML 

De structuur bouwde ik alsvolgt op. Ik zette een section op met daarbinnen twee articles. Eentje voor de titel en de andere voor het formulier om een signup section mogelijk te maken.

```html
                <article>
                    <div>
                        <h1>Join the 
                            <span>rebellion</span>
                        </h1>
                    </div>
                </article>
```

Het formulier bouwde ik semantisch op en gaf ik een functie die ik van Tim kreeg.

```html
                <article class="subscribe">
                    <form action="https://api.web3forms.com/submit" method="post">
                        <label>naam</label>
                        <input type="hidden" name="access_key" value="8735d1d4-b64e-4bc6-a042-4f1e1a8c1ce5">
                        <input type="text" inputmode="name" />

                        <label>e-mail</label>
                        <input type="text" inputmode="email" />
                        <div class="h-captcha" data-captcha="true"></div>
                        <button type="submit">verzenden</button>
                        
                    </form>
                </article>
```

## CSS

Voor de stijling van de site gebruikte ik divers fotomateriaal om het een realistisch effect te geven. 

Zo had de body een afbeelding van metaal net als de tweede section
```css
body {
    background-size: cover;
    position: relative;
    overflow: hidden;
    background-image: url(assets/metallic.jpg);
}

article:last-child {
    width: clamp(20rem, 100%, 30rem);
    aspect-ratio: 1/1;
    background: #f6f6f6;
    background-repeat: no-repeat;
    background-size: contain;
    object-fit: contain;
    box-shadow: 20px 20px 0 0 #1d1d1d9e;
    margin: auto;
    padding: 1rem;
    position: relative;
}
```



## JavaScript

Om de vlammen mogelijk te maken had ik gebruik gemaakt van ThreeJS van een bron die ik vond. 
Tevens zetten ik comments neer om duidelijk te maken wat de functie inhoud.

ThreeJS maakt gebruik van een scene waar binnen het effect mogelijk word gemaakt:

```js
/** Opzetten van je scene */
const scene = new THREE.Scene();
```

Ook gebruikt het een camera om het perspectief aan te geven waaruit de gebruiker het object ziet.

```js
/** Opzetten van een perspectiefcamera */
const camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.001, 1000);
camera.position.set(0, 0, 2);
```

ThreeJS is ook verantwoordelijk voor de schaalbaarheid
```js
/** Event handler voor venstergrootte wijzigen */
const resize = () => {
  renderer.setSize(window.innerWidth, window.innerHeight);

  camera.aspect = window.innerWidth / window.innerHeight;
  camera.fov = 2 * (180 / Math.PI) * Math.atan(1 / (2 * camera.position.z));
  camera.updateProjectionMatrix();

  if (window.innerWidth / window.innerHeight > 1) {
    mesh.scale.x = mesh.scale.y = window.innerWidth / window.innerHeight;
  }

  material.uniforms.uResolution.value.x = window.innerWidth;
  material.uniforms.uResolution.value.y = window.innerHeight;
};
resize();
window.addEventListener('resize', resize);
```

Tot slot hoeft het alleen nog maar gerendered te worden.
Daarvoor gebruikte ik een try statement.

```js
/** Renderen */
try {
  void function animate() {
    requestAnimationFrame(animate);

    /** Uniform-waarden bijwerken */
    material.uniforms.uTime.value += 0.08;

    renderer.render(scene, camera);
  }();
} catch (err) {
  console.log(err);
}

```

# Feedback van Design Critique 🗣️
> woensdag 13 december 2023

De feedback die ik kreeg luidde alsvolgt:
*
