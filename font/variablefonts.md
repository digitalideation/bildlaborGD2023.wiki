# Variable Fonts
* https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_fonts/Variable_fonts_guide
* https://fonts.google.com/knowledge/introducing_type/introducing_variable_fonts

# Videotutorial 
Part 1:https://vimeo.com/834354007 <br/>
Part 2: https://vimeo.com/834354137

![Image showing preview Videotutorial variable Fonts](https://github.com/digitalideation/bildlaborGD2023/wiki/font/previewTutorial.png | width=400 )


# Grillitype 

Wir dürfen für dieses Modul die Trial Fonts von Grilli Type nutzen. https://www.grillitype.com/
<br/>
Unser Agreement lautet, dass die Fonts in universitäten, nicht kommerziellen Projekten genutzt werden dürfen. Wir dürfen die Projekte auch auf Github publizieren. Aber nach Abschluss des Moduls muss die Veröffentlichung rückgängig gemacht werden.

<br/><br/>
Die GT Flexa von Grilli Type ist eine Variable Font. https://www.gt-flexa.com/
> Instead of the traditional view of a typeface as a collection of static styles, GT Flexa embraces the idea of a fluid design space. As a dynamic tool, it enables joyful typesetting that allows for fully responsive designs. Its creators, Dominik & Marc, spent six years fine-tuning GT Flexa’s concept and character. The result is an impressively extensive typographic system with a unique personality. We’re proud to publish this beautiful piece of design and prove to you that a grotesk typeface can still be fun. 

<br/><br/>

# Manipulation über CSS
Über CSS werden die Settings über die Property gesetzt:

```css
.variablefont{
    /* width, weight, ialique*/
    font-variation-settings: "wdth" 0, "wght" 100, "ital" 100;
}

    
```

# Manipulation über JavaScript
Über JavaScript können die Settings über das Style Attribut gesetzt werden. Beachte, es müssen alle Angaben vorkommen, man kann nicht bloss eine einzelne überschreiben.

```js
    let element=document.getElementbyId("myvarfont");
    let wdth=20;
    let wgth=600;
    let ital=60;
    elements[i].style.fontVariationSettings = "'wdth' "+wdth+",'wght' " + wght+ "'ital'"+ ital;
                

```

Das Auslesen über JavaScript ist etwas aufwändiger als das Auslesen eines einfachen Stils. Der String, der die Angaben enthält, muss noch zerlegt werden:

```js
//get styles 
const element=document.getElementbyId("myvarfont");
const computedStyles = window.getComputedStyle(element);

// Get the value of font-variation-settings property
const fontVariationSettings = computedStyles.getPropertyValue('font-variation-settings');

// Split the font-variation-settings value into individual settings
const settings = fontVariationSettings.split(',');

 // Iterate over the settings and extract the property-value pairs
settings.forEach(setting => {
                let [property, value] = setting.trim().split(' ');
                //console.log(property, value) 
               
});

```
