# MSCS 634 – Advanced Big Data and Data Mining

## Project Deliverable 3: Classification, Clustering, and Association Rule Mining

## Project Overview

This project is the third deliverable for **MSCS 634: Advanced Big Data and Data Mining**. The purpose of this phase is to apply classification, clustering, and association rule mining techniques to the Gym Members Exercise Dataset.

The analysis focuses on three major objectives:

- Build and evaluate classification models for predicting workout type.
- Use clustering to identify groups of gym members with similar exercise and fitness characteristics.
- Apply association rule mining to discover relationships among workout habits, experience levels, and fitness-related characteristics.

Hyperparameter tuning and multiple evaluation metrics and visualizations were also used to evaluate model performance and interpret the discovered patterns.

---

## Dataset

The project uses the **Gym Members Exercise Dataset**, containing 973 gym-member records and 15 variables. The dataset includes demographic, physiological, body-composition, and workout-related characteristics such as age, gender, weight, height, heart rate, session duration, calories burned, workout type, body-fat percentage, water intake, workout frequency, experience level, and BMI.

For classification, `Workout_Type` was selected as the target variable. It contains four relatively balanced categories:

- Strength
- Cardio
- Yoga
- HIIT

---

## Methods Used

The following data-mining techniques were implemented:

### Classification
- Decision Tree Classifier
- k-Nearest Neighbors (k-NN)
- GridSearchCV for Decision Tree hyperparameter tuning
- Accuracy and weighted F1-score
- Confusion matrices
- Multiclass ROC curves and AUC

### Clustering
- K-Means Clustering
- Elbow Method
- Silhouette Score
- Principal Component Analysis (PCA) for visualization
- Cluster profile analysis

### Association Rule Mining
- Apriori algorithm
- Frequent itemset mining
- Support, confidence, and lift
- Association-rule filtering and visualization

---

## Key Insights

### Classification Findings

The classification models showed that predicting workout type from the available demographic, physiological, and exercise-related variables was difficult.

The baseline Decision Tree achieved approximately **26.15% accuracy** and a **weighted F1-score of 0.2597**, while k-NN produced slightly weaker results. The Decision Tree therefore performed better of the evaluated classifiers, but its performance remained close to the expected chance level for a four-class classification problem.

Hyperparameter tuning was performed on the Decision Tree using GridSearchCV. The best parameters were:

- `criterion = gini`
- `max_depth = None`
- `min_samples_leaf = 2`
- `min_samples_split = 5`

The best cross-validation weighted F1-score was approximately **0.2646**. However, the tuned model did not improve performance on the held-out test data, achieving approximately **21.03% accuracy** and a weighted F1-score of **0.2125**.

The confusion matrices and ROC curves also demonstrated considerable overlap among Cardio, HIIT, Strength, and Yoga. Overall, the results suggest that the available features are not sufficient to reliably distinguish a gym member's workout type.

### Clustering Findings

K-Means clustering was used to identify naturally occurring groups of gym members. The Elbow Method and Silhouette Score were evaluated for different values of `k`, and **k = 2** produced the highest silhouette score of approximately **0.231**.

The final model identified two broad member profiles:

- **Cluster 0:** 198 members who generally had greater experience, higher workout frequency, longer workout sessions, greater calorie expenditure, higher water intake, and lower body-fat percentages.
- **Cluster 1:** 775 members who generally had lower experience levels, lower workout frequency, shorter sessions, lower calorie expenditure, and higher body-fat percentages.

The PCA visualization provided a two-dimensional representation of the clusters, with the first two principal components explaining approximately **48.16% of the total variance**.

Although the clusters showed meaningful differences in exercise behavior and body composition, the relatively low silhouette score indicates considerable overlap. Therefore, the clusters are best interpreted as broad gym-member profiles rather than completely distinct populations.

### Association Rule Mining Findings

The Apriori algorithm identified several strong associations among workout frequency, experience level, session duration, calorie expenditure, and body composition.

