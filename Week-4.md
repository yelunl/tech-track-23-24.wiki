# Week 4
The last couple of weeks were mostyl spent on practising new concepts like Svelte and D3. This week I started with my project. My project is still visualizing the distance of each voorziening in every city. 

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
