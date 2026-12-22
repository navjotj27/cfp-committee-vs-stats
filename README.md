# College Football Playoff: Committee Decisions vs. Statistical Performance

This project aims to figure out if the CFP placed schools deservedly, this will be done by comparing the seeding and rankings to performance metrics

## Project Overview

With the recent controversy surrounding the CFP, I took it upon myself to find whether or not the CFP committee stripped away a deserving playoff spot to a school. Fans, schools, and even conferences were complaing about the final rankings so I wanted to know if there were any abnormalities this year.

Some questions this project aims to investigate:

- Do playoff selections historically reflect a schools resume?
- Are there non-playoff schools with a resume to compete with playoff schools?
- Are there playoff selections that resemble schools outside the playoff?
- Can clustering identify potential inconsistencies in committee decisions?

## Research Objectives

1. Identify metrics that the committee historically values when selecting its ranked and playoff schools.
2. Identify groups of schools with similar profiles.
3. Provide a new resume based ranking.
4. look for inconsistencies or patterns in CFP selection decisions compared to what they valued throughout the years.

## Data
*the data was collected on Decemeber 12th 2026**

### Data Sources

| Source | Information Collected |
|---|---|
| CFBD | collected the API key to find the following dataframes, CollegeFootballData.com. |
| ratings/fpi | resume base metrics such as SOR, SOS and FPI |
| rankings | historical rankings from different polls |
| games | list of games played along with date, venue, and score lines |
| playoffs/cfp | all schools that made the playoffs since 2014 with information including how they got in and seeding |

### Data Preparation

My data was collected using CFBD's database. I got the dataframes needed then started cleaning them by removing useless columns and renaming others. these dataframes already were already structured to my liking so not much else had to be done. Any NA values or duplicates or such came from the results of transforming or calculations, so these were easy to take care of. one example was when I was calculating the win loss percentage, winless and undefeated schools had a percentage of NA, that was a simple fix since either the wins had to be 0 or the losses. most data sets were merged with the FPI dataframe since thats the one that carried my main statistics and will be used in different ways.

## Methodology

**RINT:** Since the whole premise of this project is about ranks, I wanted a way to find a standardized unit without the gaps between ranks being equal. One solution I found is Rank-Based Inverse Normal Transformation (RINT). RINT forms a streched S-shaped curve, meaning the highest and lowest points are further seperated than the middle. RINT also treats non-ranked stats as a rank so it would be safe to use on any column. I deemed this a best fit for all my stats (including the non-ranked ones) because the gap between rank 1 and rank 7 are not the same as rank 30 and rank 37, ESPNs 2025 SP+ rankings highlight just this.

**Z-Score:** I used this only when clustering, I still used RINT on SOR since that is a ranked stat, but for efficiency and win loss I stuck with z-scores to a degree of 0. I made this decision because I am using these stats to train my model so they do not have to be on the same scale as eachother, unlike when I used RINT because I needed the average between the three.

**Spearman Correlation:** I used spearman correlation to find how well each stat correlates to the CFP ranking and each other. This was the correlation method I chose for the same reason as RINT, and just like RINT it makes every stat into a rank first so there are no discrepancy.

### Exploratory Data Analysis (EDA)
*We will only focus on the CFP aspect here as it created very similar results to the AP poll, and the AP poll will be used for out clustering*
*All plots will still be shown in 'outputs/figures'*

One all my data was cleaned and merged I needed to decide which of the stats I will use, so first I set my dataset up to properly use the spearman correlation on. this includes flipping ranks since spearmans treats a greater number as "better" and also seperating the AP and CFP poll so I can explore both before continuing.

![Heatmap of Stats vs Rank Spearman Correlation](/outputs/figures/spearman_cfp_heatmap.jpeg)

![Heatmap of Stats vs Stats Spearman Correlation](/outputs/figures/stat_vs_cfp_heatmap.jpeg)

From these two heatmaps I came to the conclusion that the only 3 stats that are worthwhile are "SOR", "efficiency" and "win_loss_percentage", the others either are too weak to matter or are indistinguishable.

One thing that caught my eye is how the correlation of T30 wins had a increase around the 2020s, could possibly be because of COVID but it still had a impact before. I further explored results if I included that stat (can be seen in notebook 4), and came to the conclusion that it is not overly different from the data without it. 

