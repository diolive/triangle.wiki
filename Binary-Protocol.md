## POST /create
#### RESPONSE {17}
* Id: guid {16}
* Team: byte {1}

## POST /signout
#### REQUEST {16}
* Id: guid {16}

## GET /current/{id}
#### RESPONSE {2 or 3}
* State: enum {1}
  * [0]: Alive
  * [1]: Beaming
  * [2]: Fired
  * [3]: Stunned
  * [4..7]: NOT USED
* MoveDirection: byte {1}
* _{optional}_ BeamDirection: byte {1}

## GET /neighbours/{id}
#### RESPONSE {1 + N * (6 or 7)}
* Count: byte {1}
* _sequence of neighbour dots_ {6 or 7}
  * Team: byte {1}
  * RX: word {2}
  * RY: word {2}
  * State: enum {1}
    * [0]: Alive = always 1
    * [1]: Beaming
    * [2]: Fired
    * [3]: Stunned
    * [4..7]: NOT USED
  * {optional} BeamDirection: byte{1}

## GET /radar/{id}
#### RESPONSE {1 + N * 3}
* Count: byte {1}
* _sequence of radar dots_ {3}:
  * Team: byte {1}
  * RX: byte {1}
  * RY: byte {1}

## POST /update
#### REQUEST {18 or 19}
* Id: guid {16}
* MoveDirection: byte {1}
* Beaming: byte {1} = 0 or 1
* _{optional}_ BeamDirection: byte {1}