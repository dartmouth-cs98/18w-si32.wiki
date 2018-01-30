```
user: {
    username,
    elo,
    rank,
    bots,
    number of followers,
    number following,
    country of origin,
    win/loss/draw ratio,
    average length of games
},
bot: {
    name,
    win/loss/draw ratio,
    production capacity over time,
    area controlled over time,
    matches,
},
match: {
    players,
    length,
    outcome    
},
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