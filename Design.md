Data 

## API

### 1. create a player
* URL: `/players`
* Method: POST
* Parameters: 
```
{
  "name": "Foo Bar",
  "loginId": "foobar",
  "password": "xxxxxxxxxx"
}
```
* Response:
```
{
  "playerId": 1,
  "name": "Foo Bar",
  "loginId": "foobar"
}
```

### 2. get a player
* URL: `/players/\<playerId\>`
* Method: GET
* Parameter: 
  * playerId 
* Response:
```
{
  "playerId":1,
  "name": "Foo Bar",
  "loginId": "foobar"
}
```

### 3. get player list
* URL: `/players`
* Method: GET
* Response:
```
[
{
  "playerId":1,
  "name": "Foo Bar"
  "loginId": "foobar"
},
...
]
```

### 4. Add a single match
* URL: `/singlemathes`
* Method: POST
* Paramter: 
```

{
"player1Id": \<player 1 player id\>,
"player2Id": \<player 2 player id\>, 
"startTime":"2020-03-09 00:00:00",
"games":[
  {
    "seq":1
    "player1Point": 11,
    "player2Point": 9
  },
  ...
],
}
```

### 5. get a single match by match id
* URL: `/singlematches/\<matchId>`
* Method: GET
* Parameters: 
  * matchId


### 6. get single match by players
Get a list of single matches the player(s) participated on the given date.
* URL: `/singlemathes`
* Method: GET
* Parameters: 
  * playerIds
  * date






