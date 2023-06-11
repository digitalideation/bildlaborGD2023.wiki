# Text 2 Points
https://p5js.org/reference/#/p5.Font/textToPoints

# Videotutorial
https://vimeo.com/835009568

![Image showing preview Videotutorial text To Points.](https://github.com/digitalideation/bildlaborGD2023/wiki/font/previewFontPath.png | width=400 )

# Ein erstes Beispiel
```js
let font;
function preload() {
  font = loadFont('assets/inconsolata.otf');
}

let points;
let bounds;
function setup() {
  createCanvas(400, 400);
  stroke(0);
  fill(255, 0, 0);

  points = font.textToPoints('message', 0, 0, 10, {
      sampleFactor: 0.3,
      simplifyThreshold: 0
    });
  
  for (let s = 0; s < points.length; s++) {
    ellipse(points[s].x, points[s].y, 3,3)
  }
}

```

# Ein zweites Beispiel
* https://editor.p5js.org/hzuellig/sketches/2OyPIwOHb

# Punkt an Achse spiegeln
* https://gist.github.com/balint42/b99934b2a6990a53e14b

# Links
* https://generativetype.com/
* https://teddavis.org/p5live/



# Thematische Basic Tutorials in p5.js und JavaScript  
* <a href="https://www.youtube.com/watch?v=cnRD9o6odjk&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=18" target="_blank">Schleifen</a>
* <a href="https://www.youtube.com/watch?v=nicMAoW6u1g&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA" target="_blank">map Function</a>
* <a href="https://www.youtube.com/watch?v=lMKlnYCvsl0" target="_blank">sinus und cosinus</a>
* <a href="https://setosa.io/ev/sine-and-cosine/" target="_blank">sinus und cosinus visuell dargestellt</a>
* <a href="https://www.youtube.com/watch?v=VIQoUghHSxU&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=27" target="_blank">Array</a>
* <a href="https://www.youtube.com/watch?v=xG2Vbnv0wvg&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=23" target="_blank">Object</a>
* <a href="https://github.com/hzuellig/Creative_Coding/wiki/4.-Tag-Nachmittag#push-pop" target="_blank">translate, push, pop</a>