To finish off this section I wanted to find the RINT scores for each stat per school, as well has each schools averages. I used the rank_RINT function to find these and it produced a artifical ranking, I am now able to use this to observe and make theories or conclusions about my original question.

| season | school | rint_avg |
|---|---|---|
| 2026 | UTEP | -2.282003 |
| 2026 | Miami | 1.713413 |
| 2026 | Georgia | 2.345319 |

### Gaussian Mixture Model (GMM)

The question I am not answering is to predict which school made the playoffs, but instead to find out if a school is deserving of that spot. I care about schools that made and missed the playoffs, not if they would or wouldn't have made it. So I want to know if a school falls into the same category as playoff schools. A way to figure this out is by using a GMM. essentially a GMM groups schools into k clusters based off select features, then after training it give you a probability of a school falling into each cluster. this was chosen over linear regression because linear regression gives me a playoff prediction and not a grouping prediction. The ideal results of this clustering is 12 teams (# of playoff teams) in the "elite" cluster and 13-25 in the next cluster.

**Features:**
- SOR
- Efficiency
- Win/Loss Percentage

**Model Configuration:**

| Parameter | Value |
|---|---|
| Model | Gaussian Mixture Model |
| Covariance Type | [Full] |
| Number of Components | [6] |
| Number of Initializations | [10] |

**Model Selection:**

I used Bayesian Information Criterion (BIC) to determine the optimum number of clusters. In most cases, the lowest BIC score would be your best fit choice for number of clusters.

![Bayesian Information Criterion (BIC)](/outputs/figures/BIC_Chart.jpeg)

6 gave us the lowest BIC score, so picking 6 clusters/components would be the best fit for our model. Note that 7 is not much higher then 6, it would most liekly provide similar results, especially near the ends of the cluster.

**Cluster Interpretation:**

Through the training set, I got the average standardized stats each cluster has, to then determine a actual ranking for these clusters, I averaged the 3 stats into a performance rank and this gave showed me which clusters were the "elite" ones. I even checked to see if Georgia and Utah would appear in group one just in case and they did.

### Modeling Analysis

My model was not given playoff status, it being blinded by this was the best way to get fair results. This did raise a concern of if the model was going to deliver a accurate result, but thankfully it did. I crossed referenced cluster 1 with the playoff schools and 10 out of the 12 playoff schools are in the first cluster.

I also compared schools that didnt make the playoffs and belonged in cluster 1, a high ranking school that got sorting into cluster 2, and a school that made the playoffs but was not even ranked. this will be further explained in my findings section.

## Resume Results & Findings

Once I got a rankable resume metric I was able to compare it to the CFPs ranking and the results did surprise me. First looking at the playoff teams only, it seems that the CFP rankings did a pretty good job at selecting and placing the teams.

![Difference From RINT Rank for Playoffs](/outputs/figures/playoff_rint_dumbbell.jpeg)

We can see that the top 4 schools are the same with the top 2 having the same seeding. as well as the biggest change in ranking only being 2. It's interesting how much the CFP committee got frowned apon for their final seeding, but they did a overall good job. keep in mind that my resume is not a full reflection of a teams resume, so a change of 2 or less is not a big deal. Boise State does end up leaving the bracket, in fact they got ranked 26 using RINT Scores, and we will further see how much Boise State felt out of place in the playoffs. Lets take a look at all the ranked teams now

![Difference From RINT Rank for Top25](/outputs/figures/T25_dumbbell.jpeg)

With Boise State being ranked 26, Alabama now enters the playoff rankings and with a pretty big increase. This shows us that Alabama has a much more impressive resume the Boise State did, even more impressive then some other playoff schools, but it did not matter because of the CFPs decision to give an autobid to the strongest G6 team. The model will further explore Alabama and Boise State.

With the resume rankings built from the RINT scores, most the playoffs stay the same. We have the same bye schools and the same round 1 schools with very minimal change. But one school seemed to be undervalued for some, what I'd assume, external reasons. Regardless, the CFP Committee has stuck with their selection process relativly well.

### Model Results & Findings

