# From Wikipedia, the free encyclopedia

Example of a one-dimensional (constraint) knapsack problem: which boxes should be chosen to maximize the amount of money while still keeping the overall weight under or equal to 15 kg? A multiple constrained problem could consider both the weight and volume of the boxes.
(Solution: if any number of each box is available, then three yellow boxes and three grey boxes; if only the shown boxes are available, then all but the green box.)
The knapsack problem or rucksack problem is a problem in combinatorial optimization: Given a set of items, each with a weight and a value, determine the number of each item to include in a collection so that the total weight is less than or equal to a given limit and the total value is as large as possible. It derives its name from the problem faced by someone who is constrained by a fixed-size knapsack and must fill it with the most valuable items.

The problem often arises in resource allocation where there are financial constraints and is studied in fields such as combinatorics, computer science, complexity theory, cryptography, applied mathematics, and daily fantasy sports.

The knapsack problem has been studied for more than a century, with early works dating as far back as 1897.[1] The name "knapsack problem" dates back to the early works of mathematician Tobias Dantzig (1884–1956),[2] and refers to the commonplace problem of packing the most valuable or useful items without overloading the luggage.

# Knapsack First Fit Problem
The Jenetics library allows us to solve even more sophisticated problems, such as the Knapsack problem. Briefly speaking, in this problem, we have a limited space in our knapsack, and we need to decide which items to put inside.

Let’s start with defining the bag size and number of items:

`int nItems = 15;`
`double ksSize = nItems * 100.0 / 3.0;`
In the next step, we’ll generate a random array containing KnapsackItem objects (defined by size and value fields) and we’ll put those items randomly inside the knapsack, using the First Fit method:

`KnapsackFF ff = new KnapsackFF(Stream.generate(KnapsackItem::random)`
  `.limit(nItems)`
  `.toArray(KnapsackItem[]::new), ksSize);`

Next, we need to create the Engine:

`Engine<BitGene, Double> engine`
  `= Engine.builder(ff, BitChromosome.of(nItems, 0.5))`
  `.populationSize(500)`
  `.survivorsSelector(new TournamentSelector<>(5))`
  `.offspringSelector(new RouletteWheelSelector<>())`
  `.alterers(new Mutator<>(0.115), new SinglePointCrossover<>(0.16))`
  `.build();`

There are a few points to note here:

population size is 500
the offspring will be chosen through the tournament and roulette wheel selections
as we did in the previous subsection, we need also to define the alterers for the newly created offspring
There is also one very important feature of Jenetics. We can easily collect all statistics and insights from the whole simulation duration. We are going to do this by using the EvolutionStatistics class:

`EvolutionStatistics<Double, ?> statistics = EvolutionStatistics.ofNumber();`

Finally, let’s run the simulations:

`Phenotype<BitGene, Double> best = engine.stream()`
  `.limit(bySteadyFitness(7))`
  `.limit(100)`
  `.peek(statistics)`
  `.collect(toBestPhenotype());`

Please note that we are updating the evaluation statistics after each generation, which is limited to 7 steady generation and a maximum of 100 generations in total. In more detail there are two possible scenarios:

we achieve 7 steady generations, then the simulation stops
we cannot get 7 steady generations in less than 100 generations, so the simulation stops due to the second limit()
It’s important to have maximum generations limit, otherwise, the simulations may not stop in a reasonable time.

The final result contains a lot of information:


* `+---------------------------------------------------------------------------+`
* `|  Time statistics                                                          |`
* `+---------------------------------------------------------------------------+`
* `|             Selection: sum=0,039207931000 s; mean=0,003267327583 s        |`
* `|              Altering: sum=0,065145069000 s; mean=0,005428755750 s        |`
* `|   Fitness calculation: sum=0,029678433000 s; mean=0,002473202750 s        |`
* `|     Overall execution: sum=0,111383965000 s; mean=0,009281997083 s        |`
* `+---------------------------------------------------------------------------+`
* `|  Evolution statistics                                                     |`
* `+---------------------------------------------------------------------------+`
* `|           Generations: 12                                                 |`
* `|               Altered: sum=7 664; mean=638,666666667                      |`
* `|                Killed: sum=0; mean=0,000000000                            |`
* `|              Invalids: sum=0; mean=0,000000000                            |`
* `+---------------------------------------------------------------------------+`
* `|  Population statistics                                                    |`
* `+---------------------------------------------------------------------------+`
* `|                   Age: max=10; mean=1,792167; var=4,657748                |`
* `|               Fitness:                                                    |`
* `|                      min  = 0,000000000000                                |`
* `|                      max  = 716,684883338605                              |`
* `|                      mean = 587,012666759785                              |`
* `|                      var  = 17309,892287851708                            |`
* `|                      std  = 131,567063841418                              |`
* `+---------------------------------------------------------------------------+`


This particular time, we were able to put items with a total value of 716,68 in the best scenario. We also can see the detailed statistics of evolution and time.

How to test?

It is a fairly simple process — just open the main file related to the problem and first run the algorithm. Once we have a general idea, then we can start playing with the parameters.