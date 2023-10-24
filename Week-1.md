# Week 1
This week was the start-phase of the Tech track. I learned how to cleanup data from a large dataset. I got introduced to Javascript methods like `.forEach()` `.map()` `.filter()` .`toUpperCase()` `.toLowerCase()` and more. I have practised these with the homework assignments from Tuesday and Thursday.

## Homework cleaning up data
### Tuesday
#### Convert string to number data type
I used `.map()` and `Number()` to convert all data 
```javascript
/*  The following array contains multiple data types.
	Normalize them by converting them all to numbers using a function
	and log the result in the console */
    const data = [
        1,
        2,
        "3",
        "4",
        5
    ]
    
    function convertArrayStringsToNumbers() {
        const onlyNumbers = data.map(item => Number(item));
        console.log(onlyNumbers);
        }
    

    convertArrayStringsToNumbers();
```

#### Only first letter capitalized
Here I used `.toLowerCase()` `.map()` `.toUpperCase()` `.slice()` 

```javascript
/*  The following array contains strings with randomized capitals.
	You're tasked with converting all strings to lowercase with a
	first letter capitalized */

    const data = [
        "robert",
        "vincent",
        "lAuRa",
        "Cas",
        "wIMER",
        "rOOs"
    ];
    
    /* This should the result be:
    
        const data = [
            "Robert",
            "Vincent",
            "Laura",
            "Cas",
            "Wimer",
            "Roos"
        ];
    
    */
    
    
    function convertArrayStringsToCapitalized() {
        /* Write your functionality here and log the result */
        const lowercase = data.map(item => item.toLowerCase());
        const capitalize = lowercase.map(item => item[0].toUpperCase() + item.slice(1));
        console.log(capitalize);

    }

    convertArrayStringsToCapitalized();
```
#### Normalise data structure
This exercise was a bit of a mix of the previous 2.

```javascript
/*  This array of objects contains some weird data, and some useless points,
	You're tasked in transforming and normalizing this data to the second
	example */

    const data = [
        {
            name: "robert",
            age: "29",
            residence: "amsterdam",
            work: {
                title: "Lecturer",
                employer: "Hogeschool van Amsterdam"
            }
        },
        {
            name: "berend",
            age: "32",
            residence: "rotterdam",
            work: {
                title: "Front-end Developer",
                employer: "DEPT"
            }
        },
        {
            name: "ubaida",
            age: "26",
            residence: "Amersfoort",
            work: {
                title: "Project Manager",
                employer: "Clarify"
            }
        }
    ];
    
    
    /* Filter by age, normalize capitals in names, convert ages to numbers, remove work.
    
        const data = [
            {
                name: "Robert",
                age: 29,
                residence: "Amsterdam",
            },
            {
                name: "Berend",
                age: 32,
                residence: "Rotterdam",
            }
        ];
    
    */
    
    function transformArrOfObj() {
        /* Write your functionality here and log the result */
        data.pop();
        const removeWork = data.map(item => delete item.work);

        data.forEach(item => {
            item.name = item.name[0].toUpperCase() + item.name.slice(1);
            item.residence = item.residence[0].toUpperCase() + item.residence.slice(1);
            item.age = Number(item.age);
            // console.log(typeof item.age)

        } )
    }

    transformArrOfObj();

    console.log(data);
```


### Thursday
#### Create table with data in JS
This one wasn't easy. Here I use a nested for...of and for...in loop

