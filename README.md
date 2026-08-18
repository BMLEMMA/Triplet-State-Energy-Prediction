# Triplet-State-Energy-Prediction
Predicting the triplet state energies of multiple compounds through DFT-generated data and neural networks

This project makes use of several chemical descriptors generated through RDKit, including molecular weight, number of valence electrons, number of radical electrons, and the number of hydrogen bond acceptors and donors. The idea is to train the model using these descriptors as inputs along with the DFT-generated triplet state energies, so it associates these descriptors with the triplet state energies. 

The triplet state energy calculations were completed using Orca 6.1 with a basis set and functional of B3LYP and 6-311++G*. The selected compounds include: 1,3,5-benzenetricarboxylic acid, 2-nitro-1,3,5-benzenetricarboxylic acid, 2-methoxy-1,3,5-benzenetricarboxylic acid, 2-amino-1,3,5-benzenetricarboxylic acid, 2,4-diamino-1,3,5-benzenetricarboxylic acid, 2-acetamido-1,3,5-benzenetricarboxylic acid, 1,3,5-pyridinetricarboxylic acid, 2-bromo-1,3,5-benzenetricarboxylic acid, Ethene, dichloroethane, tetramethylethene, cyclohexane, cyclopentane, norbornene, styrene, indene, isoprene, cyclohexenone, diphenylacetylene, dimethyldiazene, benzene, napthalene, axulene.

Completed: Initial model
Working on: Calculating more triplet state energies for a bigger sample size.
Future considerations: Model improvement
