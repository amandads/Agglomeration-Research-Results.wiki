This wiki presents the online appendix for the work "On the Identification and Evaluation of Bad Smell Agglomerations" by Amanda Santana, Daniel Cruz and Eduardo Figueiredo.


# Ground Truth Selected Systems

The first column of the table presents the system name and its respective version. The second column presents its total number of lines of code, and third and fourth columns presents the number of classes of the system and the number of the methods of the system, respectively. The fifth column presents the domain that the system belong, according with the classification of Tempero et al. The last column presents the total number of Bad Smell found in the system.


![Systems Belonging to Ground Truth](https://github.com/amandads/Agglomeration-Research-Results/blob/master/SystemTable.PNG)

<br>
Ewan Tempero, Craig Anslow, Jens Dietrich, Ted Han, Jing Li, Markus Lumpe, Hayden Melton and James Noble 'Qualitas Corpus: A Curated Collection of Java Code for Empirical Studies' 2010 Asia Pacific Software Engineering Conference (APSEC2010), pp336–345, December 2010.

# Ground Truth Evaluation Questions

These questions are organized by the level of granularity. An instance may be of the class level or the method level. The questions are further organized by the bad smell that it address. In front of each question is the expected result to consider the instance as containing the evaluated smell. It is worth mentioning that each evaluator answered six questions for each instance evaluated, mitigating the bias of knowing which bad smell he/she is evaluating.

## Class Level Questions
### God Class
1. Does the class have more than one responsibility? Yes
2. Does the class have functionality that would fit better into other classes? Yes
3. Would splitting up the class improve the overall design? Yes
<br>
Based on: Jan Schumacher, Nico Zazworka, Forrest Shull, Carolyn Seaman, and Michele Shaw. 2010. Building empirical support for automated code smell detection. In Proceedings of the 2010 ACM-IEEE International Symposium on Empirical Software Engineering and Measurement (ESEM ’10). Association for Computing Machinery, New York, NY, USA, Article 8, 1–10. DOI:https://doi.org/10.1145/1852786.1852797

### Refused Bequest
1. Does the class use only a little of parent's behavior? Yes
2. Does the parent class provide more than a few protected members? Yes
3. Does the class is too small/simple? No
<br>
Based on: Michele Lanza, Radu Marinescu, and Stéphane Ducasse. 2005. Object-Oriented Metrics in Practice. Springer-Verlag, Berlin, Heidelberg.

## Method Level Questions
### Feature Envy
1. Does the method use directly more than a few attributes of other classes? Yes
2. Does the method use far more attributes from other classes than its own? Yes
3. Do the used "foreign" attributes belong to very few other classes? Yes
<br>
Based on: Michele Lanza, Radu Marinescu, and Stéphane Ducasse. 2005. Object-Oriented Metrics in Practice. Springer-Verlag, Berlin, Heidelberg.

### Long Method
1. Does the method have many conditional branches? Yes
2. Does the method is excessively large? Yes
3. Does the method use many variables? Yes
<br>
Based on: Michele Lanza, Radu Marinescu, and Stéphane Ducasse. 2005. Object-Oriented Metrics in Practice. Springer-Verlag, Berlin, Heidelberg.


# Downloading Ground Truth
The Ground Truth can be viewed and downloaded [Here](https://github.com/amandads/Agglomeration-Research-Results/blob/master/agglClassified.txt)

# Cohen's d Results

This section is organized in the following way. First, the positive and negative differences are segragated. It is worth mentioning that for a pair of categories X and Y, the d value for the pair XY is the inverse of the value for the pair YX. 
For example, for the CBO metric, the pair Heterogeneous and Clean is 0.8383, and the pair Clean and Heterogeneous is 0.8383. 

Furthermore, the positive and negative results are organized by metric. <br>
Het: Heterogeneous classes<br>
Clean: Classes without bad smell<br>
HomFE: Homogeneous Feature Envy<br>
HomLM: Homogeneous Long Method<br>
IsolLC: Classes with only one smell, the Large Class<br>
IsolRB: Classes with only one smell, the Refused Bequest<br>
IsolLM: Classes with only one smell, the Long Method<br>
IsolFE: Classes with only one smell, the Feature Envy<br>


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">
<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 14">
<style id="Pasta1_13443_Styles">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
.xl1513443
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	mso-background-source:auto;
	mso-pattern:auto;
	white-space:nowrap;}
.xl6313443
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:"\#\,\#\#0";
	text-align:general;
	vertical-align:bottom;
	mso-background-source:auto;
	mso-pattern:auto;
	white-space:nowrap;}
-->
</style>
</head>

<body>

<table border=0 cellpadding=0 cellspacing=0 width=576 style='border-collapse:
 collapse;table-layout:fixed;width:432pt'>
 <col width=64 span=9 style='width:48pt'>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 width=64 style='height:15.0pt;width:48pt'></td>
  <td class=xl1513443 width=64 style='width:48pt'>Heteroge<span
  style='display:none'>neous</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousFE</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousLM</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedLC</td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedR<span
  style='display:none'>B</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedFE</td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedL<span
  style='display:none'>M</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>Clean</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 colspan=2 style='height:15.0pt'>Heterogeneous</td>
  <td class=xl1513443>0.483</td>
  <td class=xl1513443>0.223</td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.743</td>
  <td class=xl1513443>0.758</td>
  <td class=xl1513443>0.294</td>
  <td class=xl1513443>0.838</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 colspan=2 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.196</td>
  <td class=xl1513443>0.223</td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.326</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 colspan=2 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1513443>0.387</td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.881</td>
  <td class=xl1513443>0.887</td>
  <td class=xl1513443>0.106</td>
  <td class=xl6313443 align=right>1.014</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1513443>0.313</td>
  <td class=xl1513443>0.775</td>
  <td class=xl1513443>0.571</td>
  <td class=xl1513443></td>
  <td class=xl6313443 align=right>1.034</td>
  <td class=xl6313443 align=right>1.045</td>
  <td class=xl1513443>0.637</td>
  <td class=xl6313443 align=right>1.114</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 colspan=2 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.056</td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.243</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 colspan=2 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.176</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 colspan=2 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1513443>0.317</td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.816</td>
  <td class=xl1513443>0.822</td>
  <td class=xl1513443></td>
  <td class=xl1513443>0.958</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>Clean</td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
  <td class=xl1513443></td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
 </tr>
 <![endif]>
</table>

</div>
</body>

</html>


