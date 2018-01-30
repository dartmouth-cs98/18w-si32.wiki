```
user: {
    username,
    elo,
    rank,
    bots,
    followers,
    following,
    country of origin,
    win/loss/draw ratio,
    average length of games,
    ngames,
},
bot: {
    name,
    win/loss/draw ratio,
    production capacity over time,
    area controlled over time,
    matches,
    code
},
match: {
    players,
    length,
    outcome    
},
(following are structures for game state)
match (in progress): {
    players,
    elapsed time
},
player (in game): {
    number of astronauts owned,
    number of buildings owned,
    production rate,
    predicted win probability/dominance
},
astronaut: {
    current health,
    maximum health,
    moves since spawn,
    speed,
    angle,
    building docked to (if working)
}
building: {
    current health,
    maximum health,
    lifetime since spawn,
    workers docked to it
}
```