# --- Day 22: Monkey Map ---
## Part 1:
The monkeys take you on a surprisingly easy trail through the jungle. They're even going in roughly the right direction according to your handheld device's Grove Positioning System.

As you walk, the monkeys explain that the grove is protected by a force field. To pass through the force field, you have to enter a password; doing so involves tracing a specific path on a strangely-shaped board.

At least, you're pretty sure that's what you have to do; the elephants aren't exactly fluent in monkey.

The monkeys give you notes that they took when they last saw the password entered (your puzzle input).

For example:
```
        ...#
        .#..
        #...
        ....
...#.......#
........#...
..#....#....
..........#.
        ...#....
        .....#..
        .#......
        ......#.
```
10R5L5R10L4R5L5

The first half of the monkeys' notes is a map of the board. It is comprised of a set of open tiles (on which you can move, drawn .) and solid walls (tiles which you cannot enter, drawn #).

The second half is a description of the path you must follow. It consists of alternating numbers and letters:

    A number indicates the number of tiles to move in the direction you are facing. If you run into a wall, you stop moving forward and continue with the next instruction.
    A letter indicates whether to turn 90 degrees clockwise (R) or counterclockwise (L). Turning happens in-place; it does not change your current tile.

So, a path like 10R5 means "go forward 10 tiles, then turn clockwise 90 degrees, then go forward 5 tiles".

You begin the path in the leftmost open tile of the top row of tiles. Initially, you are facing to the right (from the perspective of how the map is drawn).

If a movement instruction would take you off of the map, you wrap around to the other side of the board. In other words, if your next tile is off of the board, you should instead look in the direction opposite of your current facing as far as you can until you find the opposite edge of the board, then reappear there.

For example, if you are at A and facing to the right, the tile in front of you is marked B; if you are at C and facing down, the tile in front of you is marked D:
```
        ...#
        .#..
        #...
        ....
...#.D.....#
........#...
B.#....#...A
.....C....#.
        ...#....
        .....#..
        .#......
        ......#.
```
It is possible for the next tile (after wrapping around) to be a wall; this still counts as there being a wall in front of you, and so movement stops before you actually wrap to the other side of the board.

By drawing the last facing you had with an arrow on each tile you visit, the full path taken by the above example looks like this:
```
        >>v#    
        .#v.    
        #.v.    
        ..v.    
...#...v..v#    
>>>v...>#.>>    
..#v...#....    
...>>>>v..#.    
        ...#....
        .....#..
        .#......
        ......#.
```
To finish providing the password to this strange input device, you need to determine numbers for your final row, column, and facing as your final position appears from the perspective of the original map. Rows start from 1 at the top and count downward; columns start from 1 at the left and count rightward. (In the above example, row 1, column 1 refers to the empty space with no tile on it in the top-left corner.) Facing is 0 for right (>), 1 for down (v), 2 for left (<), and 3 for up (^). The final password is the sum of 1000 times the row, 4 times the column, and the facing.

In the above example, the final row is 6, the final column is 8, and the final facing is 0. So, the final password is 1000 * 6 + 4 * 8 + 0: 6032.

Follow the path given in the monkeys' notes. What is the final password?

## Plan
### Reading the input
We need to first extract the map, let a coordinate consist of a _x_ and a _y_ coordinate: position = (_x_, _y_)
The movement and turn instructions are on the last line.

### Functions 
- Starting Position: Finds the the left most position of the top row.
- move: Attempts to move one forward if the new position is empty returns the new position otherwise returns the current position.
- turn: Changes the current direction left or right and returns the new direction.

### Notes
The most interesting thing about our problem is that we have a screen wrap i.e. if we move off our map we'll reappear on the opposite side. 


## Part 2:

--- Part Two ---

As you reach the force field, you think you hear some Elves in the distance. Perhaps they've already arrived?

You approach the strange input device, but it isn't quite what the monkeys drew in their notes. Instead, you are met with a large cube; each of its six faces is a square of 50x50 tiles.

