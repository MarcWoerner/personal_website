---
title: 'Teaching AI to Ski'
description: 'An extended, illustrated version of the original project abstract, providing more insights into the approach, methodology, and results.'
pubDate: '2025-08-03'
tags: ["Python", "YOLOv11", "Computer Vision", "Machine Learning", "Pose Estimation", "Sports Analytics"]
type: 'project'
---

![My image](../../assets/b_thesis/Concept.drawio.png)

Specific body positions within the movement cycle play a crucial role in cross-country skiing technique analysis. The approach presented in this work automatically identifies these key positions, providing an efficient alternative to the manual methods used until now.

<div class="w-[188px] mx-auto">

![My image](../../assets/b_thesis/PoseMan.png)

</div>

To achieve this, a YOLOv11x-pose-based detection model extracts the athletes' keypoints from video footage. These keypoints are then used as input for frame-level classification models (RFC, SVC, GBC, MLP, and LSTM). Both sequence-based and single-frame approaches were developed where the available data allowed, and their performance was systematically compared.

The models successfully learned to recognize and classify the characteristic patterns associated with the defined key positions in the movement cycle. Across the five target poses and the additional "None" class, which covers all remaining frames, the models achieved an average classification accuracy of 70%. The main challenge was the limited dataset, which constrained both model development and their ability to generalize to unseen data.

![My image](../../assets/b_thesis/model_performance.png)

## Takeaways and things I found especially interesting

1) One particularly interesting part was tackling the preprocessing challenges. I enjoyed coming up with a solution to normalize the differently sized bounding boxes, bringing them onto a common scale and making them directly comparable.

![My image](../../assets/b_thesis/KeypointsMapping.jpg)

2) Another challenge was identifying the skier of interest in videos containing multiple individuals or bystanders. I addressed this by analyzing which individual appeared most frequently throughout the video. This simple but effective approach was sufficient to filter out irrelevant individuals and clean the dataset.

![My image](../../assets/b_thesis/ObjectAndKeypointExample.png)

3) Another interesting aspect was understanding how important it is to evaluate model performance before moving on to subsequent steps. In particular, it was crucial to verify that the keypoints were detected accurately and with a high level of confidence before using them for further analysis. 

![My image](../../assets/b_thesis/ConfidencePerKeypoint.pdf)

4) After the classification, we also explored feature importance. It was particularly insightful to see that the models had learned meaningful patterns rather than relying on arbitrary features. The analysis revealed that keypoints with high positional variance, particularly those related to the arms, had the strongest influence on the classification. This makes sense, as arm positions are among the most important distinguishing characteristics of the different poses.

![My image](../../assets/b_thesis/FeatureImportanceComparison.drawio.png)

## Conclusion 

I was able to successfully develop models that classify individual video frames based on their keypoints. The main challenges were the high variability between videos and the limited amount of available training data. Unfortunately, data augmentation alone did not provide a sufficient improvement to make the tool reliable enough for production use. Nevertheless, the results demonstrate that the task is fundamentally solvable with machine learning, provided that sufficient training data is available.

It was a fun but also intense journey, filled with challenges, proud moments, and plenty of opportunities to learn and grow. Looking back, I'm genuinely happy that I chose this project for my bachelor's thesis.