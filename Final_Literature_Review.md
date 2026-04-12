
## 1.	Abstract

The number of cyber-security attacks has been increased due to the rapid increase in number and volume of the digital technologies and the internet-based systems. In such context, effective detection of these attacks has posed to be major threat to the organizations and individuals. Hence, intrusion detection systems (IDS) have been adopted to monitor network and detect attacks. Conventional intrusion detection systems used by signatures and rules were only effective against known attacks, failing to detect newly emerged and complex attacks such as zero-day attacks (Guven, 2016). As an alternative for detecting known and unknown cyber-attacks, ML has evolved as a potential technique to enhance the efficiency of intrusion detection systems.
This research aims at reviewing the recent literature about the efficiency of the machine learning techniques in intrusion detection systems through systematic literature review approach. A total of eight relevant research papers has been collected in between 5-10 years using systematic search criteria in databases like Google Scholar, IEEE Xplore, ScienceDirect and Springer. From the collected 8 research papers, types of ML techniques applied and its area of applications, their results and limitations were derived.
This research has proved that ML techniques including Support Vector Machines, Decision Trees and Neural Networks improve the intrusion detection system by increasing its speed, accuracy and adoptability and ability to analyse large data volume (Ahmad, 2021) (Yin, 2017). By detecting unseen patterns of normal activities, it has been established that ML techniques can find known and unknown cyber-attacks. However, there are certain limitations in the performance of these techniques which includes false positive rates, need of high-quality data, detect evolving cyber-attack difficult (Ring, 2019) (Shone, 2018).
Thus, it can be concluded that through the application of machine learning algorithms, intrusion detection systems can be improved, nevertheless further research is required to eliminate these issues for efficient working in real world environment.




Table of Contents
1.	Abstract	1
2.	Introduction and Background	3
3.	Purpose & Aims of the Literature Review	3
4.	Literature Review Process	3
5.	Main Body of the Report	3
a.	Literature Map	3
b.	Machine Learning in Intrusion Detection System	3
c.	Machine Learning Techniques Used	3
d.	Applications of ML-based IDS	3
e.	Effectiveness of ML Techniques	3
f.	Challenges and Limitations	3
g.	Research Gaps	3
6.	Conclusions	3
7.	References	3


## 2.	Introduction and Background
The constant evolution and growth of digital technology, cloud computing, and the Internet of Things (IoT) has become of particular concern about cybersecurity. Individual and organizations are confronted with many advanced attacks that could have adverse effects, such as malware, phishing, denial-of-service (DoS) attacks and zero-day attacks. Rule-based or signature-based intrusion detection systems (IDS) were proved to be unable to detect the unknown attacks or new types of attacks as they could only identify and analyse already known attacks through their rules or signatures, demonstrating the requirement for intelligent and flexible detection (Guven, 2016).

Machine learning (ML) can provide potential solutions to improve IDS's performance. ML techniques analyse massive amounts of network data, detect anomalies, classify malicious activities and learn the behaviour of evolving attacks (Ahmad, 2021). SVM, Decision Trees, Random Forests, Neural Networks and Deep Learning algorithms are popular ML techniques used for IDS (Aljawarneh, 2018) (Vinayakumar, 2019). ML techniques can greatly improve detection rates and speed, and they are particularly useful to detect unknown attacks (Yin, 2017).

However, ML-based IDS have faced a variety of challenges such as high false alarm rates and requirements for large and high-quality data set as well as difficulties of real-time application (Ferrag, 2020) (Ring, 2019). It is vital to find which ML algorithms is the most suitable for IDS and discuss limitations of each technique to improve its performance. 

This literature review study will comprehensively analyse recent research related to ML-based IDS, highlight frequently used ML techniques, key challenges and limitations.

