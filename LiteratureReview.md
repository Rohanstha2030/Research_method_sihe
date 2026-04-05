Machine Learning Techniques in Intrusion Detection Systems: A Literature Review
Unit: MIT653 – Research Methods
Student: Rohan Shrestha (S20250032)
Trimester 1, 2026

## 1.	Introduction and Background

The constant evolution and growth of digital technology, cloud computing, and the Internet of Things (IoT) has become of particular concern about cybersecurity. Individual and organizations are confronted with many advanced attacks that could have adverse effects, such as malware, phishing, denial-of-service (DoS) attacks and zero-day attacks. Rule-based or signature-based intrusion detection systems (IDS) were proved to be unable to detect the unknown attacks or new types of attacks as they could only identify and analyse already known attacks through their rules or signatures, demonstrating the requirement for intelligent and flexible detection.

Machine learning (ML) can provide potential solutions to improve IDS's performance. ML techniques analyse massive amounts of network data, detect anomalies, classify malicious activities and learn the behaviour of evolving attacks. SVM, Decision Trees, Random Forests, Neural Networks and Deep Learning algorithms are popular ML techniques used for IDS. ML techniques can greatly improve detection rates and speed, and they are particularly useful to detect unknown attacks.

However, ML-based IDS have faced a variety of challenges such as high false alarm rates and requirements for large and high-quality data set as well as difficulties of real-time application. It is vital to find which ML algorithms is the most suitable for IDS and discuss limitations of each technique to improve its performance. 

This literature review study will comprehensively analyse recent research related to ML-based IDS, highlight frequently used ML techniques, key challenges and limitations.


## 2.	Purpose & Aims of the Literature Review
The primary purpose of this literature review is to systematically examine the application and effectiveness of machine learning techniques in intrusion detection systems (IDS) for cybersecurity. Mainly, the objectives of this literature review will centre on the response of two research questions: 
I.	What are the machine learning methods that are often employed in intrusion detection systems? 
II.	What are the major obstacles and constraints of ML-based intrusion detection systems? 

Aims:
•	Determine the most common ML and deep learning algorithms used in IDS in the recent literature. 
•	Test the performance of algorithms on popular benchmark datasets (e.g., NSL-KDD, UNSW-NB15, CICIDS2017). 
•	Determine typical methodological strategies, performance measures, and evaluation models in the industry. 
•	Identify areas of research gaps such as quality of datasets, real time deployment, and explainability. 
•	Generalize the results to give a definite evidence foundation towards future studies of adaptive, scalable, and interpretable ML-based IDS.

## 3.	Literature Review Process
This literature review is based on systematic literature review (SLR) to have a structured and comprehensive analysis of the available research on machine learning techniques in intrusion detection systems (IDS). The systematic approach allows finding the relevant studies, contrast the findings, and synthesize the knowledge to answer the research questions. 

The review began with a thorough literature search on the subject in databases, comprising the Google Scholar, IEEE Xplore, ScienceDirect and Springer databases. Some of the keywords and search terms were machine learning in intrusion detection, ML-based intrusion detection, cybersecurity threats detection using AI, and deep learning intrusion detection, recurrent neural network intrusion detection, zero-day attack detection machine learning. Peer-reviewed journal articles and conference papers (IEEE, ACM, Springer conferences) published in the past 5-10 years were searched to guarantee the inclusion of recent research. 

Articles were filtered according to their relevance to the research topic, interest in ML techniques in IDS, and the quality of the study, including quantitative performance results (accuracy, detection rate, false positive rate, F1-score). Outdated, irrelevant and insufficiently technical studies were avoided. Eight research articles were chosen after screening and analysed in detail. 

The main areas that were considered in each chosen paper were the nature of the machine learning method employed, field of application, performance measures, effectiveness, and challenges. A literature map was then created to compile and visualise these studies based on themes of ML techniques, area of application, effectiveness, challenges, and gaps in research. 

This systematic review procedure will guarantee a clear and replicable methodology and enable the results to represent the existing research trends and give an idea of the commonly used ML methods and the main limitations of ML-based IDS.

Research paper breakdown

Paper 1 — Yin et al. (2017)
Citation: Yin, C., Zhu, Y., Fei, J., & He, X. (2017). A deep learning approach for intrusion detection using recurrent neural networks. IEEE Access, 5, 21954–21961.
Objective: To study the possibility of Recurrent Neural Networks (RNN) outperforming classical ML methods at network intrusion detection, specifically implementing the sequence and temporal patterns.

