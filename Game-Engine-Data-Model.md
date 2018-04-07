### Building 

An individual game building. 

```
Building: {
  ownerId:   (number)
  resources: (number)
  defense:   (number)
}
```

### Cell

An individual map cell. 

```
Cell: {
  position: (Coordinate)
  resource: (number)
  units:    (number)
  building: (Building)
}
```

### Command

A game command. 

```
Command: {
  playerId:  (number)
  command:   (string)
  direction: (string)
  position:  (Coordinate)
  num_units: (number)
}
```

### Game

The higher-order wrapper around `GameState`. 

```
Game: {
  bots: (list)
}
```

### GameState

The coordinating model that controls a single game instance. 

```
GameState: {
  map:          (Map)
  logger:       (Logger)
  rules:        (Rules)
  iter:         (number)
  debugLogFile: (file)
}
```

### Logger

The model that produces game log files. 

```
Logger: {
  log:            (dictionary)
  width:          (number)
  height:         (number)
  cell_resources: (dictionary)
}
```

### Map

A game map. 

```
Map: {
  num_players: (number)
  cells:       (list)
  width:       (number)
  height:      (number)
}
```

### Player

An individual game player — distinct from a bot. 

```
Player: {
  bot             (Bot)
  rank:           (number)
  winner:         (boolean)
  timed_out       (boolean)
  crashed:        (boolean)
  playerId:       (number)
  map:            (Map)
  resources:      (number)
  starting_pos:   (tuple)
  units_produced: (number)
}
```

### Rules

The set of rules that define a game. 

```
Rules: {
  map:     (Map)
  players: (list)
}
```