## 3.	Purpose & Aims of the Literature Review
The primary purpose of this literature review is to systematically examine the application and effectiveness of machine learning techniques in intrusion detection systems (IDS) for cybersecurity. Mainly, the objectives of this literature review will centre on the response of two research questions: 
I.	What are the machine learning methods that are often employed in intrusion detection systems? 
II.	What are the major obstacles and constraints of ML-based intrusion detection systems? 

Aims:
•	Determine the most common ML and deep learning algorithms used in IDS in the recent literature. 
•	Test the performance of algorithms on popular benchmark datasets (e.g., NSL-KDD, UNSW-NB15, CICIDS2017). 
•	Determine typical methodological strategies, performance measures, and evaluation models in the industry. 
•	Identify areas of research gaps such as quality of datasets, real time deployment, and explainability. 
•	Generalize the results to give a definite evidence foundation towards future studies of adaptive, scalable, and interpretable ML-based IDS.


## 4.	Literature Review Process
This literature review is based on systematic literature review (SLR) to have a structured and comprehensive analysis of the available research on machine learning techniques in intrusion detection systems (IDS). The systematic approach allows finding the relevant studies, contrast the findings, and synthesize the knowledge to answer the research questions. 
The review began with a thorough literature search on the subject in databases, comprising the Google Scholar, IEEE Xplore, ScienceDirect and Springer databases. Some of the keywords and search terms were machine learning in intrusion detection, ML-based intrusion detection, cybersecurity threats detection using AI, and deep learning intrusion detection, recurrent neural network intrusion detection, zero-day attack detection machine learning. Peer-reviewed journal articles and conference papers (IEEE, ACM, Springer conferences) published in the past 5-10 years were searched to guarantee the inclusion of recent research. 
Articles were filtered according to their relevance to the research topic, interest in ML techniques in IDS, and the quality of the study, including quantitative performance results (accuracy, detection rate, false positive rate, F1-score). Outdated, irrelevant and insufficiently technical studies were avoided. Eight research articles were chosen after screening and analysed in detail. 
The main areas that were considered in each chosen paper were the nature of the machine learning method employed, field of application, performance measures, effectiveness, and challenges. A literature map was then created to compile and visualise these studies based on themes of ML techniques, area of application, effectiveness, challenges, and gaps in research. 
This systematic review procedure will guarantee a clear and replicable methodology and enable the results to represent the existing research trends and give an idea of the commonly used ML methods and the main limitations of ML-based IDS.

## 5.	Main Body of the Report
#### a.	Literature Map

 
Spreadsheet link:
https://docs.google.com/spreadsheets/d/1pKwQyA5HeJsB7RydhomVko6Hob3BHzmpR6F-nYFlgSQ/edit?usp=sharing


#### b.	Machine Learning in Intrusion Detection System
Machine learning (ML) has become an important approach in improving intrusion detection systems (IDS) for cybersecurity. The classic IDS are based on pre-defined rules and known attack signatures and thus they are not useful in dealing with new and emerging cyber threats (Guven, 2016). On the contrary, ML-based IDS can learn through data and derive patterns of normal behaviour and abnormal behaviour so that they can detect known and unknown attacks (Ahmad, 2021). 

Recent research indicates that ML techniques are being extensively applied to handle network traffic data of large volumes and automatically label activities as either normal or malicious (Vinayakumar, 2019). These systems improve accuracy during detection and reduction of man-hands-on approach. In addition, the ML-based IDS can adapt to emerging attacks in real-time and this implies that it can be applied in dynamic and complex systems such as cloud computing and IoT networks (Ferrag, 2020).

