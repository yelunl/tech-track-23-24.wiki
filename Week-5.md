# Week 5
This week I focussed on making the visualisation more dynamic. So when a user want to see a different voorziening, the whole visualisation should update. 

## Making visualisation dynamic
So I had to add a lot functions to the code. Whenever a user changes a voorziening many things should change along with it. 
* new data has to be updated
* new grid labels has to be updated based on the current data min and max values

In order for me to really visualise it I made a little flowchart:

![tech track - Copy of Flow (1)](https://github.com/yelunl/tech-track-23-24/assets/112821013/94ae62f5-0ec0-44fe-a42c-9260df8c0a70)


I have to make a lot of functions in order for me to make it all work. In short, this is what i have done:

- First I clean the dataset and put it in the variable `filteredNeighbourhoods`
- When someone changes a voorziening an `input` event is triggered and the value will be saved in the variable `currentValue`
- `currentValue` is given as a argument in the function `updateAll()`
- the `updateAll()` calls many different functions:
    - **maxValueGrid(filterVoorziening(currentValue))** : `maxValueGrid(numbers)` takes in 1 parameter of array values. These values are created in another function called `filterVoorziening(currentValue)`. Which gives back an array with all the values of the current voorziening. `maxValueGrid()` return the biggest number in the list of array.
    - **calculateGrid(maxValue)** : This returns an array with 4 object. It takes in 1 parameter of the maxValue calculated in the `maxValueGrid()` function. Each object has the properties: `radius` and `circleValues`.
`radius` holds the radius of each grid circle (that will later be made). `circleValues` is the value/label of the grid.
    - **createGrid()** : creates the grid with D3
    - **createScale(distance)** : Creates a linear scale. This has to be called again because the `.domain()` has a different maxValue with each change in the voorziening.
    - **createLabelsGrid()** : create labels for the grid. It takes it from `calculateGrid(maxValue)` function
    - **createVisualisation(currentValue)** : it creates the visualisation with all the data from the dataset with D3
    - **highlightTown()** : highlights the towns/circles with data red that that mach the search result in the input element

While I made this dynamic. I noticed that certain voorziening were very hard to read because of one big value in the dataset. So i made the grid clickable, so it will zoom in a bit more and change the position, scale, and grid labels. 

## Guest lecture
The guest lecture for today was Daniël Staal from Climate Adaptation Services. Interesting thing about this lecture was the fact that, just like us, he uses a lot of D3 and Svelte combined. He told us about the benefits of using D3 in Svelte, how it makes the code look more readable compared to the 'spaghetti' code when using D3 without Svelte. He showed us a few examples of visualisations he made and of other people. I likes how very interactive they were and had a huge storytelling in the visualisation.

## Sources
[developer.mozilla.org - input element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event)