Some of the most meaningful rules included:

- **High Workout Frequency → Advanced Experience**  
  Confidence = 1.00, Lift ≈ 5.09

- **Advanced Experience → Long Workout Session**  
  Confidence = 1.00, Lift ≈ 3.08

- **Advanced Experience → Low Body Fat**  
  Confidence = 1.00, Lift ≈ 2.99

- **Advanced Experience → High Calories Burned**  
  Confidence ≈ 0.92, Lift ≈ 2.75

- **Low Calories Burned → Short Workout Session**  
  Confidence ≈ 0.83, Lift ≈ 2.47

- **Long Workout Session → High Calories Burned**  
  Confidence ≈ 0.76, Lift ≈ 2.27

These patterns indicate that advanced and high-frequency gym members tend to be associated with longer workout sessions, greater calorie expenditure, and lower body-fat levels. Shorter workout sessions were also strongly associated with lower calorie expenditure.

Association rules represent patterns of co-occurrence and should not be interpreted as evidence of causal relationships.

---

## Overall Insights

An important finding from this deliverable is the contrast between the supervised and unsupervised analyses.

The classification models were unable to reliably predict whether a member performed Cardio, HIIT, Strength, or Yoga. However, clustering and association rule mining revealed stronger patterns involving **experience level, workout frequency, session duration, calorie expenditure, and body composition**.

The results therefore suggest that exercise behavior and experience provide more meaningful structure within this dataset than workout type itself. In particular, more experienced and frequent exercisers tended to train for longer periods, expend more calories, and have lower body-fat percentages.

These findings also demonstrate how different data-mining techniques can reveal different aspects of the same dataset: classification evaluates predictive boundaries, clustering identifies member profiles, and association rule mining identifies characteristics that frequently occur together.

## Practical Relevance and Real-World Applications

The findings from this analysis have several potential applications for gyms, fitness professionals, and organizations that use exercise data to understand member behavior.

### Personalized Member Segmentation

The clustering results identified two broad member profiles based primarily on experience level, workout frequency, session duration, calorie expenditure, water intake, and body-fat percentage. Gyms could use similar segmentation techniques to better understand their members and design programs for different activity and experience levels.

For example, less experienced and less frequent members could be offered beginner-oriented programs and gradual progression plans, while more experienced and frequent members could receive more advanced training options.

### Member Engagement and Retention

Workout frequency and experience level were strongly associated in the association rule analysis. In a real-world gym environment, workout frequency could therefore be considered alongside other information when evaluating member engagement. Members with lower attendance or workout frequency could be offered additional guidance, structured programs, or support designed to encourage consistent participation.

### Workout Planning and Energy Expenditure

Association rule mining showed a strong relationship between workout duration and calorie expenditure. Longer workout sessions were associated with higher calorie expenditure, while shorter sessions were associated with lower calorie expenditure.

Fitness professionals could use these patterns as descriptive information when discussing workout duration and energy expenditure with clients. However, these relationships should not be interpreted as causal or used as individualized health recommendations without considering additional factors.

### Improving Personalized Fitness Recommendations

The poor classification performance provides a useful practical finding. Workout type could not be reliably predicted from the available demographic, physiological, and exercise-related variables. This suggests that workout preferences may depend on information not represented in the dataset.

A real-world recommendation system would likely benefit from additional features such as personal fitness goals, exercise preferences, injury history, available equipment, motivation, and training environment rather than relying only on physiological measurements.

### Data-Driven Gym Management

Overall, the results demonstrate how data-mining techniques can support different aspects of gym management. Classification can test whether member characteristics are useful for predicting particular behaviors, clustering can identify broad member segments, and association rule mining can reveal characteristics that frequently occur together.

These techniques could help fitness organizations better understand their membership population, develop targeted programs, allocate training resources, and design more personalized member experiences. The findings from this dataset should be treated as exploratory patterns rather than causal conclusions or universally applicable fitness recommendations.

## Challenges Encountered and Solutions