```javascript
/* Assume we have a normalized dataset to start with */

const data = [
	{
		id: 1,
		name: 'Robert',
		kaas: true,
	},
	{
		id: 2,
		name: 'Vincent',
		kaas: false,
	},
	{
		id: 3,
		name: 'Laura',
		kaas: true,
	},
]

/* We only need one function for this, in further exercises, we can try and splitting them
   but for now, we'll only use a single function
*/

const thead = document.querySelector('thead tr');
const tbody = document.querySelector('tbody');
function generateTable() {
	/* There are a couple steps we need to take, first, we need to select
	   the table, table heading and table body and save them to a variable
	/*

	/* First, we'll generate a row of table headings, we need to grab the keys
	   from all the objects, not the values! We can achieve this by using the
	   Object.keys(data[0]) method of the native Object. It returns an array of all
	   keys an object contains. We can loop over that array using forEach();
	   It's up to you to find out how then to generate the corresponding HTML.
	*/

	Object.keys(data[0]).forEach(item => {
		const headings = document.createElement('th');
		headings.textContent = item;
		thead.appendChild(headings);
	})

	/* Your HTML should now display the headers in a <th></th> structure. */

	/* After this, we can loop over the amount of objects inside of the array
	   (looping over an array of objects can be useful here, for...of). For every entry (forEach())
	   we want to create a new row (<tr>/tr>) and append three datapoints (<td>)
	   inside of it containing the id, name and kaas.
	*/

	for (const iterator of data) {
		const row = document.createElement('tr');
		tbody.appendChild(row);

		for (const key in iterator) {
			const td = document.createElement('td');
			td.textContent = iterator[key];
			row.appendChild(td);
		}
	}
}

generateTable()
```
#### Mix of Tuesday and Thursday exercises

```javascript
const data = [
	{
		id: 1,
		name: 'ROBERT',
		kaas: false,
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
	{
		id: "2",
		name: 'viNcent',
		kaas: "true",
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
	{
		id: 3,
		name: 'laura',
		kaas: true,
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
]

/* This assignment builds on the earlier assignment we did today. Create a table
   containing the above dataset, this time though, the dataset is a bit scuffed.
   We need to normalize the data by addressing the following issues:

   x 1) The id is not always a number, convert it to an integer / number first.
   x 2) The name isn't normalized, random capitals appear. Change this string in a
   first letter capital and lowercase after that
   3) "kaas" is not always a boolean. Convert it to a string so we can print it in HTML
   4) "coords" is an object. If you try and print this, you'll get [object Object] or something.
   We'll have to loop over the object and print a custom string using template literals.
*/

const thead = document.querySelector('thead tr');
const tbody = document.querySelector('tbody');

function generateTable() {
	/* Continue using the code from thursday-1.js */
	// create headers
	Object.keys(data[0]).forEach(item => {
		const headers = document.createElement('th');
		headers.textContent = item;
		thead.appendChild(headers);
	})

	// iterate through array
	for (const iterator of data) {
		const row = document.createElement('tr');
		tbody.appendChild(row);

		// iterate through objects inside array
		for (const key in iterator) {
			const td = document.createElement('td');
			if (key === 'id') {
				td.textContent = Number(iterator[key]);
			}

			else if (key === 'name') {
				const lowercase = iterator[key].toLowerCase();
				const uppercase = lowercase[0].toUpperCase() + lowercase.slice(1);
				td.textContent = uppercase;
			}

			else if (key === 'kaas') {
				td.textContent = String(iterator[key]);
			}

			else if (key === 'coords') {
				td.textContent = `lat: ${iterator[key]['lat']} long: ${iterator[key]['long']}`;
			}

			row.appendChild(td);

		}
	}
}

generateTable()
```


## SVG
Friday we got introduced to writing SVG. We had to recreate a emoji with SVG. I got the mouse emoji. After finishing i decided to animate the mouse emoji as wel. Animation is made purely with SVG.

![mouse](https://github.com/yelunl/tech-track-23-24/assets/112821013/f8e01e17-1132-4128-9f08-72c20534f712)

<iframe height="300" style="width: 100%;" scrolling="no" title="Mouse SVG animation" src="https://codepen.io/yel_un/embed/rNPabYo?default-tab=html%2Cresult" frameborder="no" loading="lazy" allowtransparency="true" allowfullscreen="true">
  See the Pen <a href="https://codepen.io/yel_un/pen/rNPabYo">
  Mouse SVG animation</a> by Yeliz (<a href="https://codepen.io/yel_un">@yel_un</a>)
  on <a href="https://codepen.io">CodePen</a>.
</iframe>