When I used the model to predict the 2026 CFB schools, I got a very interesting result. Cluster 1 was filled with exactly 12 schools, all being ranked, and coincidentally the playoffs are for only 12 schools. All the other 13 ranked schools fitted into Cluster 2, along with a select amount of unranked schools.

![CFP Ranks in Clusters](/outputs/figures/cluster_vs_rank.jpeg)

With this plot it is clear that the cluster agrees with the ranking given, of course boise state is not shown on this plot but there is a school that got ranked within the playoffs but is in cluster 2. This school turned out to be Texas Tech, which was a very interesting and surprising result. Boise State, despite being unranked, also got placed into cluster 2 with Texas Tech. Since two playoff schools are not in cluster 1, that means two schools had to have taken their spot, these schools turned out to be USC and Alabama. So it becomes safe assumption that cluster 1 includes what the CFP considers a playoff deserving schools since 10/12 of them match, keep in mind this does not mean they should be in the playoffs, GMM groups similarities.

Lets take a quick look at a scatterplot showing the divison of each cluster based on efficiency and SOR

![CFP Ranks in Clusters](/outputs/figures/cluster_scatterplot.jpeg)

There is a clear positive linear correlation between efficiency and SOR, and this shows us that both take a big effect when deciding the most probable cluster.

### Key Findings

When looking at our two results the same thing becomes clear. Alabama was left out of a playoff spot by Boise State. In both findings Boise State was not among the schools that are apart of the playoffs, while Alabama is. We can see that Alabama is grouped together with the likes of Utah and the absolute power house that is Georgia, while also having a significant rank increase. Boise State on the other hand got the most probable group to be 2, this is becuase of their competitive stats, but they were not impressive enough to justify a playoff spot. the CFP got this right, that is most likely why Boise State was not even a ranked team, but this autobid they get for being the strongest G6 champ overrides skill and resume.

## Discussion

My results align fairly well with the CFP selection decisions, they both agreed that Georgia and Utah are ranked 1 and 2 respectfully, and they also agree that they teams that got the bye week deserved it. But the one thing it does not justify is the CFPs decision to include Boise State. I get that they get an auto bid for being the strongest G6 champs, but then again their resume and stats were no where near the likes of Alabama and USC. Both my cluster and resume can agree that Alabama deserved that spot, whether it be over a non-conference champ or Boise State, they deserve it. nonetheless, everything else similarly aligns with the CFPs decision and their historical rankings. Even my models results were closly tied with the final CFP rankings.

## Limitations

Potential considerations:
- Statistical metrics cannot capture every aspect of school performance.
- 2020 cfb season was cut short due to COVID.
- Clustering identifies similarities in features, it does not directly mean playoff or not.
- External factors such as injurys were not taken into account.
- inconsistencies, espcially found in clustering, alone do not establish committee bias.
- CFP spanned from 2014-2025 only with the format changing from 4 teams to 12.
- all stats were assumed to be weighted the same.
- SOR and efficiency come from FPI (a predictive model)
- 2026 was the only season of comparison

## Python Packages and Modules Used

- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Requests
- Dotenv
- os
- sys
- transforms.py

## Repository Structure

```text
cfp-committee-vs-stats/
│
├── data/
│   ├── final/
│   └── processed/
│
├── notebooks/
│
├── outputs/
│   └── figures/
│
├── src/
│
├── requirements.txt
└── README.md
```
## Conclusion

Through this project a lot was revealed. Though it stemmed from the controversy and complaing about what schools made the playoffs and what schools got the bye, this did not seem to be the case. Even though the stats disagree with the committee on Boise State and Alabama, the auto-bid rule gives Boise State a spot and the resume ranks also align with the CFP rankings. Through my research and findings I can safely say that I did not find any clear bias and inconsistencies when it came to the CFP rankings. A schools statistical performance and resume is a major factor when deciding playoff deserving teams, but it is not the only part that can influence a decision.

## Future Improvements

- Reasonably increasing the statistics used to help paint a bigger picture (PPG, Athletes skill level, wins against similar teams, etc)
- Create a formula to use for ranking, which includes weighing certain stats
- Factor in external parameters like conference, weather, game location, and others

## Credits

Database: CollegeFootballData.com

## Author

**Navjot**

**LinkedIn:** www.linkedin.com/in/navjotjanjua
