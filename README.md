*Corpus exploration*
This project aims to explore the occurrence of specific entities in large corpus. We shall consider 
Brown corpus, Reuter and NPS_Chat corpora. 

1. We want to track the occurrence of named-entities in the corpus. Use Spacy named-entity recognition package to identify named entities in Brown corpus. Draw a wordCloud representation of the set of named-entities identified by Spacy package. Next, in order to evaluate power-law fitting, write a program that extracts the named entities in the first 5% of 
tokens from the beginning, then in the 10% tokens from the beginning, then 15%, 20%, 25%, …, till 90% (at step of 5%), then plot a graph showing the number of named-entities versus the number of tokens employed. Use log-scale to find out whether Heaps law can be fitted with 
reasonable statistical significance (e.g., 90% confidence bounds). You may inspire from some existing blogs on linear fitting and statistics. E.g., [DS0001] — Linear Regression and Confidence Interval a Hands-On Tutorial | by Iago Henrique | The Startup | Medium.

2. Repeat 1) when considering the size of number named-entities versus vocabulary size for 5%, 10%, 15%, …, 90% of original tokens.

3. We want to comprehend the occurrence of named-entities throughout the corpus. For this purpose, suggest a script that computes, for each named-entity, the distance (in terms of number of tokens) from the current named-entity and the next one. Then suggest a discretization (e.g., 20 bins, by counting the shortest and longest distance), and plot a 
histogram showing the number of named-entities occurring in each bin.

4. Suggest a script that generates a curve that best passes through the various histograms. You may use any package in python that fits a curve to a histogram, available in statistics package or elsewhere, e.g., scipy.optimize.curve_fit`

5. We want to explore the length of the identified named-entities. Suggest a script that calculates the length of each named-entity in terms of number of characters. Provide the average, standard deviation, maximum and minimum value. Then the reasoning of 3-4) to construct a histogram plot on the lengths of named-entities, and then the best curve that fits 
the histogram.

6. Consider the modal verbs, which include, ‘must’, ‘shall’, ‘will’, ‘should’, ‘can’, ‘could’, ‘may’, ‘might’. Modal verbs translate the presence of concepts such as permission, necessity and possibility in the corpus. Write a script that calculates the frequency of each modal verb in the 
corpus. Next, we would like to study the occurrence of modal verbs throughout the corpus. For this purpose, for each occurrence of a modal verb, calculate the distance (in terms of number of tokens) to the next modal verb. Then similarly to 3), suggest a discretization of the 
distance range into bins and provide a histogram plot indicating the number of modal verbs in each bin. Then as in 4), suggest a curve that best fits the histogram.

7. Repeat 1-6) when using Reuter corpus

8. Repeat 1-6) when using NPS_Chat corpus.

9. Take your own initiative and identify one state-of-the-art approach for automatic analysis of corpus behavior that can easily be imitated for the three corpora under consideration and provide some qualitative and quantitative comparison with previous specifications.

10. Identify relevant literature to comment on the findings and discuss the results in relevant theoretical lenses

**Presentation slides: https://prezi.com/view/TEUPszS7O1muHabh0Q9U/?referral_token=wkpN1vlnB3FN **
