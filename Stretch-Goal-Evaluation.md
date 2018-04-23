# Individual Goals
### Hyperparameters

Allow users to use variables in their bot code, and then specify the values for those variables/parameters via the Monad web UI. This way, users can quickly iterate on bots, experiment with different strategies, and even "tune" their bots based on their opponent or a specific match.

We could even allow users to specify ranges for parameters, and then determine the optimal values for them. 


### In-Game Cooperation 

_Description_

The stretch goal that I see as most worthy of pursuit is the implementation of in-game game-theoretic reasoning capabilities. In other words, the bots that users implement should have the capability / responsibility to consider the possibility of cooperation with their opponent(s). 

_Why is it critical?_

This is critical because it would **vastly** increase the complexity of the game, lead to a higher-dimensional space of in-game interactions, and produce more interesting outcomes. This new functionality would also further differentiate our product from competitors. 

_What is standing in the way of realizing this?_

There are three (3) primary factors standing in the way of realizing this:

* Lack of theoretical knowledge (regarding game theory, multi-agent systems, etc.) to formally / concretely specify the problem and our proposed solution(s) to it 
* Lack of technical competence to actually implement this functionality in a convincing way
* Possibility that this functionality would actually _detract_ from the product - would this add too much complexity to the game, so much that it would effectively scare potential users away? 

_Other Potential Cooperation Method_

Formal teams that are set up prior to the beginning of the match. 


### Support for multiple programming languages

_Description_
The stretch goal I wanted to implement was providing support for bots written in different programming languages. I think it would be one of the easiest ways of opening up the platform to a wider audience, as many people who may be interested in our product and have a programming background may not want to have to learn a new language to play the game. 

_What is standing in the way of realizing this_
Right now we use pickle to serialize our objects through the standard streams, will have to see if we can either use pickle for other languages, or find some other way to serialize our objects. 

_My partner_ 
I discussed it with Jon Gonzalez, great guy

_How did I feel presenting it_
Warm. Accepted. Supported. 

# Team Discussion

Everyone presented their ideas and we are interested in all of them ("trade" mechanic, hyperparameters, support of multiple languages, interactive tutorial/scaling bot levels). We briefly considered the implementation challenges posed by every goal, as well as what we felt the overall benefit to the final product would be. 

Some specific possibilities/challenges/positives discussed: 
- cooperation via trades and explicit teams
- problems with multi-language support posed by our use of python pickling to transmit data over stdin/stdout
- impact on complexity of game: massive increase in complexity for cooperation; relatively none for hyperparameters
- benefit for new users: a positive of hyperparameters and the interactive tutorial
 
# Chosen Stretch Goal

Hyperparameters milestone: https://github.com/dartmouth-cs98/18w-si32/milestone/12

Steal the declaration of independence