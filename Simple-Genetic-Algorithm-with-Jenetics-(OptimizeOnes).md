Let’s assume that we need to solve the simplest binary problem, where we need to optimize the positions of the 1 bits in the chromosome consisting of 0’s and 1’s. First, we need to define the factory suitable for the problem:

`Factory<Genotype<BitGene>> gtf = Genotype.of(BitChromosome.of(10, 0.5));`

We created the BitChromosome with a length of 10, and the probability of having 1’s in the chromosome equal to 0.5.

Now, let’s create the execution environment:

`Engine<BitGene, Integer> engine`

  `= Engine.builder(SimpleGeneticAlgorithm::eval, gtf).build();`

The eval() method returns the bit count:

`private Integer eval(Genotype<BitGene> gt) {`

    `return gt.getChromosome().as(BitChromosome.class).bitCount();`

`}`

In the final step, we start the evolution and collect the results:

`Genotype<BitGene> result = engine.stream()`

  `.limit(500)`

  `.collect(EvolutionResult.toBestGenotype());`

The final result will look similar to this:

**Before the evolution:**
**[00000010|11111100]**
**After the evolution:**
**[00000000|11111111]**
We managed to optimize the position of 1’s in the gene.