Overall, machine learning improves IDS by rendering them smarter, more adaptive, and able to face current cybersecurity issues (Ahmad, 2021) (Guven, 2016).
#### c.	Machine Learning Techniques Used
Intrusion detection systems employ various machine learning methods, each of which has its advantages. Widely adopted methods are Support Vector Machines (SVM), Decision trees, Random Forests and Neural Networks (Aljawarneh, 2018). The techniques can be used to categorize network traffic and identify malicious actions. 
Recent studies have also used deep learning methods, including Recurrent Neural Networks (RNN) and Convolutional Neural Networks (CNN) (Yin, 2017) (Ferrag, 2020). These techniques can identify complicated trends and associations in data, hence, appropriate in identifying sophisticated cyber-attacks. Algorithms that combine several algorithms are also becoming popular as ensemble learning techniques are more effective to detect and fewer false positives (Aljawarneh, 2018). 
Nonetheless, the selection of the technique is based on the size of the set of data, the computing resources, and the nature of cyber threats under analysis (Ahmad, 2021).
#### d.	Applications of ML-based IDS
Intrusion detection systems based on ML are used in different fields of cybersecurity. Among the key uses is the use in network security whereby IDS is used to observe network traffic and detect malicious actions to prevent attacks (Guven, 2016). Cloud computing environments also rely on these systems to secure sensitive data and maintain a secure communication. 
Moreover, ML-based IDS are also popular in Internet of Things (IoT) systems where millions of connected devices pose new security risks (Ferrag, 2020). Machine learning can be used to identify abnormal behaviour within the IoT devices and thwart possible attacks. It has been used in other applications such as securing financial systems, healthcare data and essential infrastructure (Mirsky, 2018). 
These applications explain why ML-based IDS is relevant to the security of modern digital systems.
#### e.	Effectiveness of ML Techniques
Intrusion detection systems have gained a lot of effectiveness thanks to machine learning techniques. Research indicates that ML-based IDS perform better in identifying cyber threats than the conventional techniques (Ahmad, 2021) (Guven, 2016). Random Forests and Neural Networks techniques present a good classification performance, and deep learning models can spot complicated and hitherto unknown attacks (Vinayakumar, 2019). 
The other benefit of ML techniques is their capability to process large amounts of data in quick and efficient manner. This enables the IDS to conduct real time detection and react to threats more promptly. The ensemble methods also improve the performance as it involves the combination of more than one model to minimize errors and increase the reliability (Aljawarneh, 2018). Unsupervised techniques like stacked autoencoders have been shown to be as accurate as supervised methods with a much lower requirement of labelled training data (Shone, 2018).
However, even though the ML methods can increase the detection rates, they need good training data as well as good tuning to work (Ring, 2019).
#### f.	Challenges and Limitations
Despite their benefits, the ML-based intrusion detection systems have several challenges. The first problem is that the false positive rate is high and normal activities are mistakenly being considered as attacks. This may minimize trust of the system and add the burden to security analysts (Ahmad, 2021) (Aljawarneh, 2018). 
The other problem is the reliance on quality and balanced datasets. Most studies are based on old data like KDD Cup 99, which might not be applicable in the real world (Moustafa, 2016) (Ring, 2019). Moreover, it is common to have large-scale data and computational requirements of ML models, making them challenging to execute in real-time settings (Ferrag, 2020) (Mirsky, 2018). 
The detection of the zero-day attacks is still a major weakness since they are new and lack patterns (Shone, 2018). Also, complicated algorithms like deep learning may be hard to understand which lower the levels of transparency and trust in decision-making (Ahmad, 2021).
#### g.	Research Gaps
The literature review depicts that there are a few gaps in the existing studies on ML-based intrusion detection systems. First, most of the studies are based on outdated or constrained datasets, which impact on the generalisability of findings (Ring, 2019) (Moustafa, 2016). More realistic and updated datasets should be provided in accordance with the current cyber threats. 
Second, most ML methods have high accuracy but not much emphasis is laid on minimizing false positives and enhancing practical application (Aljawarneh, 2018). Further studies are required to come up with effective models that are both accurate and practical. 
Finally, there is a lack of research on lightweight and scalable ML models that can be implemented in resource-constrained environments such as IoT devices. It should be considered that future research should be done to create adaptive, efficient, and interpretable models that can increase the effectiveness of intrusion detection systems (Ferrag, 2020) (Mirsky, 2018).
## 6.	Conclusions
This literature review has discussed the purpose and efficacy of machine learning (ML) methods in intrusion detection systems (IDS) to prevent cybersecurity. The review was aimed at determining the most popular ML methods and examining the major challenges and limitations of ML-based IDS. Determining by the chosen works, it can be said that machine learning has enhanced the efficiency of intrusion detection systems when largely compared to the rule-based methods (Ahmad, 2021) (Guven, 2016). 
The results indicate that support vector machines, decision trees, random forests, and Neural Network are common methods of identifying cyber threats (Aljawarneh, 2018) (Guven, 2016). Moreover, deep learning techniques have also shown high-detection rates of complex and never-before-seen attacks (Yin, 2017) (Ferrag, 2020) (Shone, 2018). These methods allow IDS to process large amounts of data, identify abnormalities, and respond to threats more effectively, which is why they are very effective in the contemporary and dynamic cybersecurity settings (Vinayakumar, 2019). 
Nonetheless, the review also revealed that there are several critical challenges. The limitations of the effectiveness of ML-based IDS are high false positive rates, using high-quality datasets, and challenges in identifying zero-day attacks (Mirsky, 2018) (Ring, 2019). Moreover, the problems with computational complexity and real-time deployment are also a serious impediment to practice (Ferrag, 2020). 
In conclusion, machine learning methods can be a potent solution to improving intrusion detection systems, but more studies are required to overcome the current limitations. The future work should be aimed at a better dataset quality, minimizing a false positive, and creating scalable and efficient models (Ahmad, 2021) (Ring, 2019). The solution of these challenges will aid in the development of more reliable and efficient IDS to use in the context of real-life cybersecurity.


