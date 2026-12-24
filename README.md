# Spots Helper

A helper for Spots, the push-your-luck dice game about dogs (a commercial game: you need the game itself to play). Tell it what's in front of you, and it says which trick to do this turn, or whether to score your dogs instead.

1. Go here: https://bracketdash.github.io/spots/
2. Choose each of your unscored dogs by name, then tap the spaces that already have a die. For a dog that isn't in the list, choose *Custom dog…* and set its spaces and paw prints. *+ Add a dog* adds a row, up to six dog cards counting the ones you've scored.
3. Choose the six tricks in play, and flip each one face down once it's been used.
4. Set your buried dice and the spots they show, your treats, how many dogs you've scored, and the dog on top of the deck if you can see it.
5. The best move appears underneath, and in brief along the bottom of the screen while you're further up, with what to expect from it (spaces filled, treats, the chance to bust) and tips on when to stop rolling and when to spend a treat.

If something can't be right (more spots than the buried dice could show, say), the line under the fields turns red and says why. Start over goes back to a first game's setup, and everything is saved in your browser.

## How it works

For each face-up trick, the helper plays the turn out exactly: every roll is averaged over all the ways the dice can land, and at every choice (which dice to keep, whether to roll again, whether to spend a treat on a reroll) it takes the better option. Each position is worth a rough score in "dice on dogs": dice on unscored dogs, finished dogs, dogs scored, treats in hand, less a cost for buried spots that grows as you near a bust.

With lots of dogs in play, a trick that can roll again and again (Run, Sprint, Chase, Dogpile, Bolt) has more possible turns than the page could go through without freezing. When a search runs long, it's cut short: it allows at most one extra roll and one treat reroll (or, if that's still too long, none), and the tips say it's a rough guide. Stopping early is always allowed, so a cut-short answer leans safe.

## Built with

[Playset](https://bracketdash.github.io/playset/) draws the page: its stylesheet, the About window and the light / dark / system switch. Its utils plugin saves the game and works out every way the dice can land. All of it loads from jsDelivr, so the folder is just the page, `app.js` (the page's code), `engine.js` (the dogs, the tricks and the look-ahead) and `styles.css`. Open `index.html` straight from disk, or see it live.

Tests: `npm install`, then `npm test`. `tests/engine.test.js` checks the scoring, the tricks and the look-ahead, that a big position is cut short and answered quickly, and plays random games. `tests/page.test.js` checks that `index.html` asks for the newest copy of each file. Run `npm run stamp` after changing one, so nobody's browser mixes the new page with an old file it had saved.
