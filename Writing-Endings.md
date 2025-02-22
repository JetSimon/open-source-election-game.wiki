# Writing Endings

When the game ends, the engine calls the createEnding function in logic.js to get which Ending Slides it should return (output). It is expected that createEndings returns an array (list) of Ending Slides.

A blank createEnding function looks like this. Leaving it blank will just show an error for the ending screen. Since it returns nothing.

Note the two input values, engine and results:

* engine - Gives you access to informatoin about the scenario/exposes helper functions for creating endings/anything else you'd want.
* results - The results of the game. It contains a list of candidates, the popular votes for each candidate, the electoral votes for each candidate, and the total EV and PV of the scenario.

```js
function createEnding(engine, results) {
    // Put ending logic here
}
```

A basic ending slide is structured like this:

```js
{
    imageUrl : "A direct url to the ending image",
    endingHeader : "The header for the ending (big text at the top)",
    endingText : "The ending body. Can contain HTML or can just be raw text."
}
```

## The Most Basic Ending

The most basic ending would just to return the same ending for every candidate and every result. That would look something like this:

```js
function createEnding(engine, results) {
    const endingSlide = {
        imageUrl : "https://placecats.com/500/500",
        endingHeader : "You won or lost or tied!",
        endingText : "This is the ending of all time"
    }

    const endingSlides = [endingSlide]; // The [ ] means it is a list. You could also return multiple slides like [endingSlide, otherEndingSlide] if you declared another ending slide above named otherEndingSlide

    // This is important! You need to return an ending.
    return {
        slides: endingSlides;
    }
}
```

## Different Endings for Different Candidates

Let's say you have one candidate (Alice) with id is 1 and another candidate (Bob) with id 2. To return a different ending depending on who the player played as, do this (it doesn't matter if they won or lost yet).

```js
function createEnding(engine, results) {
    
    const playerId = engine.getPlayerCandidateController().getId(); // Call a function in engine to know who the player played as

    if (playerId == 1) { // If player played as Alice (id is 1)
        const endingSlide = {
            imageUrl : "https://placecats.com/500/500",
            endingHeader : "You won or lost or tied as Alice!",
            endingText : "This is the ending of all time"
        }
        return {
            slides: [endingSlide]
        }
    }
    else if (playerId == 2) { // If player played as Bob (id is 2)
        const endingSlide = {
            imageUrl : "https://placecats.com/500/500",
            endingHeader : "You won or lost or tied as Bob!",
            endingText : "This is the ending of all time"
        }
        return {
            slides: [endingSlide];
        }
    }
}
```

## Different Ending for Win, Loss, Deadlock

For this example we will only show the case where the player played as Alice, but you could extend it to work with any number of candidates.

Note you don't *have* to make a variable named endingSlide. You can just return the ending slide itself in the array. It is up to you which you prefer/feels more organized.

```js
function createEnding(engine, results) {
    
    const playerId = engine.getPlayerCandidateController().getId(); // Call a function in engine to know who the player played as

    if (playerId == 1) { // If player played as Alice (id is 1)
        if (engine.playerWonEv(results)) { // Player won EV. Note that results is fed into this function to determine who won
            return {
                slides : [
                    {
                        imageUrl : "https://placecats.com/500/500",
                        endingHeader : "You won",
                        endingText : "You won"
                    }
                ]
            }
        }
        else if(engine.isDeadlock(results)) { // Now check for deadlock
            return {
                slides : [
                    {
                        imageUrl : "https://placecats.com/500/500",
                        endingHeader : "You tied",
                        endingText : "You tied"
                    }
                ]
            }
        }
        else { // Finally, if the player did not win or tie. They must have lost.
            return {
                slides : [
                    {
                        imageUrl : "https://placecats.com/500/500",
                        endingHeader : "You lost",
                        endingText : "You lost"
                    }
                ]
            }
        }
    }
    else if (playerId == 2) {
        // ... etc etc
    }
}
```

## Returning Endings with Multiple Slides

