# Pixel
# Videotutorial 
https://vimeo.com/835226995 <br/>

![Image showing preview Videotutorial Pixel Manipulationen]<img src="https://github.com/digitalideation/bildlaborGD2023/wiki/pixel/previewPixel.png" width="400">



## Erklärungen zum Pixel Array 
<a href="https://docs.google.com/presentation/d/104VbNZyDklRJWsJmG86VUrvtpTb2S4PbhuwkliPYxVI/edit?usp=sharing" target="_blank">Slides </a>

# Ein erstes Beispiel
```js
//https://www.youtube.com/watch?v=TXeG_GPBs0M

function preload() {
  img = loadImage("cindy-small.jpg");
}

function setup() {
  createCanvas(window.innerWidth, window.innerHeight);
  pixelDensity(1);
  image(img, 0, 0);
}
function draw() {}

function mouseClicked() {
 img.loadPixels();
  //loop through pixels of copy

  for (let x = 0; x < img.width; x++) {
    for (let y = 0; y < img.height; y++) {
      var index = (x + y * img.width) * 4;

      img.pixels[index + 0] = 255 - img.pixels[index + 0]; //rotkanal umkehren
      img.pixels[index + 2] = 255; //blaukanal voll

      if (y % 2 == 0) {
        img.pixels[index + 3] = 0; //transparenzkanal auf 0
      }
    }
  }
  img.updatePixels();
  image(img, 0 , 0 );
}




```

* <a href="https://www.youtube.com/watch?v=nMUMZ5YRxHI&list=RDCMUCvjgXvBlbQiydffZU7m1_aw" target="_blank">Tutorial</a>
* Mehr Beispiele <a href="http://www.generative-gestaltung.de/2/" target="_blank">Generative Gestaltung, Sektion Bild (ab P_4_3_1_01)</a> 


# Algorithmen 
* Pixel Sorting https://ciphrd.com/category/articles/image-effects/ 
* Pixel Sorting https://happycoding.io/tutorials/p5js/images/pixel-sorter
* Image Processing in p5.js https://idmnyu.github.io/p5.js-image/Filters/vid_filter.html
* Erklärung Pixel Array: https://creative-coding.decontextualize.com/video/
* Edge Detection Sobel Filter: https://idmnyu.github.io/p5.js-image/Edge/index.html
* Dither https://editor.p5js.org/codingtrain/sketches/-YkMaf9Ea
* Dither https://thecodingtrain.com/challenges/90-dithering

# Artists
* https://ojack.xyz/
* https://pixelnoizz.wordpress.com/tag/p5-glitch/
* https://www.horno.eu/en/charlotte-johannesson-takes-us-to-another-world-at-the-museo-reina-sofia/  (Charlotte Johannesson)





