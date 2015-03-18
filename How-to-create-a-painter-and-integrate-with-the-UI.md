The [UI Speakasso](https://github.com/arthurcamara1/speakasso) uses the art generator to produce masterpieces. For that, it needs painters, which are modules in this repository under [```painters/```](https://github.com/arthurcamara1/infovis2015_artgenerator/tree/master/src/artgen/painters).

For the UI to recognize painters correctly, it needs to provide the following metadata:

* **title**: The title of the painter *(string)*
* **description**: Short text describing what it does *(string)*
* **tags**: list of keywords *(array)*
* **data_values**: list of option objects for data entries *(array) see more below*
* **options**: object with other options *(object) see more below*

##Example

```javascript
ARTGEN.addPainter('example', {

    /* =============== META INFORMATION ================= */

    title: "Example",
    description: "The ephemeral nature of speech represented through deformed rings",
    tags: ["energy", "color", "expressiveness"],

    // determine, in order, what the data values are used for
    data_values: [{
        description: "used for Y position of the brush",
        options: ["mfcc", "zcr", "rms", "spectralCentroid", "spectralSlope", "spectralSpread", "energy", "spectralRolloff", "spectralKurtosis", "spectralSkewness", "loudness", "perceptualSpread", "perceptualSharpness"]
    }, {
        description: "used for the color",
        options: ["rms", "zcr", "mfcc", "spectralCentroid", "spectralSlope", "spectralSpread", "energy", "spectralRolloff", "spectralKurtosis", "spectralSkewness", "loudness", "perceptualSpread", "perceptualSharpness"]
    }],

    //extra visual options
    options: {
        shape: {
            name: "Shape",
            description: "used for determine the shape of the brush",
            options: ["circle", "square"]
        }
    },


    /* =============== IMPLEMENTATION ================= */

    brushes: ['flock'],

    paint: function(time, data) {
        /*
            At this point, data will an array with 2 elements.
            data[0] will be the corresponding to the first item in data_values
            Use it according to what you described. E.g.: data[0] here should be used for Y position
            data[0] will contain what the user selected for that option
            However, data[0] will default to "mfcc" (because it's the first value in the array)

            data[1] will be the corresponding to the second item in data_values
            Use it according to what you described. E.g.: data[1] here should be used for color
            data[1] will contain the value the user selected for that option
            However, data[1] will default to "rms" (because it's the first value in the array)

            option.shape is also available.
            The value will be either "circle" or "square", according to what the user selected
            The default value is "circle" (because it's the first value in the array)
        */
    }
}
```

[See another example, with real implementation, here](https://github.com/arthurcamara1/infovis2015_artgenerator/blob/master/src/artgen/painters/circle.js)

##How the UI displays it

First, it grabs all the meta information to display available painters. The picture should have the same name of the painter and be located [here](https://github.com/arthurcamara1/speakasso/tree/master/app/images)

![First Screen](http://i.imgur.com/R5wrgrN.png)

After the painter is selected, the options according to the information above is displayed like this:
![Second Screen](http://i.imgur.com/LzIwK5U.png)