Method: The authors trained an RNN-based model on NSL-KDD dataset that is popularly used to evaluate IDS. The model was compared to the traditional classifiers (SVM, Decision Trees) with respect to the accuracy and detection rate scores.

Key Findings: RNN model was more accurate than the classical methods, especially in identifying sequential pattern of attack where time is a significant factor. The model showed the benefit of deep learning in temporal dependence of network traffic.

Limitations: The computational cost is high during training. It evaluates single dataset (NSL-KDD), which does not reflect modern attack landscapes. 

Contribution: Determines the usefulness of sequence-based deep learning to IDS and offers a performance benchmark on a standard benchmark of RNN architectures.

Paper 2 — Shone et al. (2018)
Citation: Shone, N., Ngoc, T. N., Phai, V. D., & Shi, Q. (2018). A deep learning approach to network intrusion detection. IEEE Transactions on Emerging Topics in Computational Intelligence, 2(1), 41–50.

Objective: To decrease the use of labelled training data in IDS by creating an unsupervised deep learning model based on stacked autoencoders.

Method: A non-symmetric deep autoencoder (NDAE) was designed and trained on NSL-KDD. This model applies unsupervised feature learning to compress and re-construct network traffic representations, which allows the detection of anomalies without large, labelled data.

Key Findings: The autoencoder model was able to reach competitive accuracy and minimise the reliance on labelled data by a significant margin - a significant practical benefit. The model was effective with familiar attacks.

Limitations: There was reduced detection performance with novel or unseen types of attacks, which means that there is no generalisation with zero-day threats. 

Contribution: Shows that unsupervised deep learning is a promising direction of IDS, which can be used to minimize the labelling overhead without a significant decrease in the detection performance.


Paper 3 — Moustafa & Slay (2015)
Citation: Moustafa, N., & Slay, J. (2015). UNSW-NB15: A comprehensive data set for network intrusion detection systems. Military Communications and Information Systems Conference (MilCIS), 1–6.

Objective: This paper aims to fill the gap on outdated IDS datasets (especially the KDD Cup 99) with a new realistic benchmark, UNSW-NB15, and compare Naive Bayes and Artificial Neural Networks (ANN) to it.

Method: The authors created the UNSW-NB15 dataset on a real network testbed involving current types of attacks. Naïve Bayes and ANN classifiers were not only run on this new dataset, but results were compared against older datasets. 

Key Findings: ML classifiers showed a statistically significant improvement in the performance in the UNSW-NB15 dataset in the detection of modern types of attacks, which serves as evidence to the fact that the recency of a dataset is a critical factor influencing the efficacy of a model. ANNs performed better than Naive Bayes in most metrics.

Limitations: The dataset is more recent than KDD99, but it still contains issues of the class imbalance that can distort the performance of the classifiers. 

Contribution: Relates directly to the research gap in the quality of the dataset; defines the necessity of realistic and modern standards

Paper 4 — Aljawarneh et al. (2018)
Citation: Aljawarneh, S., Aldwairi, M., & Yassein, M. B. (2018). Anomaly-based intrusion detection system through feature selection analysis and building hybrid efficient model. Journal of Computational Science, 25, 152–160.

Objective: To enhance the accuracy of the IDS by integrating the method of choosing features with hybrid ML model involving Random Forest and SVM.

Method: Feature selection was used to down-sample KDD and a personal dataset. A hybrid ensemble model, which is a combination of the Random Forest and the SVM was built and tested with the accuracy of classification, detection rate and false positive rate.

Key Findings: The hybrid model was more accurate than the two algorithms. The feature selection not only shortened the training period but also enhanced generalisation, which proved the importance of preprocessing in ML-based IDS.

Limitations: Greater complexity of the models, Findings might not be applicable to highly dynamic, real world network environments. 

Contribution: The significance of feature engineering and ensemble methods are highlighted, directly answering RQ1 on what methods are useful in improving the performance of IDS.
Paper 5 — Vinayakumar et al. (2019)
Citation: Vinayakumar, R., Soman, K. P., & Poornachandran, P. (2019). Applying deep learning approaches for network intrusion detection. Computer Communications, 132, 1–15.

Objective: The aim of the study is to compare various deep neural network (DNN) architectures in large-scale intrusion detection in a wide range of network environments.

Method: Several DNNs (MLP, CNN, RNN, LSTM) were tested on CICIDS2017, one of the latest and most realistic IDS benchmarks. Models were evaluated in terms of accuracy, precision, recall, and F1-score.

