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

This section is organized in the following way. First, the positive and negative differences are segragated. It is worth mentioning that for a pair of categories X and Y, the d value for the pair XY is the inverse of the value for the pair YX. 
For example, for the CBO metric, the pair Heterogeneous and Clean is 0.8383, and the pair Clean and Heterogeneous is 0.8383. 

Furthermore, the positive and negative results are organized by metric. 
Het: Heterogeneous classes
Clean: Classes without bad smell
HomFE: Homogeneous Feature Envy
HomLM: Homogeneous Long Method
IsolLC: Classes with only one smell, the Large Class
IsolRB: Classes with only one smell, the Refused Bequest
IsolLM: Classes with only one smell, the Long Method
IsolFE: Classes with only one smell, the Feature Envy

## Positive Differences
### CBO
HetAndClean;0.8383 <br>
HetAndHomFE;0.4827
HetAndHomLM;0.2234
HetAndIsolFE;0.7577
HetAndIsolLM;0.2943
HetAndIsolRB;0.7434
HomFEAndClean;0.3259
HomFEAndIsolFE;0.2229
HomFEAndIsolRB;0.1965
HomLMAndClean;1.0143
HomLMAndIsolFE;0.8866
HomLMAndIsolLM;0.1061
HomLMAndIsolRB;0.8813
IsolFEAndClean;0.1764
IsolLCAndClean;1.1136
IsolLCAndIsolLM;0.6373
IsolLCAndIsolRB;1.0343
IsolLMAndClean;0.9585
IsolLMAndIsolRB;0.8162
IsolRBAndClean;0.2425

### WMC
HetAndClean;1.117
HetAndHomFE;0.6559
HetAndHomLM;0.6233
HetAndIsolFE;1.0236
HetAndIsolLM;0.9052
HetAndIsolRB;1.0963
HomFEAndClean;0.4715
HomFEAndIsolFE;0.3316
HomFEAndIsolLM;0.1957
HomFEAndIsolRB;0.4262
HomLMAndClean;0.9124
HomLMAndIsolFE;0.7465
HomLMAndIsolLM;0.4979
HomLMAndIsolRB;0.9085
IsolFEAndClean;0.2964
IsolFEAndIsolRB;0.209
IsolLCAndClean;1.2397
IsolLCAndIsolLM;1.0945
IsolLCAndIsolRB;1.221
IsolLMAndClean;0.4488
IsolLMAndIsolRB;0.3933
IsolRBAndClean;0.1348

### DIT
HetAndClean;0.3955
HetAndHomFE;0.2528
HetAndHomLM;0.1037
HetAndIsolFE;0.3329
HetAndIsolLC;0.255
HetAndIsolLM;0.0308
HetAndIsolRB;0.0696
HomFEAndClean;0.0944
HomFEAndIsolFE;0.0296
HomLMAndClean;0.3879
HomLMAndIsolFE;0.3062
HomLMAndIsolLC;0.202
IsolFEAndClean;0.0854
IsolLCAndClean;0.1364
IsolLMAndClean;0.4835
IsolLMAndIsolRB;0.0523
IsolRBAndClean;0.4482

### RFC
HetAndClean;1.3022
HetAndHomFE;0.7621
HetAndHomLM;0.7833
HetAndIsolFE;1.0912
HetAndIsolLM;0.8401
HetAndIsolRB;1.2588
HomFEAndClean;0.7698
HomFEAndIsolFE;0.4225
HomFEAndIsolLM;0.0099
HomFEAndIsolRB;0.6967
HomLMAndClean;1.1527
HomLMAndIsolFE;0.706
HomLMAndIsolLM;0.1222
HomLMAndIsolRB;1.1069
IsolFEAndClean;0.5076
IsolFEAndIsolRB;0.3971
IsolLCAndClean;1.2916
IsolLCAndIsolLM;0.9573
IsolLCAndIsolRB;1.2558
IsolLMAndClean;1.0671
IsolLMAndIsolRB;1.0144
IsolRBAndClean;0.1503

### maxNest
HetAndClean;0.2308
HetAndHomFE;0.0808
HetAndHomLM;0.2537
HetAndIsolFE;0.1736
HetAndIsolLM;0.361
HetAndIsolRB;0.3358
HomFEAndClean;0.1532
HomFEAndHomLM;0.1808
HomFEAndIsolFE;0.0978
HomFEAndIsolLM;0.3027
HomFEAndIsolRB;0.273
HomLMAndIsolLM;0.1753
HomLMAndIsolRB;0.1235
IsolFEAndClean;0.0415
IsolFEAndIsolLM;0.2025
IsolFEAndIsolRB;0.1695
IsolLCAndClean;0.5257
IsolLCAndIsolLM;0.622
IsolLCAndIsolRB;0.6041

## Negatives
### CBO
HetAndIsolLC;-0.3126
HomFEAndHomLM;-0.3868
HomFEAndIsolLC;-0.7744
HomFEAndIsolLM;-0.3174
HomLMAndIsolLC;-0.5709
IsolFEAndIsolLC;-1.0448
IsolFEAndIsolLM;-0.8222
IsolFEAndIsolRB;-0.0562

# WMC
HetAndIsolLC;-0.3958
HomFEAndHomLM;-0.1489
HomFEAndIsolLC;-0.9201
HomLMAndIsolLC;-0.8982
IsolFEAndIsolLC;-1.1725
IsolFEAndIsolLM;-0.22

### DIT
HomFEAndHomLM;-0.2002
HomFEAndIsolLC;-0.0228
HomFEAndIsolLM;-0.2726
HomFEAndIsolRB;-0.2396
HomLMAndIsolLM;-0.0979
HomLMAndIsolRB;-0.0491
IsolFEAndIsolLC;-0.0625
IsolFEAndIsolLM;-0.4032
IsolFEAndIsolRB;-0.3649
IsolLCAndIsolLM;-0.2857
IsolLCAndIsolRB;-0.2485

### RFC
HetAndIsolLC;-0.2992
HomFEAndHomLM;-0.0751
HomFEAndIsolLC;-0.9082
HomLMAndIsolLC;-0.9172
IsolFEAndIsolLC;-1.1369
IsolFEAndIsolLM;-0.6023

### maxNest
HetAndIsolLC;-0.3093
HomFEAndIsolLC;-0.3873
HomLMAndClean;-0.0502
HomLMAndIsolFE;-0.0758
HomLMAndIsolLC;-0.5399
IsolFEAndIsolLC;-0.4673
IsolLMAndClean;-0.2758
IsolLMAndIsolRB;-0.112
IsolRBAndClean;-0.2097





