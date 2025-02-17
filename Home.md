Welcome to the myemerald-romhack wiki!

I'm working on several things to add to pokeemerald.\
This project as a whole is based on [Pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion)

## Features

### [More Pockets](https://github.com/CheshireSquirrel/myemerald-romhack/tree/ExpandedBag)

Credits: \
@AsparagusEduardo, @LOuroboros\
[BetterBag by Asparagus Eduardo](https://github.com/AsparagusEduardo/pokeemerald/tree/BetterBag),
[LOuroboros' Implementation](https://github.com/LOuroboros/pokeemerald/commit/54d683ea596a7dd8daa59a1ebb213b4cdfba9580)\
Here is the [PokéCommunity Post](https://www.pokecommunity.com/threads/more-bag-pockets.424360/)

Bugs:\
Too large for all 3 pockets to compile, however MEDICINE_ONLY works.\
Loading the game with an added pocket (eg. to MEDICINE_ONLY from FALSE) creates bugged items that should be in other pockets, like potions, that can be used but do not decrease. Items are also destroyed upon disabling bag. \
Also, upon adding a bag pocket (may be from not using the main branch), sprite appears within the border in the bottom left [assuming is (0,0)]

### Dexnav

Implementation not started yet. \
Here is the [PokéCommunity post](https://www.pokecommunity.com/threads/dexnav-with-detector-mode.440571/)\
Here is Ghoulslash's [GitHub Decomp](https://github.com/ghoulslash/pokeemerald)

### New Running Script

Implementation not started yet.\
Running itself is a flag, the scripting is in poryscript which I need to learn more of first.