Key Findings: Deep neural networks, in particular, LSTM models demonstrated high accuracy on the CICIDS2017 dataset. The experiment established that the deeper architectures are always better than the shallow classifiers in the complex and multi-class intrusion detection tasks.

Limitations: It needs a lot of labelled training data which is computationally expensive. Untested on real time or resource constrained deployment. 

Contribution: It presents a complete study on deep learning benchmarking on a current dataset (CICIDS2017), which directly addresses RQ1 by comparing various deep learning models.


Paper 6 — Ferrag et al. (2020)
Citation: Ferrag, M. A., Maglaras, L., Moschoyiannis, S., & Janicke, H. (2020). Deep learning for cyber security intrusion detection: Approaches, datasets, and comparative study. Journal of Information Security and Applications, 50, 102419.

Objective: To compare systematically deep learning (CNN, RNN, autoencoders, GAN) methods to detect intrusion in IoT and analyse the appropriateness of existing data sets.

Method: A comparative survey was used to evaluate deep learning models on various datasets that are IoT-specific. The research classified models by the type of architecture and evaluated their effectiveness in relation to the IoT attack scenarios. 

Key Findings: CNN and RNN models proved to be very effective in the detection of IoT intrusion. The research found that several current IDS datasets lack representation of the IoT specific traffic, which restricts the transferability of the model. 

Limitations: Deep learning systems are computationally expensive, which is incompatible with the resource budget of IoT edge components.

Contribution: Essential in the context of knowledge of ML-based IDS in the IoT setting, answering both the RQ1 (what techniques are effective) and the RQ2 (what are the limitations of the IoT deployment and the insufficiency of the dataset).
Paper 7 — Ahmad et al. (2021)
Citation: Ahmad, Z., Shahid Khan, A., Wai Shiang, C., Abdullah, J., & Ahmad, F. (2021). Network intrusion detection system: A systematic study of machine learning and deep learning approaches. Transactions on Emerging Telecommunications Technologies, 32(1), e4150.

Objective: To carry out an extensive systematic search comparing performance of both traditional and deep learning methods of network intrusion detection on various datasets. 

Method: The systematic review methodology was used; the authors summarized and contrasted the findings of a wide range of available studies, classifying them by ML methodology, data, and performance indicators. 

Key Findings: Deep learning was always superior to traditional ML at complex, multi-class IDS tasks. Nevertheless, conventional ML algorithms (SVM, Random Forest) are still competitive in the case of limited data. The survey also found a serious gap of real-time validation studies. 

Limitations: Since it is a survey, it is dependent on other authors reported results without any independent study; comparisons can be distorted by methodological inconsistencies among the compared studies. 

Contribution: The most topically appropriate survey paper to this review; offers general evidence base to both research questions and indicates the gap in real-time, production-ready IDS validation.


Paper 8 — Buczak & Guven (2016)
Citation: Buczak, A. L., & Guven, E. (2016). A survey of data mining and machine learning methods for cyber security intrusion detection. IEEE Communications Surveys & Tutorials, 18(2), 1153–1176.

Objective: The given objective is to survey the scope of data mining and ML techniques used in cybersecurity and intrusion detection and give a taxonomy and a comparative analysis. 

Method: Literature survey up until 2015 (systematic); divided the approaches to ML into supervised, unsupervised, and semi-supervised. The categories were applicable to various contexts of IDS. 

Key Findings: The most common supervised methods were SVM and Decision Trees. It was found that feature engineering was an important aspect of model performance. The survey established that ML is a significant improvement of IDS performance in comparison with rule-based system in all categories examined. 

Limitations: Published in 2016; will not discuss the fast developments in deep learning that happened since. As a practical impediment, feature engineering requirements were mentioned. 

Contribution: Landmark survey that puts the whole field into context; can be used to define the status quo of ML-based IDS prior to the deep learning age and has historical context.

Paper 9 — Mirsky et al. (2018)
Citation: Mirsky, Y., Doitshman, T., Elovici, Y., & Shabtai, A. (2018). Kitsune: An ensemble of autoencoders for online network intrusion detection. Proceedings of the Network and Distributed System Security Symposium (NDSS).

Objective: This paper will create a lightweight, online (real-time) IDS based on an ensemble of autoencoders that does not need labelled training data and can be implemented on a resource constrained network device. 

Method: Kitsune architecture is based on a small set of autoencoders, each of which has a set of network features to which it is responsible. It acquires normal traffic profiles automatically and marks the anomalies as intrusions. Evaluated on different real attacks like network scanning, fuzzing and botnet attacks.