Several challenges were encountered while developing the classification, clustering, and association rule mining components of this project.

### Low Classification Performance

One of the main challenges was the relatively poor performance of the classification models. Both the Decision Tree and k-NN models achieved accuracy and weighted F1-scores close to the expected chance level for a four-class problem.

To investigate whether the Decision Tree could be improved, hyperparameter tuning was performed using GridSearchCV with multiple values for the splitting criterion, maximum depth, minimum samples required for splitting, and minimum samples per leaf. However, the tuned model did not improve test performance. Rather than treating this as a modeling failure, the result was interpreted as evidence that the available features do not provide enough information to reliably distinguish among the four workout types.

### Selecting the Number of Clusters

K-Means requires the number of clusters to be specified before training. Choosing this value without evaluation could produce arbitrary or poorly separated groups.

To address this challenge, both the Elbow Method and Silhouette Score were evaluated across multiple values of `k`. A two-cluster solution was selected based on the evaluation results. The final silhouette score of approximately 0.231 also indicated that the clusters had considerable overlap, so the resulting groups were interpreted as broad member profiles rather than completely distinct populations.

### Visualizing High-Dimensional Clusters

The clustering analysis used multiple numerical characteristics, making it difficult to directly visualize the resulting clusters in their original multidimensional feature space.

Principal Component Analysis (PCA) was used to reduce the standardized clustering features to two dimensions for visualization. The first two principal components explained approximately 48.16% of the total variance. Because this represents less than half of the total information, the PCA plot was treated as a simplified visualization rather than complete evidence of cluster separation. A standardized cluster-profile visualization was also used to better explain the characteristics distinguishing the two groups.

### Preparing Data for Association Rule Mining

The dataset primarily contains continuous numerical variables, while the Apriori algorithm requires transaction-style categorical or binary data.

To address this issue, selected continuous variables such as calories burned, session duration, body-fat percentage, water intake, BMI, and workout frequency were converted into interpretable categories. The resulting categorical variables were then one-hot encoded into Boolean transaction data before applying Apriori.

### Redundant Association Rules

The initial association rule mining results contained many highly similar rules. Several of the highest-lift rules represented variations of the same relationships, which made the results difficult to interpret and could create the impression that more distinct patterns had been discovered than was actually the case.

To reduce redundancy, the rules were filtered to focus on simple one-item antecedents and consequents. A smaller set of representative rules was then selected for visualization and interpretation. This made the final results clearer and highlighted distinct relationships involving workout frequency, experience level, session duration, calorie expenditure, and body composition.

### Avoiding Overinterpretation

Some association rules had very high confidence and lift values, including rules with 100% confidence. A challenge was ensuring that these strong statistical associations were not incorrectly interpreted as causal relationships.

The findings were therefore described as patterns specific to the dataset. The analysis does not assume that characteristics such as longer workout sessions or greater workout frequency directly cause lower body fat, higher experience levels, or other fitness outcomes.

## Conclusion

This deliverable applied classification, clustering, and association rule mining techniques to explore patterns within the Gym Members Exercise Dataset. The classification results showed that workout type was difficult to predict using the available features, even after hyperparameter tuning. In contrast, K-Means clustering revealed two broad member profiles differentiated primarily by exercise experience, workout frequency, session duration, calorie expenditure, water intake, and body-fat percentage.

Association rule mining further supported these findings by identifying strong relationships among workout frequency, experience level, session duration, calorie expenditure, and body composition. Together, the results demonstrate that the dataset contains more meaningful patterns in exercise behavior and member characteristics than in the prediction of specific workout types.

Overall, this deliverable demonstrates the value of using multiple data-mining approaches on the same dataset. Classification, clustering, and association rule mining each provided a different perspective on the data and helped identify both the strengths and limitations of the available features. The findings could support exploratory member segmentation and fitness-program planning, while future analysis could incorporate additional behavioral and preference-related variables to improve predictive performance and practical applicability.