Here is an example of returning an ending with multiple slides. Note each slide is separated with a comma. This is important! In javascript (which is what the game logic is written in), elements in an array (list) are comma separated.

```js
function createEnding(engine, results) {
    return {
        slides: [
            {
                    imageUrl : "https://placecats.com/500/500",
                    endingHeader : "Ending",
                    endingText : "Slide 1"
            },
            {
                    imageUrl : "https://placecats.com/500/500",
                    endingHeader : "Ending",
                    endingText : "Slide 2"
            },
            {
                    imageUrl : "https://placecats.com/500/500",
                    endingHeader : "Ending",
                    endingText : "Slide 3"
            }
        ]
    }
}
```

## Running Mate Specific Endings

This is how to return an ending depending on who the player's running mate is.

In this example, the running mate's id is 3.

```js
function createEnding(engine, results) {

    if(engine.runningMateId == 3) {
        return {
            slides: [
                {
                        imageUrl : "https://placecats.com/500/500",
                        endingHeader : "You did it!",
                        endingText : "And your running mate had id 3"
                },
            ]
        }
    }

}
```

## Setting New Theme and/or Music with Ending

You can set a new theme or music at any time in the game, but it is common to do during endings. Here is how.

This example changes the music to play two songs, but you could add as many or as few as you want.

If you only want set specific elements of the theme, like the candidate image, banner, etc. Then see this page for a full list of functions you can use with engine: https://jetsimon.com/open-source-election-game/doc/classes/Engine.Engine.html

```js
function createEnding(engine, results) {
    engine.setNewMusic([
        {
            displayName: "Song 1",
            imageUrl: "Image url for song",
            url: "Direct url to song",
        },
        {
            displayName: "Song 2",
            imageUrl: "Image url for song",
            url: "Direct url to song",
        },
    ]);

    engine.setNewTheme(
        {
            backgroundImageUrl: "Some image url here",
            backgroundColor: "#ffffff",
            headerImageUrl: "Some image url here",
            primaryGameWindowColor: "#ffffff",
            secondaryGameWindowColor: "#ffffff",
            primaryGameWindowTextColor: "#000201",
            secondaryGameWindowTextColor: "#000000",
            bottomBannerBackgroundColor: "#433357",
            bottomBannerTextColor: "#efe6d3",
            advisorImage: "Some image url here",
            quote: "Some quote here"
        }
    );
}
```

## Checking if a Candidate is Above an EV/PV Threshold

If you want to check if a certain candidate got a certain amount of EV/PV (not just the player, any candidate) then here is an example.

For player specific versions of this (that may be easier to use), see this page of functions you can use with engine: https://jetsimon.com/open-source-election-game/doc/classes/Engine.Engine.html

```js
if (results.electoralVotes.get(ID_OF_CANDIATE_HERE) > 270) {
    // Return some ending
}
```

or here is an example with popular votes

```js
const pvs = results.popularVotes.get(ID_OF_CANDIATE_HERE);
const pvRatio = pvs / results.totalPopularVotes; // Will be between 0.0 and 1.0. Where 0 is 0% and 1 is 100%.

if (pvRatio > 0.25) { // If this candidate got more than 25% of the votes
    // Return some ending
}
```

## Checking if Player won PV but lost EV

If you want to create an ending where the player wins the popular vote but loses electoral vote
```js
if (!engine.playerWonEv(results) && engine.playerWonPv(results)) {
    // Return ending
}
```
If you don't want the `engine` in your if statement, you can structure it like this:
```js
const playerWonEv = engine.playerWonEv(results);
const playerWonPv = engine.playerWonPv(results);

if (!playerWonEv && playerWonPv) {
    // Return ending
}
```
For a ending where player won the electoral but lost popular vote, add `!` before `playerWonPv` and remove the `!` from `playerWonEv`.

## More Examples

For more advanced examples (there are many ways to do the same thing) see the templates in the OSEG editor and check out their createEnding functions. If you are confused, ask in the Discord.