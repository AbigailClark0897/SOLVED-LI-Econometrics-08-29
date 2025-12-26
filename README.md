Download Link: https://assignmentchef.com/product/SOLVED-LI-Econometrics-08-29

<p></p>
<p align="center">
	<b><span>LI Econometrics (08 29172)</span></b><b></b> 
</p>
<p align="center">
	<b><span>Stata Assignment</span></b> 
</p>
<p align="justify">
	In this assignment, you will explore correlates of earnings. You will use data on real individuals collected by the Office for National Statistics and published in the Quarterly Labour Force Survey.
</p>
<p align="justify">
	In the course of working on this assignment, you will:
</p>
<p align="justify">
	• be introduced to an important source of data for research on the UK (the UK Data Service);
</p>
<p align="justify">
	• become familiar with processing and analysing data using Stata;
</p>
<p align="justify">
	• interpret regression output;
</p>
<p align="justify">
	• develop critical thinking about economic phenomena and econometric analysis of them.
</p>
<p align="justify">
	<b>Practical details</b><b></b> 
</p>
<p align="justify">
	Word limit: no more than 1500 words. Reasonable use of tables and figures does not count toward the word limit.
</p>
<p align="justify">
	Submission file: one file (in .pdf or .doc format).
</p>
<p align="justify">
	Sections: Please label the sections and sub-sections clearly.
</p>
<p align="justify">
	Figures and tables: should be numbered and titled appropriately. Tables should be formatted and presented as in standard economics journals (copy-pasted output from Stata is not acceptable).
</p>
<p align="justify">
	Appendix: an appendix should be included at the end of the assignment, containing a copy of the Stata code used to obtain the results. This should be the exact code used to go from loading the dataset to generating the results presented (no more, no less). For convenience, you can simply copy and paste the .do file.
</p>
<p align="justify">
	<b>Preliminaries</b><b></b> 
</p>
<p align="justify">
	You will have familiarised yourself with how to use the UK Data Service in the support session in week 6. Following the same steps, access and download “Quarterly Labour Force Survey, April-June, 2018 (SN 8381)".
</p>
<p align="justify">
	<b>0. Loading data and defining the sample</b><b></b> 
</p>
<p class="15" align="justify">
	a)&nbsp;Load the main dataset (lfsp_aj18_eul.dta) in Stata.
</p>
<p class="15" align="justify">
	b)&nbsp;We will focus on individuals reporting positive gross weekly earnings and not currently working towards a qualification. To keep only these observations, do:
</p>
<p align="justify">
	keep if GRSSWK &gt; 0 &amp; QULNOW == 2
</p>
<p class="15" align="justify">
	c)&nbsp;Check: the resulting dataset should contain 9141 observations. If this is not the case, something has gone wrong somewhere.
</p>
<p>
	<b></b> 
</p>
<p align="justify">
	<b>Section A</b><b></b> 
</p>
<p align="justify">
	<b>1. Region and earnings</b><b></b> 
</p>
<p class="15" align="justify">
	a)&nbsp;Plot the distribution of weekly earnings (GRSSWK) in a histogram and provide a brief comment.
</p>
<p class="15" align="justify">
	b)&nbsp;Now let us think about the region in which the respondents live. With reference to economic theory and intuition, why might there be regional differences in earnings?
</p>
<p class="15" align="justify">
	c)&nbsp;Construct a new variable by taking the logarithm of gross weekly earnings, i.e. log(GRSSWK).&nbsp;Then, using the variable AGE, create a new variable that represents the squared age. Further, using the variable COUNTRY, that represents the country within the UK that the respondent lives in, create dummy variables for each one, i.e. England, Scotland, Wales and Northern Ireland (make sure that your Scotland variable includes both the categories of “Scotland” and “Scotland North of Caledonian Canal”). Using Wales as the baseline country, estimate the regression:
</p>
<p align="justify">
	logGRSSWKi=α+γ1Agei+γ2Agei2+β1Englandi+β2Scotlandi+β3Northern Irelandi+ϵi (1)
</p>
<p align="justify">
	Report your findings in a table, discuss the coefficients and comment on the country differences that you have found.
</p>
<p class="15" align="justify">
	d)&nbsp;Using Stata’s test&nbsp;command, perform. three tests to show whether there are any statistical differences in earnings between residents living in (i) England and Scotland; (ii) England and Northern Ireland; and (iii) Scotland and Northern Ireland. Specifically for test (i), show also how it can be done by hand, i.e. by calculating the <i>F</i> statistic yourself (make sure you show all your calculations as well as the restricted model that you need to estimate in order to calculate the test statistic).
</p>
<p class="15" align="justify">
	e)&nbsp;Now let’s consider only residents that live in England, by removing anyone that lives in the other nations (you can use the keep&nbsp;command for this). The resulting dataset should contain 7616 observations. Using the URESMC variable, create dummy variables for each region in England and estimate a regression that includes the age variables and these region dummies (use Merseyside as the base category as it has the fewest observations). Report your findings in a new table and make sure that your regional dummies have meaningful names. Are there significant regional differences in earnings? Do your findings support your economic intuition about regional effects, for example, do your results show a London effect?
</p>
<p align="justify">
	<b>2. Education</b><b></b> 
</p>
<p class="15" align="justify">
	a)&nbsp;The variable HIQUL15D details the highest qualification that each respondent has achieved. Tabulate HIQUL15D to see what categories exist. Remove anyone that either did not answer or did not know their highest qualification, i.e. keep only those people that have a qualification of some sort or have no qualifications at all. This should leave you with 7521 observations. Create a dummy variable that takes the value 1 if someone has a degree or equivalent and 0 otherwise. &nbsp;Run the same regression as in part 1e) but now include your degree dummy as well. Report your findings in the same table from part 1e). With reference to links between education and region, how might differences between these results and those from part 1e) be explained?
</p>
<p class="15" align="justify">
	b)&nbsp;Run a test to see whether all the region coefficients are the same. Then run the test again but exclude Inner London, Outer London and the rest of the southeast. Are these results what you expected?
</p>
<p>
	<b>Section B</b><b></b> 
</p>
<p align="justify">
	<b>3. Other factors</b><b></b> 
</p>
<p class="15" align="justify">
	a)&nbsp;Pick an additional dimension on which information is available in the dataset (consult the user manual and codebook (lfs_user_guide_vol3_variabledetails2018.pdf) for details) and construct variable(s) which allow you to explore the relationship between this dimension and earnings. Without running additional regressions (yet), why does economic theory tell you to expect this dimension to matter for earnings? Do you think your chosen dimension might vary across English regions, or between respondents with and without a degree?
</p>
<p class="15" align="justify">
	b)&nbsp;In the sample you used for part 2, estimate additional regressions to test whether your theoretical predictions hold in the data. Present these in a second table and discuss. What do your findings tell you about how your chosen dimension matters for earnings?
</p>
<p align="justify">
	<b>4. Taking a step back</b><b></b> 
</p>
<p class="15" align="justify">
	a)&nbsp;In defining our sample, we kept only individuals reporting positive gross weekly earnings. Why might that affect any conclusions we draw about regional differences in labour market outcomes?
</p>
<p class="15" align="justify">
	b)&nbsp;When conducting our regional analysis above, we considered respondents’ region of residence. The people residing in a region will be a mix of those who were born there (“non-movers”) and those who moved there from other regions or from abroad (“movers”). Suppose we could distinguish between “movers” and “non-movers”. Speculate on how you think the various results you have found in your analysis might differ between the two groups.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com