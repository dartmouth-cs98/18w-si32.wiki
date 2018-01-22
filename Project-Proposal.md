# Si32
### Team Members | CS98 17F

(Insert a Team Photo URL here)

## Problem Statement

Provide an engaging online competitive platform for users to learn and hone their AI programming skills.

## Impact

Video games provide incentives and mechanisms that retain users and draw them into alternate universes. Players spend endless hours exploring these worlds in pursuit of becoming the best. But these hours reflect in little to no actual improvement of the player in the real world. By creating an environment in which you can only increase your standing in the game by improving your own problem-solving or programming abilities, Si32 promotes self-directed learning and creative problem solving.

## Prior Work

- [Halite](https://halite.io/): an online AI programming challenge
- [AI Arena](https://github.com/hilkoc/AI_Arena): platform for creating shared environments in which AI agents interact
- [Ants AI Challenge](http://ants.aichallenge.org/): former competition for user-created "ant colonies" to fight for domination
- [Kasparov defeated by AI](http://www.washingtonpost.com/wp-srv/tech/analysis/kasparov/kasparov.htm), [AlphaGo](https://deepmind.com/research/alphago/): chess, Go, and other "traditional" games have an established history of human vs. AI research. 


## Proposed Solution

A online platform that allows users to submit their AI bots, and then pits the bots against in a shared environment.

What establishes our solution as categorically different from existing work is the intentional focus on guided learning, to allow users without extensive programming experience the ability to use our platform. Halite and other similar arenas have all been created from the desire to identify talent, push the bounds of AI, or otherwise server their parent tech companies. With a focus on education, we reach a different user base. 

## Team

- Gabe Boning
- Kyle Dotterrer
- Robin Jayaswal
- Paul Spangfort
- Tong Xu

Our team seems to have a depth of experience with web and frontend apps. We don't anticipate struggling with the frontend or "typical" (CRUD) aspects of the web application, given the team's history. Most of the team has taken at least one of CS74 or 76. 

We all recognize and appreciate the benefits of working together, but pragmatically think that the complex scheduling constraints for it make it hard to do so. We expect to spend about 5 hours a week of work in a team setting, and the rest working individually. 

## Strategy

Outline your development strategy with general feature milestones - identify minimum viable product features and optional stretch goals. Explain how you plan to test your product.

### MVP: 

**Infrastructure MVP**: Get super simple user generated code running on our server.
* STDOUT/STDIN communication library, game agnostic
* Just running locally

**User facing side MVP**: Basic react app with sign up functionality. Ability to upload code files and store them on user.

**Baseline Game Engine and Proof of Concept Bots**: Decide on a baseline game that is super simple but still has specific rules and objectives. Build the engine for this game, and simple bots that play it.

### Beyond:

**Set up real online infrastructure to run user bots**: Docker setup to pull code from users and play them against each other.

**More complicated game rules and bots**: Extend the simple game we started with.

**Animation on website**: Build a way to visualize a game based on the logs from it.

**Onboard System**: Create a handheld walkthrough of starting on this game. Basic bot, concept of 'levels' to get through, hints and guides to make better as you level up, actual AI lessons built in.

**Cool algorithm to quantify skill of bot**: Ranking algorithms, using the environment to skew starting odds for bots to test not just head to head skill, but ability to overcome disadvantages and randomness.


## Implementation Challenges

Safely running user code. The running of user code is in and of itself a technical we do not have experience with, and doing so without being exposed to vulnerabilities is a challenge as well.

Game mechanics can be more complicated than they seem, from a technical standpoint and from a game design standpoint.

A lot of moving parts in this project, will be important to divide work up well and communicate between groups so that all code is compatible when it is time to combine.

## Meeting Schedule

You are required to spend at least 10 hours/week on development. Outline a general weekly meeting schedule with at least 1 time that everybody can make. At least that one meeting must include the entire team in the same room, in person. The rest of the 10 hours may be split into several sessions throughout the week. A nice tool for this is [when2meet](https://www.when2meet.com/).

Tuesday morning. Weekends as needed (likely in our more specialized groups)
