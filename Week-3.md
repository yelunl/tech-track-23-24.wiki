# Week 3

This week i made a start with D3.js. I learned how to make basic visualisations by using different types of scales, learned how to make axis.

## My visualisations with D3.js
My first visualisation was a simple bar chart where the values determine the height of each bar. Here i used a few things.
* `.select()` - to select the HTML element
* `.data()` - to add my array with data in it
* `.join()` - to create new elements for each data in the array that is selected with selectAll() (that doesn't exist yet)
* `.attr()` - change the SVG attributes like width, height, x, y etc.

all the D3 code is made inside the `onMount()` function in Svelte. The code will first wait for the component to be rendered then it executes anything in `onMount()`. Without the `onMount()` Svelte won't recognise D3 library. 

### The bar chart
<img width="498" alt="Screenshot 2023-11-08 at 22 43 18" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/7a2d244e-23c2-4619-90db-3354ae5e7ad6">


### The code
``` javascript
	// dataset
	const myData = [12, 56, 2, 67, 34, 87, 21, 65, 21, 67];

	onMount(async () => {
		// simple barchart monday
		d3.select('svg:nth-of-type(1)')
			.selectAll('rect')
			.data(myData)
			.join('rect')
			.attr('width', 40)
			.attr('height', (d) => d)
			.attr('x', (d, i) => i * 50)
			.attr('y', (d) => 140 - d);
	}
```

## Scales and axis
Later in the week i've learned how to make scales and axis in D3. This i very useful because D3 can automatically determine how much space each bar needs and its width to make the bars fit on the screen. It can also create an axis/labeling that fits the visualisation. Even after adding new data in the dataset, D3 can automatically resize everything properly.

There are a lot of different types of scales to make a bar chart i used the following:

for the xScale:
* `.scaleBand()` - to make the bars equally positioned on the x-axis
* `.domain()` - the min and max values of the scale. In the case of a bar chart, all the categorical values (names) of each bar.
* `.range()` - min and max coordinates on the display
* `.padding()` - padding between each bar
* `.bandwidth()` - determine the width of all bars.

for the yScale:
* `.scaleLinear()` - to create a scale from continuous values to continuous values
* `.domain()` - the min and max values of the scale
* `.range()` - the colours the values have to be categorised by

I also added a color scale with `scaleQuantize()`
* `.scaleQuantize()` - creates color categories for range values
* `.domain()` - the min and max values of the scale
* `.range()` - the colours the values have to be categorised by

For x and y axis
* `.axisBottom()` - to create a horizontal axis
* `.axisLeft()` - to create a vertical axis on the left
* `.call()` - to call the axis, usually on a <g> element

### The bar chart with scales and axis
<img width="698" alt="Screenshot 2023-11-08 at 23 28 15" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/c143728a-aa35-4a2e-adbb-92ffcaf40bc1">

### The code
``` javascript
                // dataset
		const dataObj = [
			{ name: 'bob', points: 42 },
			{ name: 'maike', points: 18 },
			{ name: 'rob', points: 89 },
			{ name: 'nanny', points: 89 },
			{ name: 'rachel', points: 89 }
		];

		const margin = 30;
		const height = 500;
		const width = 700;
		const maxHeight = height - margin;

		// create xScales with scaleBand()
		const xScale = d3.scaleBand()
                .domain(dataObj.map(data => data.name))
                .range([margin, width - margin])
                .padding(0.1)

		// create yScales with scaleLinear()
		const yScale = d3.scaleLinear()
		.domain([0, 100])
		.range([maxHeight, margin])

		// create color scales with scaleQuantize()
		const scaleQuantize = d3.scaleQuantize()
		.domain([0, 100])
		.range(['blue', 'orange', 'red']);

		console.log("bob " + xScale('bob'));
		console.log("maike " + xScale('maike'));
		console.log(yScale(42))
		console.log(yScale(100))
		console.log(scaleQuantize(90))		

		// create bar chart
		d3.select('svg:nth-of-type(2)')
			.selectAll('rect')
			.data(dataObj)
			.join('rect')
			.attr('width', d => xScale.bandwidth())
			.attr('height', d => maxHeight - yScale(d.points))
			.attr('x', d => xScale(d.name))
			.attr('y', d => yScale(d.points))
			.attr('fill', d => scaleQuantize(d.points))

		// create y axis
		let yAxis = d3.axisLeft(yScale);

		d3.select('#axisY')
		.call(yAxis)
		.attr('transform', `translate(${margin}, 0)`)

		// create x axis
		let xAxis = d3.axisBottom(xScale)

		d3.select('#axisX')
		.call(xAxis)
		.attr('transform', `translate(0,${maxHeight} )`)
```
## Interactivity and transitions
### Interactivity
interactivity like click, hover etc. can be added to D3 visualisations. To do that we use the `.on()` function.
The `.on()` function take in a string parameter with the name of the event and a function. The function tells what should happen when a event is triggered.
``` javascript
d3.selectAll('.button2')
        .on('click', (e, d) => {
            filterData(e.target.value)
        })
```
### Transitions
I've learned how to make transitions in D3 through the guest lecture. With transitions you can make the visualisations change more smoothly whenever the visualisation is being filtered or data being changed. Within the `.join()` there are 3 functions added. **enter**, **update**, **exit**. 
each of these function determine what happens when data is being entered, updated and exited/removed. 
``` javascript
.join(
            function(enter) {
                return enter
                .append('circle')
                .style('opacity', 0)
                
            },
            function(update) {
                return update
                .attr('opacity', 0.25)
            }, 
            function(exit) {
                return exit
                .transition()
                .duration(1000)
                .style('opacity', 0)
                .remove()
            })
```

To make it transition smoothly the `.transition()` is being used. Transition can also have other functions like `.duration()`, `.delay()`, `.ease()` etc. All `.attr()` and `.style()` after the `.transition()` will be transitioned. 
``` javascript
.attr('cy', 30)
            .transition()
            .duration(1000)
            .style('opacity', 1)
            .attr('r', d => bubbleRadius(d.amount))
            .attr('cx', d => xScale(d.amount))
```
### Interactivity and transition practice
<a href="https://codepen.io/yel_un/pen/QWYMoVe">
<img width="717" alt="Screenshot 2023-11-14 at 13 57 41" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/6b9c9991-e5e2-4d0d-b731-4b300afb7d18">
</a>

Better to see the [codepen](https://codepen.io/yel_un/pen/QWYMoVe) to see interactions!

### The code
``` javascript
 // dataset
        const dataset = [
			{ year: 2022, amount: 15 },
			{ year: 2022, amount: 63 },
			{ year: 2023, amount: 72 },
			{ year: 2023, amount: 12 },
            { year: 2023, amount: 2 }
		]

        // xscale scaleLinear()
        const xScale = d3.scaleLinear()
        .domain([0, 100])
        .range([30, 670])

        // bubble radius based on value with scaleSqrt()
        const bubbleRadius = d3.scaleSqrt()
        .domain([0, 100])
        .range([0, 30])

        // filter data based on year
        const filterData = (year) => {
            let filterData;
            year = Number(year)
            if(year) {
            filterData = dataset.filter(item => item.year === year)
            } else {
            filterData = dataset
            }
        
        // draw chart
        d3.select('#transition')
        .selectAll('circle')
        .data(filterData)
        .join(
            function(enter) {
                return enter
                .append('circle')
                .style('opacity', 0)
                
            },
            function(update) {
                return update
                .attr('opacity', 0.25)
            }, 
            function(exit) {
                return exit
                .transition()
                .duration(1000)
                .style('opacity', 0)
                .remove()
            })
            .attr('cy', 30)
            .transition()
            .duration(1000)
            .style('opacity', 1)
            .attr('r', d => bubbleRadius(d.amount))
            .attr('cx', d => xScale(d.amount))
        }
        
        d3.selectAll('.button2')
        .on('click', (e, d) => {
            filterData(e.target.value)
        })
        
        filterData(false);

// create tooltip
        d3.selectAll('circle')
        .on('mouseover', (e, d) => {
            d3.select('#info')
            .style('opacity', 1)
            .text(`year: ${d.year} and amount: ${d.amount}`)
            
        })
        .on('mousemove', (e, d) => {
            d3.select('#info')
            .style('opacity', 1)
            .style('left', `${e.pageX + 15}px`)
            .style('top', `${e.pageY + 15}px`)
        })
        .on('mouseout', (e, d) => {
            d3.select('#info')
            .style('opacity', 0)
        })
```

## Sources
* [d3indepth.com - scales](https://www.d3indepth.com/scales/)
* [d3indepth.com - axes](https://www.d3indepth.com/axes/)
* [youtube.com - D3.js - A Practical Introduction by academind](https://www.youtube.com/watch?v=TOJ9yjvlapY)
* [d3indepth.com - transitions](https://www.d3indepth.com/transitions/)
