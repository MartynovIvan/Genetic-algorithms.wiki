Symbolic regression is a classical example in genetic programming and tries to
find a mathematical expression for a given set of values.
Symbolic regression involves finding a mathematical expression, in
symbolic form, that provides a good, best, or perfect fit between a
given finite sampling of values of the independent variables and the
associated values of the dependent variables.

The following example shows how to solve the GP problem with Jenetics. We
are trying to find the polynomial, 
4x^3 − 3x^2 + x, which fits a given data set.
The sample data where created with the polynomial we are searching for. This
makes it easy to check the quality of the approximation found by the GP.

One output of a GP run is shown is shown in next lines. 
If we simplify this program tree, we will get exactly the polynomial which
created the sample data.

digraph T {
    node_2050835901 -> node_511473681;
    node_2050835901 -> node_2011986105;
    node_2011986105 -> node_439904756;
    node_2011986105 -> node_171497379;
    node_171497379 -> node_2012846597;
    node_171497379 -> node_1665404403;
    node_2012846597 -> node_988458918;
    node_2012846597 -> node_1990451863;
    node_1665404403 -> node_1295083508;
    node_1665404403 -> node_249155636;
    node_988458918 -> node_1629604310;
    node_988458918 -> node_142555199;
    node_1990451863 -> node_1320677379;
    node_1990451863 -> node_246399377;
    node_1295083508 -> node_1630521067;
    node_1295083508 -> node_274773041;
    node_249155636 -> node_1629911510;
    node_249155636 -> node_292917034;
    node_511473681 [label="6.0"];
    node_439904756 [label="x"];
    node_1629604310 [label="2.0"];
    node_142555199 [label="0.0"];
    node_988458918 [label="add"];
    node_1320677379 [label="4.0"];
    node_246399377 [label="x"];
    node_1990451863 [label="mul"];
    node_2012846597 [label="sub"];
    node_1630521067 [label="x"];
    node_274773041 [label="x"];
    node_1295083508 [label="sub"];
    node_1629911510 [label="x"];
    node_292917034 [label="5.0"];
    node_249155636 [label="add"];
    node_1665404403 [label="sub"];
    node_171497379 [label="sub"];
    node_2011986105 [label="sub"];
    node_2050835901 [label="add"];
}

add
├── 6.0
└── sub
    ├── x
    └── sub
        ├── sub
        │   ├── add
        │   │   ├── 2.0
        │   │   └── 0.0
        │   └── mul
        │       ├── 4.0
        │       └── x
        └── sub
            ├── sub
            │   ├── x
            │   └── x
            └── add
                ├── x
                └── 5.0