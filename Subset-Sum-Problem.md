Another use case for Jenetics is to solve the subset sum problem. In brief, the challenge to optimize is that, given a set of integers, we need to find a non-empty subset whose sum is zero.

There are predefined interfaces in Jenetics to solve such problems:

**public class SubsetSum implements Problem<ISeq<Integer>, EnumGene<Integer>, Integer> {**
    **// implementation**
**}**
As we can see, we implement the Problem<T, G, C>, that has three parameters:

<T> – the argument type of the problem fitness function, in our case an immutable, ordered, fixed sized Integer sequence ISeq<Integer>
<G> – the gene type the evolution engine is working with, in this case, countable Integer genes EnumGene<Integer>
<C> – the result type of the fitness function; here it is an Integer
In order to use the Problem<T, G, C> interface, we need to override two methods:

**@Override**
**public Function<ISeq<Integer>, Integer> fitness() {**
    **return subset -> Math.abs(subset.stream()**
      **.mapToInt(Integer::intValue).sum());**
**}**
 
**@Override**
**public Codec<ISeq<Integer>, EnumGene<Integer>> codec() {**
    **return codecs.ofSubSet(basicSet, size);**
**}**
In the first one, we define our fitness function, whereas the second one is a class containing factory methods for creating common problem encodings, for example, to find the best fixed-size subset from a given basic set, as in our case.

Now we can proceed to the main part. At the beginning, we need to create a subset to use in the problem:

**SubsetSum problem = of(500, 15, new LCG64ShiftRandom(101010));**
Please note that we are using the LCG64ShiftRandom generator provided by Jenetics. In the next step, we are building the engine of our solution:

In the next step, we are building the engine of our solution:

**Engine<EnumGene<Integer>, Integer> engine = Engine.builder(problem)**
  **.minimizing()**
  **.maximalPhenotypeAge(5)**
  **.alterers(new PartiallyMatchedCrossover<>(0.4), new Mutator<>(0.3))**
  **.build();**
We try to minimize the result (optimally the result will be 0) by setting the phenotype age and alterers used to alter the offspring. In the next step we can obtain the result:

**Phenotype<EnumGene<Integer>, Integer> result = engine.stream()**
  **.limit(limit.bySteadyFitness(55))**
  **.collect(EvolutionResult.toBestPhenotype());**
Please note that we are using bySteadyFitness() that returns a predicate, which will truncate the evolution stream if no better phenotype could be found after the given number of generations and collect the best result. If we get lucky, and there is a solution to the randomly created set, we’ll see something similar to this:

If we get lucky, and there is a solution to the randomly created set, we’ll see something similar to this:

[85|-76|178|-197|91|-106|-70|-243|-41|-98|94|-213|139|238|219] --> 0
Otherwise, the sum of subset will be different than 0.