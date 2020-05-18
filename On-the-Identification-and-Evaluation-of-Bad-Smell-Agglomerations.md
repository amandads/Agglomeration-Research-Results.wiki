This wiki presents the online appendix for the work "On the Identification and Evaluation of Bad Smell Agglomerations" by Amanda Santana, Daniel Cruz and Eduardo Figueiredo.


# Ground Truth Selected Systems

The first column of the table presents the system name and its respective version. The second column presents its total number of lines of code, and third and fourth columns presents the number of classes of the system and the number of the methods of the system, respectively. The fifth column presents the domain that the system belong, according with the classification of Tempero et al. The last column presents the total number of Bad Smell found in the system.

![Systems Belonging to Ground Truth](https://github.com/amandads/Agglomeration-Research-Results/blob/master/SystemTable.PNG)


# Ground Truth Evaluation Questions

These questions are organized by the level of granularity. An instance may be of the class level or the method level. The questions are further organized by the bad smell that it address. In front of each question is the expected result to consider the instance as containing the evaluated smell. It is worth mentioning that each evaluator answered six questions for each instance evaluated, mitigating the bias of knowing which bad smell he/she is evaluating.

## Class Level Questions
### God Class
1. Does the class have more than one responsibility? Yes
2. Does the class have functionality that would fit better into other classes? Yes
3. Would splitting up the class improve the overall design? Yes

### Refused Bequest
1. Does the class use only a little of parent's behavior? Yes
2. Does the parent class provide more than a few protected members? Yes
3. Does the class is too small/simple? No

## Method Level Questions
### Feature Envy
1. Does the method use directly more than a few attributes of other classes? Yes
2. Does the method use far more attributes from other classes than its own? Yes
3. Do the used "foreign" attributes belong to very few other classes? Yes

### Long Method
1. Does the method have many conditional branches? Yes
2. Does the method is excessively large? Yes
3. Does the method use many variables? Yes


# Downloading Ground Truth
The Ground Truth can be viewed and downloaded [Here](https://github.com/amandads/Agglomeration-Research-Results/blob/master/agglClassified.txt)

# Cohen's d Results

<table style="width:100%">
 <tr>
   <th scope="col" rowspan="1">Agglomeration Type<\th>
   <th rowspan="5">Heterogeneous<\th>
   <th scope="col" colspan="5">Homogeneous FE<\th>
   <th scope="col" colspan="5">Homogeneous LM<\th>
   <th scope="col" colspan="5">Isolated LC<\th>
   <th scope="col" colspan="5">Isolated RB<\th>
   <th scope="col" colspan="5">Isolated LM<\th>
   <th scope="col" colspan="5">Isolated FE<\th>
   <th scope="col" colspan="5">Clean Classes<\th>
 <\tr>
 
 <tr>
   <th>Heterogeneous<\th>
   <th>CBO: 0.838<\th>
   <th>WMC: 1.116<\th>
   <th>DIT: 0.396<\th>
   <th>RFC: 1.302<\th>
   <th>MaxNest: 0.231<\th>
   <th>Homogeneous FE<\th>
 <\tr>

<\table>