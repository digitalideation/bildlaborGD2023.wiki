# Copy!
https://p5js.org/reference/#/p5.Image/copy

# Videotutorial 
https://vimeo.com/833985580 <br/>


<img src="https://github.com/digitalideation/bildlaborGD2023/wiki/copy/copy.png" width="400"><br/>

# Ein erstes Beispiel
```js
let img;

function preload() {
  img = loadImage('pfadzudeinembild');
}

function setup() {
  createCanvas(1024, 780);
  image(img, 0, 0);
}

function draw() {
  let x1 = floor(random(width));
  let y1 = floor(random(height));
  

  let x2 = round(x1 + random(-7, 7));
  let y2 = round(y1 + random(-5, 5));

  let w = floor(random(10, 40));
  

  copy(img, x1, 0, w, height, x2,y2, w, height )
  
}

```



# Beispiele
* https://editor.p5js.org/hzuellig/sketches/58wu8M8pt
* https://editor.p5js.org/hzuellig/sketches/uFv7wm2f-

# Artists
* http://www.beflix.com/works/
* https://teddavis.org/
* https://benjaminjantzen.de/2021/07/15/exploring-relationship-in-a-glitched-environment/
* http://www.beflix.com/works/ (Ant Scott)

# Tutorial
* Arbeite dich durch das Tutorial zu der <a href="https://timrodenbroeker.de/shiffman-copy/" target="_blank">Copy Function von Daniel Shiffman </a>
* https://www.youtube.com/watch?v=TXeG_GPBs0M 


# Interaktion get Scroll Percent
Integriere die Scroll Position aus der Variable `scroll` in deinen Sketch. Die Animation soll sich verändern, je nach Scroll Position. 
Wichtig, damit gescrollt werden kann, muss der `body` grösser sein als das Fenster (viewport). Du kannst das forcieren, mit css:

```css
 body {
     height: 300vh;
}

canvas {
     position: fixed;
}
```

```js
//pure Vanilla JS, get scroll Position. Die Variable scroll hat einen Wert von 0-1
  let scroll = 0;
        window.addEventListener('scroll', () => {
            const scrollHeight = document.documentElement.scrollHeight;
            console.log(scrollHeight);
            const scrollTop = document.documentElement.scrollTop || document.body.scrollTop;
            const clientHeight = document.documentElement.clientHeight;
            console.log(clientHeight);
            const percentScrolled = (scrollTop / (scrollHeight - clientHeight));
            scroll = percentScrolled;

  });

```
Aufgabe: versuche die Scroll Percent in den p5.js Sketch zu integrieren.


# Thematische ergänzende Tutorials in p5.js  
* <a href="https://www.youtube.com/watch?v=cnRD9o6odjk&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=18" target="_blank">Schleifen</a>
* <a href="https://www.youtube.com/watch?v=nicMAoW6u1g&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA" target="_blank">map Function</a>
* <a href="https://www.youtube.com/watch?v=lMKlnYCvsl0" target="_blank">sinus und cosinus</a>
* <a href="https://setosa.io/ev/sine-and-cosine/" target="_blank">sinus und cosinus visuell dargestellt</a>