To be fair, the monkeys' map does have six 50x50 regions on it. If you were to carefully fold the map, you should be able to shape it into a cube!

In the example above, the six (smaller, 4x4) faces of the cube are:
```
        1111
        1111
        1111
        1111
222233334444
222233334444
222233334444
222233334444
        55556666
        55556666
        55556666
        55556666
```
You still start in the same position and with the same facing as before, but the wrapping rules are different. Now, if you would walk off the board, you instead proceed around the cube. From the perspective of the map, this can look a little strange. In the above example, if you are at A and move to the right, you would arrive at B facing down; if you are at C and move down, you would arrive at D facing up:
```
        ...#
        .#..
        #...
        ....
...#.......#
........#..A
..#....#....
.D........#.
        ...#..B.
        .....#..
        .#......
        ..C...#.
```
Walls still block your path, even if they are on a different face of the cube. If you are at E facing up, your movement is blocked by the wall marked by the arrow:
```
        ...#
        .#..
     -->#...
        ....
...#..E....#
........#...
..#....#....
..........#.
        ...#....
        .....#..
        .#......
        ......#.
```
Using the same method of drawing the last facing you had with an arrow on each tile you visit, the full path taken by the above example now looks like this:
```
        >>v#    
        .#v.    
        #.v.    
        ..v.    
...#..^...v#    
.>>>>>^.#.>>    
.^#....#....    
.^........#.    
        ...#..v.
        .....#v.
        .#v<<<<.
        ..v...#.
``` 
The final password is still calculated from your final position and facing from the perspective of the map. In this example, the final row is 5, the final column is 7, and the final facing is 3, so the final password is 1000 * 5 + 4 * 7 + 3 = 5031.

Fold the map into a cube, then follow the path given in the monkeys' notes. What is the final password?

## Plan
We are now posed with an interesting twist, our input is in fact an "unrolled" cube. Now we can write a generalized solution that could roll any possible cube configuration. Or we can implement a hardcoded solution tailored to our given input. For now we've implemented the hardcoded solution. 

### Functions
We'll need to write a function that creates the transitions from our different faces and how the direction changes and create an updated move function that uses these transitions:

- get_transitions: Gets the transitions hardcoded for our given cube.
- updated_move: Uses the transitions for each face.

## Notes
Our given cube looks like: 

```
     _ _ _
    |_|A|B|
    |_|C|_|
    |E|D|_|
    |F|_|_|

```
With each side having a length of 50.

<img src="https://github.com/user-attachments/assets/78f80714-e1f4-4a33-857c-bbe050bd8576" alt="Cube faces ABC" width="560"> <img src="https://github.com/user-attachments/assets/0a0e181e-0278-4655-ac53-c5d9c63c80d3" alt="Cube faces AEF" width="640">


In 3D it would like this: 

Note the direction of the letters, we can see for example that the "south" side of B connects to the "east" side of C. Based on this we can hardcode our transitions that we have implemented in our get transitions function. To demonstrate how it works let's look at the code that creates the transitions for B south to C East:

First find the edges

```
N = 50
positions = set(key for key in grid.keys())
B_South = [i for i in positions if i[1] == N and i[0] <= 3*N and i[0] >= 2*N+1]
C_East  = [i for i in positions if i[0] == 2*N and i[1] <= 2*N and i[1] >= N+1]
```

Next notice that the connecting points are both increasing in _x_ and _y_ for B South and C East respectively. So we can zip them together for the transition

```
transitions = dict()
opposites = {"N": "S", "S": "N",
             "W": "E", "E": "W"}
facings = []
transition = []

# 5. from B_South to C_East
facings.append(("S", "W"))
transition.append([i for i in zip(B_South, C_East)])

for i, faces in enumerate(facings):
        face, new_face = faces
        rf = opposites[face]
        rnf = opposites[new_face]
        for origin, destination in transition[i]:
            transitions[(origin, face)] = (destination, new_face)
            transitions[(destination, rnf)] = (origin, rf)

```
Finally we updated the move function to use the new transitions.
