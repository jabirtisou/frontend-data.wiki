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
    const prices = Object.assign(
      {},
      ...countries.map((d) => ({ [d.name]: d.dollar_price }))
    );

    const priceMap = new Map(Object.entries(prices));
```

## Landen kleur geven en prijzen vertonen.

Na het zoeken op het internet heb ik een tutorial gevonden die door middel van een d3 hover en tooltip de prijs kan vertonen van het specifieke land: https://medium.com/swlh/data-visualization-with-d3-world-map-aa03d68eb906

Zodra het land een properties meegeeft en het dus true is moet het oranje fillen zo niet dan grijs. Met de d3 hover methode wordt er .on gebruikt. Dan met html wordt te tooltip laten zien als het een prijs heeft.

```js
paths
      .enter()
      .append('path')
      .attr('d', path)
      .merge(paths)
      // set the color of the country if available else use default color
      .attr('fill', (d) =>
        priceMap.get(d.properties.name) ? 'orange' : '#262830'
      )
      .attr('stroke', '#fff')
      .attr('stroke-width', 0.5)
      .style('cursor', 'pointer')
      //set hover over country
      .on('mouseover', function (e, d) {
        tooltip.transition().duration(200).style('opacity', 0.9);

        d3.select(this)
          .style('fill', (d) =>
            priceMap.get(d.properties.name) ? 'orange' : '#262830'
          )
          .style('opacity', 0.4);
        //set the data in tooltip as well the position
        tooltip
          .html(
            `<div>${d.properties.name}: <span class='tooltip-value'>${
              priceMap.get(d.properties.name)
                ? '$' + priceMap.get(d.properties.name)
                : 'N/A'
            }</span></div>`
          )
          .style('left', e.pageX - 20 + 'px')
          .style('top', e.pageY - 50 + 'px');
      })
      .on('mousemove', function (e, d) {
        tooltip
          .style('left', e.pageX - 20 + 'px')
          .style('top', e.pageY - 50 + 'px');
      })
      //set what happens when the cursor leaves a country
      .on('mouseout', function (d) {
        d3.select(this)
          .style('fill', (d) =>
            priceMap.get(d.properties.name) ? 'orange' : '#262830'
          )
          .style('opacity', 1);

        tooltip.transition().duration(500).style('opacity', 0);
      });
```