Key Findings: Kitsune has been shown to be highly detective with a very minimal computational footprint that qualifies it to be one of the limited numbers of ML-based IDS that can be demonstrated in real-time and with resource-constrained settings. The lack of supervision does not require labelled attack data during training. 

Limitations: The performance is reduced with more advanced attacks that will gradually merge with normal traffic; the fixed feature extraction window can fail to detect slow-speed attacks. 

Contribution: Fills the critical research gap of real time lightweight ML-based IDS. Of particular interest to IoT and edge deployment settings that were posed in RQ2.


Paper 10 — Ring et al. (2019)
Citation: Ring, M., Wunderlich, S., Scheuring, D., Landes, D., & Hotho, A. (2019). A survey of network-based intrusion detection data sets. Computers & Security, 86, 147–167.

Objective: To survey and critically analyse publicly available network-based IDS datasets, to determine their applicability in training and benchmarking ML models. 

Method: The systematic survey of 34 publicly available IDS datasets. There were criteria to evaluate datasets such as traffic realism, attack diversity, dataset size, availability, and labelling quality. 
Key Findings: The most popular datasets (KDD Cup 99, NSL-KDD) are very unrealistic. There are few datasets (CICIDS2017, UNSW-NB15) that represent recent network traffic and attacks. Direct and quantitative choices of data set have direct and quantitative impact on model performance reported.

Limitations: The survey is not a propositional one to a new dataset; it is descriptive, but not prescriptive. The information is not uniformly good throughout the field.

Contribution: Critical background to the fact that reported ML model performance in IDS studies frequently cannot be transferred to real-world settings, directly answers the quality gap in the dataset in RQ2.

 
Spreadsheet link:
https://docs.google.com/spreadsheets/d/1pKwQyA5HeJsB7RydhomVko6Hob3BHzmpR6F-nYFlgSQ/edit?usp=sharing


7. References
1.	Yin, C., Zhu, Y., Fei, J., & He, X. (2017). A deep learning approach for intrusion detection using recurrent neural networks. IEEE Access, 5, 21954–21961. https://doi.org/10.1109/ACCESS.2017.2762418
2.	Shone, N., Ngoc, T. N., Phai, V. D., & Shi, Q. (2018). A deep learning approach to network intrusion detection. IEEE Transactions on Emerging Topics in Computational Intelligence, 2(1), 41–50. https://doi.org/10.1109/TETCI.2017.2772792
3.	Moustafa, N., & Slay, J. (2015). UNSW-NB15: A comprehensive data set for network intrusion detection systems. Military Communications and Information Systems Conference (MilCIS), 1–6. https://doi.org/10.1109/MilCIS.2015.7348942
4.	Aljawarneh, S., Aldwairi, M., & Yassein, M. B. (2018). Anomaly-based intrusion detection system through feature selection analysis and building hybrid efficient model. Journal of Computational Science, 25, 152–160. https://doi.org/10.1016/j.jocs.2017.03.006
5.	Vinayakumar, R., Soman, K. P., & Poornachandran, P. (2019). Applying deep learning approaches for network intrusion detection. Computer Communications, 132, 1–15. https://doi.org/10.1016/j.comcom.2018.09.001
6.	Ferrag, M. A., Maglaras, L., Moschoyiannis, S., & Janicke, H. (2020). Deep learning for cyber security intrusion detection: Approaches, datasets, and comparative study. Journal of Information Security and Applications, 50, 102419. https://doi.org/10.1016/j.jisa.2019.102419
7.	Ahmad, Z., Shahid Khan, A., Wai Shiang, C., Abdullah, J., & Ahmad, F. (2021). Network intrusion detection system: A systematic study of machine learning and deep learning approaches. Transactions on Emerging Telecommunications Technologies, 32(1), e4150. https://doi.org/10.1002/ett.4150
8.	Buczak, A. L., & Guven, E. (2016). A survey of data mining and machine learning methods for cyber security intrusion detection. IEEE Communications Surveys & Tutorials, 18(2), 1153–1176. https://doi.org/10.1109/COMST.2015.2494502
9.	Mirsky, Y., Doitshman, T., Elovici, Y., & Shabtai, A. (2018). Kitsune: An ensemble of autoencoders for online network intrusion detection. Proceedings of the Network and Distributed System Security Symposium (NDSS). https://doi.org/10.14722/ndss.2018.23204
10.	Ring, M., Wunderlich, S., Scheuring, D., Landes, D., & Hotho, A. (2019). A survey of network-based intrusion detection data sets. Computers & Security, 86, 147–167. https://doi.org/10.1016/j.cose.2019.06.005




