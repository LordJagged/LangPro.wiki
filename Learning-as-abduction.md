The theorem prover learns from Natural Language Inference (NLI) data via abductive reasoning.

Abductive reasoning is obtained by reversing a theorem-proving procedure.
As a result, lexical/phrasal relations are learned that serve as the best explanation for the gold label of an inference problem.
In other words, instead of proving sentence-level inference gold labels with the help of lexical/phrasal relations, the relations are proved taking into account the inference gold labels.

For example, given an NLI problem:  
`No person is touching a domestic animal` ENTAILMENT `There is no girl who is petting a cow`  
abduction allows to infer and learn that `cow` is a `domestic animal`.

## Replicating the results of [Learning as abduction](https://arxiv.org/abs/2010.15909) 
  
