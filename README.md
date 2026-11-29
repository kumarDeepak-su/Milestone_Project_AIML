# Applied AI and machine learning projects

Projects I completed during my online AI/ML program with The University of Texas at Austin (2022–2023), from statistics and classical machine learning to computer vision, natural language processing and a capstone on pneumonia detection in chest X-rays. Each project is a Jupyter notebook with its analysis, models and conclusions.

| Project | Notebook | What it covers | Methods |
|---|---|---|---|
| Applied statistics | [Milestone_Project.ipynb](Aapplied_Stats_PROJECT/Milestone_Project.ipynb) | Probability from a contingency table; binomial and Poisson problems; exploratory analysis of basketball-team records; funding and survival of start-ups | Probability distributions, z-test for means, two-proportion z-test |
| Supervised learning | [Supervised_Learning.ipynb](Supervissed_Learning_PROJECT/Supervised_Learning.ipynb) | (A) Classify patients' condition (normal, type H, type S) from test results; (B) predict which bank customers will convert in a loan campaign | Logistic regression, k-NN, naive Bayes, SVM |
| Ensemble techniques | [Ensemble_Technique.ipynb](Ensemble_Technique_Project/Ensemble_Technique.ipynb) | (A) Telecom customer churn; (B) an automated workflow that takes a CSV file and returns the best-performing model | Decision tree, random forest, bagging, AdaBoost, gradient boosting, XGBoost, LightGBM, CatBoost, SMOTE |
| Unsupervised learning | [Unsupervised_learning.ipynb](Unsupervised_learning.ipynb) | (A) Cluster cars by their attributes; (B) classify vehicles from standardized and PCA-reduced features | K-means with the elbow method, PCA, SVM |
| Recommendation systems | [Recommendation_System.ipynb](Recommendation_System.ipynb) | Recommend mobile phones from user reviews | Popularity model, collaborative filtering (SVD, k-NN with means) |
| Neural networks | [NN_DEEPAK.ipynb](NN_DEEPAK.ipynb) | (A) Signal-strength regression and classification, and digit-image classification; (B) Street View House Numbers digits with a network written from scratch and with the Keras API | Dense networks, back-propagation, SGD with momentum, hyperparameter search |
| Computer vision I | [CV_Project1.ipynb](CV_Project1.ipynb) | Classify plant seedlings (A) and 17 flower categories (B), with a small prediction GUI | SVM, dense networks, CNN, transfer learning (VGG16, InceptionV3, MobileNet) |
| Computer vision II | [CV_Face_Detection.ipynb](CV_Face_Detection.ipynb) | (A) Predict face masks in images; (B, C) recognize faces in an aligned Pinterest face dataset of 100 people | MobileNet encoder with U-Net layers and Dice coefficient; VGG-Face embeddings, PCA, SVM |
| Natural language processing | [NLP_PARTA.ipynb](NLP_PARTA.ipynb), [NLP_PARTB.ipynb](NLP_PARTB.ipynb) | (A) Predict blog authors' gender, age, topic and star sign from their text; (B) a chatbot built on keyword matching and retrieval | Bag of words, one-vs-rest logistic regression and linear SVM (multi-label); TF-IDF and cosine similarity |
| Sequential NLP | [Sequential_NLP.ipynb](Sequential_NLP.ipynb) | (A) Sentiment of IMDB movie reviews; (B) sarcasm detection in news headlines | Word embeddings, LSTM, bidirectional LSTM with GloVe vectors |
| Capstone: pneumonia detection | [DEEPAK_CAPSTONE_AIML.ipynb](DEEPAK_CAPSTONE_AIML.ipynb), [Pneumonia_Detaection.ipynb](Pneumonia_Detaection.ipynb) | Detect pneumonia in chest X-rays from the RSNA Pneumonia Detection Challenge (DICOM images with bounding boxes) | CNN, transfer learning (VGG16, MobileNet, ResNet50, Xception) |

The two neural-network parts are also saved as HTML exports (`NN_PartA.html`, `NN_PartB.html`). The tabular datasets of the statistics, supervised and ensemble projects are in their folders; the image and text datasets are not included.

**Tools:** Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, XGBoost, LightGBM, CatBoost, Surprise, TensorFlow/Keras, OpenCV, NLTK, pydicom.
