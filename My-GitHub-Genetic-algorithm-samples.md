# GeneticsMyJavaSample (My code)

 Program that implements a simple genetic algorithm for searching a local minimum of a function within an area [0..1][0..1]

 Genome stores values of a and b, so that meGenome is an array of [NCHROMOSOMES][2]

 Fenotype stores a value of function fitness_fun
   for appropriate chromosome
   myFenotype[i] = fitness_fun(myGenome[i][0], myGenome[i][1])
   a paraboloid function is used as a fitness function

 main loop of REPEATS count calculate a fitness function on the basis of each chromosome.
 Calculates the "top" 2 chromosome, with minimal fenotype values, before order of chromosomes in changed.
 They "survive" on the next generation. 
 On the next generation add some mutation - a small jittering factor to top genes.
 Have crossover:    new genes are produces by some recombination of 2 top chromosome.
 And a generation of new random population of chromosomes appears.
