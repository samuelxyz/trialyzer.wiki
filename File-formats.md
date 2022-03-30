# Layouts

An example layout file (`colemak_ca_ansi`) is shown below.

```
fingermap: ansi_angle
q w f p b j l u y ;
a r s t g m n e i o '
x c d v z k h , . /
```
The keys in the layout are separated using single spaces. If multiple spaces appear, the key(s) that would have been between the spaces will be skipped. 

Additional specifications may be given on their own lines, which will not be taken as part of the layout. These options are:

- `fingermap:` Specifies the name of a fingermap found in `/fingermaps/`, which will be used for the layout. Defaults to `traditional` if not given.
- `board:` Specifies the name of a board found in `/boards/`, which will be used for the layout. Defaults to `ansi` if not given.
- `first_pos:` Specifies the position of the first key in the layout. The format for this is `first_pos: ROW col`. Defaults to `TOP 1` if not given. Scroll to the bottom of the page for additional information on rows and columns.

# Fingermaps

An example fingermap (`ansi_angle`) is shown below. The format is very similar to the constraintmap specification.

```
LP LP LR LM LI LI RI RI RM RR RP RP RP RP
LP LP LR LM LI LI RI RI RM RR RP RP RP RP
LP LP LR LM LI LI RI RI RM RR RP RP RP
LP LR LM LI LI LI RI RI RM RR RP RP
```
A finger is specified for each key. (Scroll to the bottom of the page for more information on fingers.) Keys are separated using single spaces. If multiple spaces appear, the key(s) that would have been between the spaces will be skipped. 

Additional specifications may be given on their own lines, which will not be taken as part of the fingermap. These options are:

- `first_pos:` Specifies the position of the first key in the fingermap. The format for this is `first_pos: ROW col`. Defaults to `NUMBER 0` if not given. Scroll to the bottom of the page for additional information on rows and columns.

# Boards

An example board (`ansi`) is shown below.

```
NUMBER 0 0.0 4.0 13
TOP 0 0.5 3.0 13
HOME 0 0.75 2.0 12
BOTTOM 0 1.25 1.0 11
THUMB 0 0.75 0.0 3
THUMB 4 6.75 0.0
THUMB 5 9.75 0.0
THUMB 6 11.25 0.0 8
```

Each line in the specification describes the physical coordinates of one or more keys. Scroll to the bottom of the page for more information about coordinates.

The format of each line is `ROW col x y col2`.

- `ROW` and `col` specify the position of the key in question. (This is the same `ROW` and `col` used in fingermaps. Scroll to the bottom of the page for more info.)
- `x` and `y` specify the coordinates of the key.
- `col2` is optional. If present, additional keys in the row will be specified up to and including the key at `ROW col2`, each spaced a distance of +1.0 from the previous key. This feature allows evenly spaced runs of keys to be described in one line, greatly improving conciseness.  
  For example,  
  ```
  HOME 2 0.0 3.0 7
  ````
  is equivalent to:
  ```
  HOME 2 0.0 3.0
  HOME 3 1.0 3.0
  HOME 4 2.0 3.0
  HOME 5 3.0 3.0
  HOME 6 4.0 3.0
  HOME 7 5.0 3.0
  ```

# Constraintmaps

An example constraintmap (`traditional-default`) is shown below. The format is very similar to the fingermap specification.

```
0.025         0.025
          0.015
0.025 0.05 0.05     0.05 0.05 0.025
```

A maximum allowable usage frequency is specified for each key. Keys are separated using single spaces. If multiple spaces appear, the key(s) that would have been between the spaces will be skipped. Any skipped key will be unconstrained; that is, the maximum allowable frequency will be `1.0` (100%).

Additional specifications may be given on their own lines, which will not be taken as part of the constraintmap. These options are:

- `first_pos:` Specifies the position of the first key in the constraintmap. The format for this is `first_pos: ROW col`. Defaults to `TOP 1` if not given. Scroll to the bottom of the page for additional information on rows and columns.