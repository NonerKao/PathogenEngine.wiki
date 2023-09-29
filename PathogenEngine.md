Introduction quoted from [BoardGameGeek](https://boardgamegeek.com/boardgame/369862/pathogen)

> The Doctor and the Plague try to control two mutually-exclusive worlds at once.

# Rules from BGG

* [English](https://boardgamegeek.com/filepage/248393/pathogen-rulebookeng)
* [Japanese](https://boardgamegeek.com/filepage/248395/pathogen-rulebookjpn)
* [Traditional Chinese](https://boardgamegeek.com/filepage/248396/pathogen-rulebookch)

# SGF Specification

## General idea

Mapping Docker-vs-Plague (setup and main game phases) and Human-vs-Underworld (setup phase) information existing SGF attributes are straightforwardly done by simple treating them as White-vs-Black.

## An example

```
(;FF[4]GM[41]SZ[6]
GN[https://boardgamegeek.com/boardgame/369862/pathogen]
;C[Setup0]
AW[aa][ab][ad][ae][bb][bc][bf][ca][cd][ce][dc][dd][df][ea][ec][ee][fa][fb][fe][ff]
AB[ac][af][ba][bd][be][cb][cc][cf][da][db][de][eb][ed][ef][fc][fd]
;C[Setup1]AB[ab][cd][ef][bc]
;C[Setup2.1]AW[aa]
;C[Setup2.2]AB[ac]
;C[Setup2.3]AW[af]
;C[Setup2.4]AB[ad]
;C[Setup3]AW[ij]
;B[jj][ad][cd][ad][ad][ad][ad]
;W[ii][hh][aa][ab][bb][ab][aa][aa][aa][aa]
)
```

## Attributes

A Pathogen gameplay can be compactly represented with only a few attributes. No custom attributes are needed. The following section elaborates how the notation maps to Pathogen.

### Game Information

* Pathogen SGF spec conforms to the [SGF File Format FF[4]](https://www.red-bean.com/sgf/index.html), so `FF[4]` is a must.
* `GM[41]` is considered resolved for Pathogen.
* `SZ[6]` doesn't really have any effect since there isn't any relevant variants.
* Other `game-info` attributes can be applied without translation.

### Setup

The multiple setup phases in Pathogen gameplay is tricky. As mentioned, this spec overloads the meaning of `AB` and `AW` so that they represent the object or type of a grid at the same time.  Different phases are broken down below.

#### Setup 0: Forming the board

Pathogen has two boards. One is compass board, which we will visit soon. The other is the main board, a 6*6 square. It is also just called **the board**. All grids in the board has a unique identity: each is either belong to **Human World** or **Under World**. Intuitively, in SGF we use `AW` for the Human and `AB` for the Underworld.

> It is worth mentioning that the coordination for the board ranges from `aa` to `ff`, while the compass, a 5*5 square, has coordination from `gg` to `kk`.

There is only one node (within a game tree) in this phase, including three attributes

* `C[Steup0]`: explicitly states this phase
* `AW[xx][xx]...[xx]AB[xx][xx]...[xx]`: both attributes followed by a series of coordinates that indicating which grid belongs to which world, and all `xx` indicators here lie within the range from `aa` to `ff`

#### Setup 1: Initial plague

In this setup phase, the Plague player has to put exactly 4 plague markers onto the board. Each quadrant should contain exactly one. Also, no any pair of them shares a column or a row. It simply follows,

* `C[Steup1]`: explicitly states this phase
* `AB[xx][xx][xx][xx]`

#### Setup 2: Doctor and Plague players take turns to place their heroes

> Note: BGG requires login for the access of the English rule book, so it currently keeps me away from getting the official terms for the objects in the game. I may synchronize them later.

The Doctor player controls Doctor in the Human world and Angel in the Underworld, while the Plague player controls Wizard and Demon respectively. The detail checks are left to the client. Here, it is sufficient to record the coordinates where the four heroes are placed. As a result, there are four nodes in this phase,

* `C[Steup2.n]`: explicitly states this phase with n showing which sub steps it is
* `AW[xx]` or `AB[xx]`: denoting where the Doctor or Plague player puts the hero token

#### Setup 3: The Doctor player initialize the compass

The move system in Pathogen is innovative and interesting, and the core of the system is the compass board. A normal move on the board is decided by valid routes from `the opponet's marker on the compass` to `my marker on the compass`.
The Plague is the leading player, so the Doctor's marker on the compass should be setup now.

* `C[Steup3]`: explicitly states this phase
* `AW[ij]`: denoting the Doctor's marker on the compass, valid ranges are `gg` to `kk`

### Main game

Consider the first move of the above example,

> ;B[jj][ad][cd][ad][ad][ad][ad]

As usual, `B` denotes the Plague's move and `W` for the Doctor. The travel of any hero results in some markers (plagues and vaccines) left on their trajectory, which are denoted by `C`. Each node represents one total move that consists of

* Compass move (`[jj]`) : What the Plague play made now is `jj`. Recall: In the Setup 3 phase, the Doctor's compass marker was at `ij`. Therefore,
* Board move (`[ad][cd]`): The move on the board is restricted to the valid routes **similar to** the routes from `ij` to `jj`, which  has **cardinal distance one**. The Plague player makes a move, from `ad` to `cd`.
* Spread/Cure (`[ad][ad][ad][ad]`): except for the destination grid, the player should follow certain rules to put their markers on the trajectory just taken. The Plague player can put up to four plagues in a move and The Doctor can do five.

Consider the following move by the Doctor, and we can check the last special notation in this spec.

> ;W[ii][hh][aa][ab][bb][ab][aa][aa][aa][aa]

The Doctor player has a right to **lock down** the world. They declare a lock down by centering their compass marker. As what we can see here, a `ii`. After declaring a lock down, the Doctor player can rotate the compass board so that they can effectively reset the starting point of their route. Instead of recording the degrees of this rotation, it is far more easier to just record the Plague's marker after a lockdown rotation, so here coms `hh`. The rest follows.