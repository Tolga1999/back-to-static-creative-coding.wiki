# CREATIVE CODING

## Week 1

### Analyseren
Binnen de analysefase moest ik een randomizer gebruiken van FDND om unieke en creatieve code te schrijven op de outputs van de randomizer, dit heeft ervoor gezorgd dat ik creatief uitgedaagd werd.

<img width="50%" src="https://github.com/Tolga1999/back-to-static-creative-coding/assets/112855878/b0c6d456-b431-48d0-ad3c-d0cb6a211ed7">

### Ontwerpen 
Binnen de ontwerpfase heb ik simpelweg een moodboard gemaakt om te brainstormen voor verschillende ideeën wat ik zou kunnen toepassen binnen deze creative spike, de moodboard heeft mij ook geholpen om mijn random woorden beter te begrijpen.

<img width="50%" src="https://github.com/Tolga1999/back-to-static-creative-coding/assets/112855878/2d37c5ee-64a4-4f62-93c4-51b35392cd52">

### Bouwen
Voor het maken van de clippath overlay peak functie heb ik gebruik gemaakt van 2 overlays, een main overlay en daar bovenop een overlay wat ik wil tonen met clippath.

```HTML
<div class="main-container">
    <section>
      <h1 class="title-text">Partners Overzicht</h1>
      <img class="wizardImg" src="~/assets/img/wizard.png" alt="wizard hat image">
    </section>
  </div>

  <div class="overlay remove-overlay">
    <section>
      <h1 class="title-text">Mystical Cards</h1>
      <img class="wizardImg" src="~/assets/img/wizard2.png" alt="wizard hat image">
    </section>
    <div class="mystic-images">
      <img src="~/assets/img/mystic1.jpg" alt="mystic image">
      <img src="~/assets/img/mystic2.jpg" alt="mystic image">
      <img src="~/assets/img/mystic4.jpg" alt="mystic image">
      <img src="~/assets/img/mystic5.jpg" alt="mystic image">
      <img src="~/assets/img/mystic6.jpg" alt="mystic image">
    </div>
  </div>
```

Voor het animeren van de tekst en wizard image heb ik gebruik gemaakt van GSAP en de library "Splittype" om de animatie per letter te kunnen uitvoeren, GSAP en splittype heb ik client side uitgevoerd.

```JS
  // splittype free library (instead of club GSAP)
  new SplitType('.title-text')

  gsap.to('.char', { y: 0, stagger: 0.05, delay: 0.2, duration: 0.1 })
  gsap.fromTo('img', { y: 100, opacity: 0 }, { y: 0, opacity: 1, duration: 1 })
```

Verder heb ik voor de peak function een mousemove event geschreven die de overlay deels laat zien (dankzij clippath) op de positie van je muis. 

```JS
window.addEventListener('mousemove', (e) => {
    const { clientX, clientY } = e;
    const x = Math.round((clientX / window.innerWidth) * 100);
    const y = Math.round((clientY / window.innerHeight) * 100);

    gsap.to('.overlay', {
      '--x': `${x}%`,
      '--y': `${y}%`,
      duration: 0.3,
      ease: 'sine.out'
    })
  })
```

```CSS
.overlay{
    background-color: #303030;
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    clip-path: circle(150px at var(--x, 50%) var(--y, 50%));
    transition: clip-path 50ms;
}
```

## WEEK 2

### Analyseren
<img width="50%" src="https://github.com/Tolga1999/back-to-static-creative-coding/assets/112855878/9e7f96d1-7739-4b59-93e0-cda675921a4e">

### Ontwerpen 
<img width="50%" src="https://github.com/Tolga1999/back-to-static-creative-coding/assets/112855878/71a4c98c-57cb-455e-bbfd-0be73d6feaf7">

### Bouwen

Elke article krijgt een eventlistener door de foreach loop.
```JS
const articles = document.querySelectorAll('article');

    articles.forEach(article => {
        article.addEventListener('mousemove', (e) => {
            // code
        })

        article.addEventListener('mouseout', () => {
            article.style.transform = 'perspective(500px) rotateX(0) rotateY(0)'
        })
    });
```

Ik heb een variable aangegeven hoeveel articles ik wil en dit in een nuxt loop gezet binnen me template
```JS
// totaal aantal articles
let totalArticles = 21;
```

```HTML
<section>
   <article v-for="article in totalArticles"></article>
</section>
```

Voor elke article child heb ik een unieke css selector gemaakt met daarin de grid waardes en de unieke kleur

```CSS
article:nth-child(1) {
    grid-column: span 2;
    grid-row: span 2;
    background-color: #FF8080;
}
```

## WEEK 3

### Analyseren
<img width="50%" src="https://github.com/Tolga1999/back-to-static-creative-coding/assets/112855878/50e395d1-dbf1-4001-a135-33fe5975fecf">

### Ontwerpen
<img width="50%" src="https://github.com/Tolga1999/back-to-static-creative-coding/assets/112855878/eea4cce0-a636-4154-b6c0-f9194517fb02">

