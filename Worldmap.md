### Map maken.

D3 heeft verschillende wereldmappen. Ik heb gekozen voor het meest basic map. geoNaturalEarth1(). Na het kiezen van de specifieke wereldkaart moet ik een json file meegeven om alle landen te tekenen. Ook geeft het data mee voor de specifieke landen zodat ik dit later kan mappen met mijn dataset.

```js
  //define one of d3 projections to be used
    const projection = d3
      .geoNaturalEarth1()
      .scale(width / 1.3 / Math.PI)
      .center([-5, 20])
      .translate([width / 2, height / 2]);

    //define path generator
    const path = d3.geoPath().projection(projection);

   const topojson = await d3.json(
        'https://raw.githubusercontent.com/holtzy/D3-graph-gallery/master/DATA/world.geojson'
      );
```

https://www.d3-graph-gallery.com/graph/backgroundmap_basic.html

## Dataset mappen met geojson

De bedoeling is dat ik de big Mac prijzen wil meegeven aan de geojson. Na heel veel googelen en vragen is het me gelukt. Door te mappen kan ik mijn value prijs aan de countries meegeven van de geojson.

```js
```
