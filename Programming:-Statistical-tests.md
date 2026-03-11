Idea taken from [Three Statistical Test Every Game Developer Should Know](https://www.youtube.com/watch?v=fl9V0U2SGeI)

# Figuring out if a proposed solution is viable

It's easier to prove the null hypothesis (what you want to do won't change anything)

There's a Student's t test which is part of excel. It takes data values, and sample size, and spits out p, which is the percent chance that this is close to the true mean value

if p < 0.05 then there is a very good chance that the change will make a statistically significant difference

Use the confidence interval to figure out the max and min probable change (for example, if the mean is 11 and the confidence is 5, then the change is between 6 and 16 minutes)

Just because something is statiscially different doesn't mean it's practially different. If a time saving measure is only useful if you need it over a thousand times then it's probably not practical to implement.

If the confidence interval goes across 0 then it's useless for our purposes.

# Figuring out if a proposed change is viable

Say we want to make a change, so we take some data before the change and we take some data after the change and we want to know if there's a statistical improvement in one of the metrics we measured

we use either a paired test or a two-sample/unpaired test. Paired is for if we push a change forward for everyone and we compare the data from the same people. Unpaired is if we push the change for some people and not others and we compare those two groups

The null hypothesis is that the change did nothing to the statistic we're looking at.

The p value is the chances that the change did nothing. If it's lower than 0.05 then there's a very good chance that something changed. Then we look at the mean to see what that change was.

So, we start with a question: If I do X, will people do Y? Take two groups. Control gets nothing, Experimental group I do X to. Then we look at the data we get over the next course of time.

To do this we have a relative risk and two-sample z-test. relative risk says "People who do X are Y times more likely to do Z" and the two-sample z-test is a 'difference of proportions' aka "The observed change id X percent, having moved from Y percent to Y + X percent"

For the first one we just divide the higher by the lower to get the number, then do the statistical analysis, find the p value, make sure it's lower than 0.05, and make sure that the confidence interval doesn't overlap so much as to make the data useless.

For the second, we just take the percentages, subtract, then do the same statistical analysis.

What happens if you data is lopsided, like the number of tried to beat a boss, which should be logarithmic, or your rating on apps, which tend to be a mix of 1's and 5's with few 3's.

Averages are sensitive to outliers. When looking at lopsided data, look at the median.

However, we can test if a lopsided outcome would become a normal outcome over time using the Mann-Whitney test. This can be found in the "real statistic in excel" macro package

The more tests you do, the more likely you are to get at least 1 false positive.