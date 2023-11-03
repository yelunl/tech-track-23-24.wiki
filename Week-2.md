# Week 2

## Finding subject to visualize

To find a subject that i can use for this project, I started brainstorming about possible subjects to visualize. 
<img src="https://user-images.githubusercontent.com/112821013/279981331-f959c357-7549-44da-934b-979935097d24.png" width="500px" />

Then i started researching some of these subject to find a free API. Unfortunately, some API of these subjects were not free. So i started focussing on searching free API's only. I looked at websites like the [CBS](https://opendata.cbs.nl/#/CBS/nl/) and a collections of free API's on [this Github page](https://github.com/public-apis/public-apis). I found some really great ones like:
* [Superheroes/movies/series](https://comicvine.gamespot.com/api/documentation#toc-0-28)
* [Verkeersintensiteit in Nederland](https://opendata.cbs.nl/statline/#/CBS/nl/dataset/83712NED/table?ts=1698246521298)
* [Nabijheid voorzieningen](https://opendata.cbs.nl/statline/portal.html?_la=nl&_catalog=CBS&tableId=85560NED&_theme=412)
* [Emissies in Nederland](https://opendata.cbs.nl/statline/#/CBS/nl/dataset/84735NED/table?ts=1698247001069)
* [Soorten woningen](https://opendata.cbs.nl/statline/#/CBS/nl/dataset/83704NED/table?ts=1698247490963)

I ended up choosing nabijheid van voorzieningen. 
I think i can make some great visualisations about the distances for each voorziening in different cities.

Here is the idea for the concept and a few sketches of possible visualisations:
<img src="https://github.com/yelunl/tech-track-23-24/assets/112821013/ee9e2d9f-a7e8-4632-ba71-1360822dd4d7" width="700px" />
My first idea is to actually make both idea 1 and 2. But I feel like it might me a bit too much to use 2 different types of visualisations, so instead I want to choose between 1 and 2.

During the feedback on Thursday, I think i want to choose idea 1, because getting the distance for each voorziening in every city could be more valuable to the user because then you can compare it to other cities and see what voorziening in what city is the furthest/closest.

## Some inspirations for visualisations
<img src="https://github.com/yelunl/tech-track-23-24/assets/112821013/6e959fb9-c8a8-4237-b7f0-227741e3c5d5" width="700px" />

Looking at these inspirations, i want to try to make it interactive. Animate lines, let data show through animations etc. It makes the visualisation nicer to look at.

## Svelte framework
This week I installed Svelte framework. I learned about how this framework works and about how it mostly works with components. It's a very interesting framework and still need to get used to it. To practise with Svelte a bit more I made a little counter:

``` Javascript
// path: src/components/Counter.svelte

<script>
    let counter = 0;

    const addCount = () => {
        return counter += 1;
    }

    const decreaseCount = () => {
        return counter -= 1;
    }

    console.log(counter);
    


</script>

<main>
    <h1>My counter</h1>
    <button on:click={decreaseCount}>Decrease number</button>
    <button on:click={addCount}>Add number</button>
    <p>{counter}</p>
</main>

<style></style>
```


``` Javascript
// path: src/routes/+page.svelte

<script>
    import MonumentsList from "../components/MonumentsList.svelte";
    import Counter from "../components/Counter.svelte";
</script>

<main>
<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://kit.svelte.dev">kit.svelte.dev</a> to read the documentation</p>

<MonumentsList></MonumentsList>
<Counter></Counter>

</main>

```

<img width="314" alt="Screenshot 2023-11-02 at 17 37 50" src="https://github.com/yelunl/tech-track-23-24/assets/112821013/0d65edae-a7c1-4cd7-a9d0-0fadb354d578" width="700px">
