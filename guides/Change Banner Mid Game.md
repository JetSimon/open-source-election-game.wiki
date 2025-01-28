# Change Banner Mid Game

If you want to change the banner image url for a candidate in the middle of a game (perhaps because a VP switch was triggered, or some other reason).

Here is a code snippet:

```js
engine.getPlayerCandidateController().model.bannerImageUrl = "new_image_url_goes_here";
```

Here is an example of how it could be used in context of onAnswerPicked:

```js
function onAnswerPicked(engine, answerPicked) {
    const ans = answerPicked.id;

    // If the player chooses this answer, then pick this one!
    if (ans == 201) {
        engine.getPlayerCandidateController().model.bannerImageUrl = "new_image_url_goes_here";
    }

    const runningMateId = this.getPlayerRunningMateModel().id;
    // If the player's vp is ever the one with id 123, then change the banner
    if (runningMateId == 123) {
        engine.getPlayerCandidateController().model.bannerImageUrl = "some_other_new_image_url_goes_here";
    }
}
```