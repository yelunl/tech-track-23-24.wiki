# Week 4
The last couple of weeks were mostyl spent on practising new concepts like Svelte and D3. This week I started with my project. My project is still visualizing the distance of each voorziening in every city. A quick sketch I made in week 2:

<img width="452" alt="Screenshot 2023-11-19 at 11 39 54" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/3435adde-f25d-42ae-ade7-2cc49aab7081">


## Cleaning data
First thing i had to do is get the dataset and being able to use it. I downloaded the dataset from CBS as JSON and imported the file into Svelte from there I had to clean the data. 

* **Turn dataset into an array with objects.**

The dataset was one big object and in order for me to use handy methods like `.map()` `.filter()` etc. i had to turn the object in to an array with values of objects. 

<img width="436" alt="Screenshot 2023-11-19 at 11 24 33" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/17e7d40c-53ee-4a07-afbe-2cb311629399">

The raw JSON data


* **Only get the town names and get rid of neighbourhoods**

I only needed the town names in the dataset but the dataset also had different neighbourhoods which i didn't need to include in my visualisation. I used a filter to get rid of that.

```javascript
// filter neighbourhoods to only get 'gemeente'
		const filteredNeighbourhoods = unfilteredNeighbourhoods.filter((item) =>
			item['WijkenEnBuurten'].includes('GM')
		);
```

* **Use `.trim()` the get rid of any whitespace in the values**
```javascript
item['Gemeentenaam_1'] = item['Gemeentenaam_1'].trim();
item['WijkenEnBuurten'] = item['WijkenEnBuurten'].trim();
```

* **Turn numbers in JSON into type Number (instead of a string)**
```javascript
// create array from object with keys that contain the word 'Afstand'
const objKeysAfstand = Object.keys(item).filter((item) => item.includes('Afstand'));

// turn string to numbers
objKeysAfstand.forEach((item2) => (item[item2] = Number(item[item2])));
``` 

## Start coding my visualisation
I did some research on how to make this type of visualisation and I realised there is no standard d3 function to make it happen instead I have to use a little bit of trigonometry and and the `.linearScale()` type from d3. 

I don't know how to do any type of the trigonometry. At first i did some research to have some basic knowledge about trigonometry and the unit circle. But by the end of the day I still didn't understand how to use all that to get what i want to achieve with my visualisation. So I practically copy and pasted the function that I needed from an [online source](https://stackoverflow.com/questions/29337042/how-to-position-circles-points-at-intersection-on-a-radar-chart-in-d3-js). After alot of struggling this is what i was able to make:

<img width="475" alt="Screenshot 2023-11-19 at 11 58 59" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/0f4b2a58-d184-431f-a173-bb0f1cbbb961">

The code:
```javascript
d3.select('#viz')
			.select('#viz #bubbles #allDataBubbles')
			.selectAll('circle')
			.data(bibliotheek.map((item) => item))
			.join('circle')
			.attr('r', 5)
			.attr('cx', function (d, i) {
				// how many angles it needs to have based on the amount of data(i)
				const alpha = ((2 * Math.PI) / bibliotheek.length) * i;
				return scale(d.bibliotheek) * Math.cos(alpha - Math.PI / 2); // trigonometry
			})
			.attr('cy', function (d, i) {
				const alpha = ((2 * Math.PI) / bibliotheek.length) * i;
				return scale(d.bibliotheek) * Math.sin(alpha - Math.PI / 2);
			})
			.attr('fill', 'transparent')
			.attr('stroke', 'black')
```

Looks great! Then I added some grid lines with labels:

<img width="473" alt="Screenshot 2023-11-19 at 12 01 35" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/74119ad9-cfa4-44ec-b6e5-1bbdbbb26c72">

The code:
```javascript
// create group for each grid circle
		d3.select('#bubbles')
			.select('#bubbles #grids')
			.selectAll('g')
			.data(grid)
			.join('g')
			.attr('id', 'groupedGrid');

		// create radius of each grid circle
		d3.selectAll('#groupedGrid')
			.data(grid)
			.append('circle')
			.attr('stroke', 'black')
			.attr('r', (d) => d.radius)
			.attr('fill', 'transparent');

		// add labels for the grids
		d3.selectAll('#groupedGrid')
			.data(grid)
			.append('text')
			.text(d => d.circleValues + " km")
			.attr('x', -9)
			// .attr('y', grid.map(item => item.radius))
			.attr('y', (d) => -d.radius - 5)
			.attr('font-size', '1.1em');
```

Then I added a little tooltip when someone hovers over the data:

<img width="269" alt="Screenshot 2023-11-19 at 12 38 09" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/1d2e7730-60ef-4007-ab66-f3c2125bed7b">

The code:
```javascript
.on('mouseover', (e, d) => { 
				 d3.select('#tooltip')
				 .style('opacity', 1)
				 .text(`gemeente: ${d.gemeente} afstand: ${d.bibliotheek}`)
			})
			.on('mousemove', (e, d) => {
				d3.select('#tooltip')
				 .style('left', e.pageX + 15 + 'px')
				.style('top', e.pageY + 15 + 'px')
				.style('opacity', 1)
			})
			.on('mouseout', (e, d) => {
				d3.select('#tooltip')
				 .style('opacity', 0)
			})
```
## To do list
The code that I made so far only shows the data from bibliotheek. Next thing I have to do is to make it more dynamic so that one can choose from a list what distance they would like to see and that everything updates automatically. 
And of course i have to make it all nicer to look at by adding some styling. I think that would be one of the last things i will do, since making this whole visualisation work is the hardest part. But so far it's at least working.

## Guest lecture
3 people from the Rijkswaterstaat came in to give a lecture. They told us about how they make their visualisations based on data from the Rijkswaterstaat. They use a lot of 3D tools and video editing to create their visualisations. It was a interesting lecture. 

## Sources
https://stackoverflow.com/questions/29337042/how-to-position-circles-points-at-intersection-on-a-radar-chart-in-d3-js