## 7.	References
Ahmad, S. K. (2021). Network intrusion detection system: A systematic study of machine learning and deep learning approaches. Retrieved from https://doi.org/10.1002/ett.4150
Aljawarneh, S. A. (2018). Anomaly-based intrusion detection system through feature selection analysis and building hybrid efficient model. Journal of Computational Science, 25, 152–160. . Retrieved from Aljawarneh, S., Aldwairi, M., & Yassein, M. B. (2018). Anomaly-based intrusion detection system through feahttps://doi.org/10.1016/j.jocs.2017.03.0
Ferrag, M. A. (2020). Deep learning for cyber security intrusion detection: Approaches, datasets, and comparative study. Journal of Information Security and Applications, 50, 102419. Retrieved from https://doi.org/10.1016/
Guven, B. &. (2016). A survey of data mining and machine learning methodsfor cyber security intrusion detection. Retrieved from IEEE Communications Survey & Tutorials: https://ieeexplore.ieee.org/document/7307098
Mirsky, Y. D. (2018). Kitsune: An ensemble of autoencoders for online network intrusion detection. Proceedings of the Network and Distributed System Security Symposium (NDSS). . Retrieved from https://doi.org/10.14722/ndss.2018.2320
Moustafa, N. &. (2016). UNSW-NB15: A comprehensive data set for network intrusion detection systems. Military Communications and Information Systems Conference (MilCIS), 1–6. Retrieved from https://doi.org/10.1109/MilCIS.2015.7348942
Ring, M. W. (2019). A survey of network-based intrusion detection data sets. Computers & Security, 86, 147–167. Retrieved from https://doi.org/10.1016/j.cose.2019.06.005
Shone, N. N. (2018). A deep learning approach to network intrusion detection. IEEE Transactions on Emerging Topics in Computational Intelligence . Retrieved from https://doi.org/10.1109/TETCI.2017.2772792
Vinayakumar, R. S. (2019). Applying deep learning approaches for network intrusion detection. Computer Communications. Retrieved from https://doi.org/10.1016/j.comcom.2018.09.001
Yin, C. Z. (2017). A deep learning approach for intrusion detection using recurrent neural networks. Retrieved from https://doi.org/10.1109/ACCESS.2017.2762418


