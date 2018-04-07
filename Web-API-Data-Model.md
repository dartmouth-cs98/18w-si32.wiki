### User 

An individual user of the web application. 

```
User: {
  username:         (string)
  password:         (string)
  trueSkill:        (TrueSkill)
  trueSkillHistory: (array)
  rating:           (number)
  following:        (array)
  followers:        (array)
  groups:           (array)
  timestamp
}
```

### Bot

An individual bot uploaded by a user.  

```
Bot: {
  user              (ID)
  version           (number), 
  versionHistory:   (array)
  name:             (string)
  trueSkill:        (TrueSkill)
  trueSkillHistory: (array)
  rating:           (number)
  code:             (string)
  timestamp
}
```

### Match 

An individual match between user-submitted bots. 

```
Match: {
  createdBy:  (ID)
  users:      (array)
  bots:       (array)
  status:     (string)
  result:     (object)
  logKey:     (string)
  timestamp
}
```

### Group

A collection of users. 

```
Group: {
  name:        (string)
  description: (string)  
  public:      (boolean)
  members:     (array)
  timestamp
}
```

### TrueSkill

Skill level data for users and their bots. 

```
TrueSkill: {
  mu:    (number)
  sigma: (number)
}
```

