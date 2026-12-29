<img src="assets/hero-dark.svg?v=2" width="100%" alt="Moustafa Zaalouk, machine learning engineer in Alexandria. I build retrieval and evaluation systems, on-device tools and honest baselines.">

<p>
  <a href="https://www.linkedin.com/in/moustafa-zaalouk-42b072234/"><img src="assets/gold-linkedin.svg" height="36" alt="LinkedIn"></a>
  <a href="mailto:mmkz912002@gmail.com"><img src="assets/gold-email.svg" height="36" alt="Email"></a>
  <a href="https://github.com/MoustafaMZaalouk"><img src="assets/gold-github.svg" height="36" alt="GitHub"></a>
</p>

I'm a machine learning engineer in Alexandria, Egypt. I teach Python and data science at Descode Academy, and I'm doing a master's in Information Technology at Alexandria University.

I build retrieval systems, evaluation harnesses and small on-device tools. I care most about the part after the demo: honest baselines, leakage-free splits, and saying so when a model doesn't beat the simple thing.

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://titan-71f62.web.app"><img src="assets/art-titan.svg" width="100%" alt="A figure projected above a small projector, with a voice waveform"></a>
      <h3><a href="https://titan-71f62.web.app">TITAN Virtual Partner</a></h3>
      <p>A holographic AI companion: a projected figure that talks, watches and answers. Built as our graduation project at Pharos with five teammates. I worked on the hardware and the computer vision.</p>
      <p><code>computer vision</code> <code>hardware</code> <code>LLMs</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/arabic-rag-eval"><img src="assets/art-rag.svg" width="100%" alt="Ranked retrieval results for two systems, one of them winning"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/arabic-rag-eval">arabic-rag-eval</a></h3>
      <p>Arabic retrieval evaluated properly: BM25 against a dense multilingual model, bootstrap confidence intervals, a chunking ablation and a written failure analysis.</p>
      <p><code>RAG</code> <code>evaluation</code> <code>Arabic</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <a href="https://github.com/MoustafaMZaalouk/agent-audit-gates"><img src="assets/art-gate.svg" width="100%" alt="A tool call reaching an approval gate; refused calls are recorded, allowed calls continue"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/agent-audit-gates">agent-audit-gates</a></h3>
      <p>A tool layer with an approval gate and a hash-chained audit trail. Every call goes through one registry and one policy, and a refused action is recorded and verifiable afterwards. The 60-episode evaluation suite it runs is vendored from a collaborator's tree, and the README says so.</p>
      <p><code>tool calls</code> <code>audit trail</code> <code>CI</code></p>
    </td>
    <td valign="top">
      <a href="https://moustafamzaalouk.github.io/bubble-sheet-mobile/"><img src="assets/art-sheet.svg" width="100%" alt="A photographed answer sheet being read bubble by bubble"></a>
      <h3><a href="https://moustafamzaalouk.github.io/bubble-sheet-mobile/">bubble-sheet-mobile</a></h3>
      <p>An Arabic bubble-sheet grader that runs on the phone: photo in, answers read on the device, a mandatory manual review, CSV out. No upload and no account.</p>
      <p><code>computer vision</code> <code>offline</code> <code>education</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <a href="https://github.com/MoustafaMZaalouk/ml1m-implicit-recsys"><img src="assets/art-recsys.svg" width="100%" alt="An interaction matrix feeding a ranked list of recommendations"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/ml1m-implicit-recsys">ml1m-implicit-recsys</a></h3>
      <p>MovieLens 1M treated as implicit feedback: temporal per-user splits, full-catalog ranking, and popularity, KNN, ALS and two-tower baselines with a bias analysis.</p>
      <p><code>recommenders</code> <code>PyTorch</code> <code>ranking</code></p>
    </td>
    <td valign="top">
      <a href="https://github.com/MoustafaMZaalouk/banking-intent-router"><img src="assets/art-intent.svg" width="100%" alt="A message routed to one of several intents, or abstained"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/banking-intent-router">banking-intent-router</a></h3>
      <p>BANKING77 intent routing from TF-IDF up to a frozen MiniLM and a quantised ONNX model behind FastAPI, with abstention and one shared evaluation.</p>
      <p><code>NLP</code> <code>ONNX</code> <code>FastAPI</code></p>
    </td>
  </tr>
</table>

The five repositories in that grid are mine, built with AI assistance, which each README states.

## Arabic-first tools

<img src="assets/art-arabic.svg" width="100%" alt="Arabic text flowing into a device that returns structured fields">

Arabic is the default in what I build, not an afterthought. Text runs right to left, digits are parsed exactly, and the heavy work stays on the device.

| Project | What it does |
| :-- | :-- |
| [egyptian-id-card-reader](https://moustafamzaalouk.github.io/egyptian-id-card-reader/) | Reads an Egyptian national ID in the browser: the 14 digits parsed exactly, the printed fields OCR'd, Arabic and English, no server and no upload. |
| [id-card-reader-android](https://github.com/MoustafaMZaalouk/id-card-reader-android) | The same reader as an Android app, fully offline, with a review step before anything is saved. |
| [arabic-article-recommender](https://github.com/MoustafaMZaalouk/arabic-article-recommender) | Similar Arabic news articles from an AraBERT embedding against a TF-IDF baseline, scored P@1, P@3 and P@5 on a seeded SANAD sample. |
| [car-head-launcher](https://github.com/MoustafaMZaalouk/car-head-launcher) | A lightweight Android head-unit launcher in Arabic and English, with a one-tap button for the CarPlay app already on the unit. |

All of it is educational or personal code, with AI assistance disclosed in each README. No client work, and no production claims.

## Built with my team

<img src="assets/art-shared.svg" width="100%" alt="Two teams of nodes meeting in the middle">

Ten projects I built with my team, from chat apps and detectors to a cardiac ultrasound pipeline. Each card links to its repository.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/FiloHany/3D-Chat-Bot">3D-Chat-Bot</a></h3>
      <p>A chat interface in 3D, built as a Next.js app with an LLM behind it.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/FiloHany/AI-Detector">AI-Detector</a></h3>
      <p>Tells AI-written text from human writing with a BERT-based classifier.</p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/Attendance-system-with-Biometric-mobile-app">Attendance system</a></h3>
      <p>A Flutter attendance app with fingerprint and face verification.</p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/Chat-App-For-Beginners">Chat App</a></h3>
      <p>A Flutter chat app on Firebase.</p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/CustomGPT">CustomGPT</a></h3>
      <p>A custom GPT service: a Streamlit UI, an API and a mobile API over stored chats.</p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/EDA_Agent">EDA Agent</a></h3>
      <p>Ask a CSV questions in plain English and get statistics, charts and a written report.</p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/FromScratch_Gender_Recognition">Gender recognition from scratch</a></h3>
      <p>Faces pulled out of video frames, then a CNN trained from scratch to label them.</p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/Grad_Project">CardioVision</a></h3>
      <p>Echocardiography analysis: segmentation, ejection fraction and a clinical report.</p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/HeartGuard-AI">HeartGuard-AI</a></h3>
      <p>Heart disease risk from a random forest, with a Gradio app in front of it.</p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/FiloHany/Smart-Home-System-ITI-Embedded-System-">Smart Home System</a></h3>
      <p>An embedded smart home system in C, from the ITI embedded systems track.</p>
    </td>
  </tr>
</table>

## More projects

Everything else on the account, in the same shape: what it does, what it was measured with, and what it does not claim.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/bandit-policy-simulator"><img src="assets/card-bandit-policy-simulator.svg" width="100%" alt="Three bandit policies compared by reward over repeated runs"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/bandit-policy-simulator">bandit-policy-simulator</a></h3>
      <p>Three bandit policies on the same repeated Bernoulli draws: random, epsilon-greedy and UCB1. Rewards and pseudo-regret are plotted, and the limits of the simulation are written down.</p>
      <p><code>bandits</code> <code>simulation</code> <code>python</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/bank-marketing-data-mining"><img src="assets/card-bank-marketing-data-mining.svg" width="100%" alt="A confusion matrix from the data-mining course project"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/bank-marketing-data-mining">bank-marketing-data-mining</a></h3>
      <p>The data-mining course project: predicting term-deposit subscription from the UCI Bank Marketing data with a decision tree, a neural network, K-Means and Apriori rules.</p>
      <p><code>notebook</code> <code>data mining</code> <code>UCI</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/banking77-finetune-ladder"><img src="assets/card-banking77-finetune-ladder.svg" width="100%" alt="Accuracy climbing the fine-tuning ladder"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/banking77-finetune-ladder">banking77-finetune-ladder</a></h3>
      <p>BANKING77 intent classification, climbing from TF-IDF to a frozen MiniLM, SetFit few-shot and full fine-tuning. One shared evaluation, an honest CPU budget, no production claims.</p>
      <p><code>fine-tuning</code> <code>SetFit</code> <code>NLP</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/bean-leaf-transfer-learning"><img src="assets/card-bean-leaf-transfer-learning.svg" width="100%" alt="A leaf image with the model's attention drawn on it"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/bean-leaf-transfer-learning">bean-leaf-transfer-learning</a></h3>
      <p>Bean-leaf classification from colour baselines up to a frozen ResNet-18 and limited fine-tuning. Confidence intervals, Grad-CAM and a written failure analysis.</p>
      <p><code>PyTorch</code> <code>transfer learning</code> <code>Grad-CAM</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/bike-demand-backtesting"><img src="assets/card-bike-demand-backtesting.svg" width="100%" alt="Daily demand against a rolling-origin forecast"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/bike-demand-backtesting">bike-demand-backtesting</a></h3>
      <p>Real UCI daily bike demand with rolling-origin 1-day and 7-day forecasts against persistence and seasonal baselines. LightGBM intervals, leakage tests and reproducible plots.</p>
      <p><code>LightGBM</code> <code>backtesting</code> <code>time series</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/credit-default-fairness-audit"><img src="assets/card-credit-default-fairness-audit.svg" width="100%" alt="Error-rate gaps between groups"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/credit-default-fairness-audit">credit-default-fairness-audit</a></h3>
      <p>An audit of a credit-default classifier on UCI data: ranking quality plus error-rate gaps by sex and age. Not a lending product, and not client work.</p>
      <p><code>fairness</code> <code>credit risk</code> <code>scikit-learn</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/crop-recommendation-classifier"><img src="assets/card-crop-recommendation-classifier.svg" width="100%" alt="A confusion matrix across crop classes"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/crop-recommendation-classifier">crop-recommendation-classifier</a></h3>
      <p>Crop recommendation from soil and weather readings: kNN, logistic regression and random forest, cross-validated. Educational, with the comparison left as it came out.</p>
      <p><code>scikit-learn</code> <code>tabular</code> <code>classification</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/diabetes-keras-baseline"><img src="assets/card-diabetes-keras-baseline.svg" width="100%" alt="A model comparison where the baseline holds"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/diabetes-keras-baseline">diabetes-keras-baseline</a></h3>
      <p>A Keras network against logistic regression on the Pima diabetes data, with proper cross-validation. The network does not beat the baseline, and the README says so.</p>
      <p><code>Keras</code> <code>classification</code> <code>negative result</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/digits-linear-baseline"><img src="assets/card-digits-linear-baseline.svg" width="100%" alt="A confusion matrix for the digit classifier"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/digits-linear-baseline">digits-linear-baseline</a></h3>
      <p>Logistic regression on the sklearn digits: a stratified holdout, a majority baseline and a confusion analysis. Small, and honest about being small.</p>
      <p><code>scikit-learn</code> <code>classification</code> <code>baseline</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/drift-monitor-retraining-pipeline"><img src="assets/card-drift-monitor-retraining-pipeline.svg" width="100%" alt="A reference distribution and a shifted live one"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/drift-monitor-retraining-pipeline">drift-monitor-retraining-pipeline</a></h3>
      <p>A simulated production replay on real UCI data: drift alerts frozen on validation, delayed-label retraining, planted drift. It includes the cases where retraining made things worse.</p>
      <p><code>drift</code> <code>retraining</code> <code>MLOps</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/electricity-load-forecast"><img src="assets/card-electricity-load-forecast.svg" width="100%" alt="Household load against a day-ahead forecast"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/electricity-load-forecast">electricity-load-forecast</a></h3>
      <p>A day-ahead forecast of one household's electricity use: seasonal baselines against LightGBM with a rolling backtest. Not a production forecasting system.</p>
      <p><code>LightGBM</code> <code>forecasting</code> <code>backtest</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/evidence-retrieval-lab"><img src="assets/card-evidence-retrieval-lab.svg" width="100%" alt="Retrieved documents ranked by score"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/evidence-retrieval-lab">evidence-retrieval-lab</a></h3>
      <p>TF-IDF retrieval over 12 authored documents, scored with Recall and MRR, plus a simple abstention rule. A lexical baseline, not an LLM and not production RAG.</p>
      <p><code>TF-IDF</code> <code>retrieval</code> <code>MRR</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/feature-drift-monitor"><img src="assets/card-feature-drift-monitor.svg" width="100%" alt="Two distributions compared feature by feature"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/feature-drift-monitor">feature-drift-monitor</a></h3>
      <p>PSI and KS comparisons against a reference fit, on controlled synthetic shifts. Descriptive drift statistics, not proof that a model degraded.</p>
      <p><code>PSI</code> <code>KS</code> <code>monitoring</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/fraud-anomaly-detection"><img src="assets/card-fraud-anomaly-detection.svg" width="100%" alt="Outliers picked out inside an alert budget"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/fraud-anomaly-detection">fraud-anomaly-detection</a></h3>
      <p>Unsupervised and supervised credit-card fraud detection compared on a chronological split, scored by PR-AUC against an alert budget. Not a fraud product.</p>
      <p><code>PR-AUC</code> <code>anomaly</code> <code>scikit-learn</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/hotel-cancellation-prediction"><img src="assets/card-hotel-cancellation-prediction.svg" width="100%" alt="A confusion matrix for cancellation prediction"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/hotel-cancellation-prediction">hotel-cancellation-prediction</a></h3>
      <p>Hotel booking cancellations: logistic regression against gradient boosting on a time-based split. Educational, with the split that matters kept honest.</p>
      <p><code>gradient boosting</code> <code>classification</code> <code>UCI</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/housing-price-explainability"><img src="assets/card-housing-price-explainability.svg" width="100%" alt="Features ranked by permutation importance"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/housing-price-explainability">housing-price-explainability</a></h3>
      <p>California housing with random against geographic cross-validation, permutation importance and prediction intervals. A study, not a valuation tool.</p>
      <p><code>permutation importance</code> <code>regression</code> <code>intervals</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/implicit-recommendation-lab"><img src="assets/card-implicit-recommendation-lab.svg" width="100%" alt="Recommended items ranked by score"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/implicit-recommendation-lab">implicit-recommendation-lab</a></h3>
      <p>Item-based recommendations against popularity on synthetic interactions, scored on held-out positives with NDCG, recall and catalog coverage.</p>
      <p><code>recommenders</code> <code>NDCG</code> <code>coverage</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/news-topic-clustering"><img src="assets/card-news-topic-clustering.svg" width="100%" alt="Documents grouping into topics"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/news-topic-clustering">news-topic-clustering</a></h3>
      <p>TF-IDF k-means against NMF topic clustering on 20 Newsgroups, with stability checks and cluster inspection. Not a product.</p>
      <p><code>k-means</code> <code>NMF</code> <code>clustering</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/oxford-pet-unet-segmentation"><img src="assets/card-oxford-pet-unet-segmentation.svg" width="100%" alt="A pet photo with the predicted mask on it"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/oxford-pet-unet-segmentation">oxford-pet-unet-segmentation</a></h3>
      <p>A CPU-trained U-Net on Oxford-IIIT Pet against a frozen-feature baseline, with bootstrap intervals and resumable training. CI runs on synthetic data, with no production claims.</p>
      <p><code>U-Net</code> <code>segmentation</code> <code>bootstrap</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/probability-calibration-lab"><img src="assets/card-probability-calibration-lab.svg" width="100%" alt="Predicted probabilities against what actually happened"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/probability-calibration-lab">probability-calibration-lab</a></h3>
      <p>Random-forest probability calibration with separate train, calibration and test splits, scored by Brier, log loss and ECE on synthetic data.</p>
      <p><code>calibration</code> <code>ECE</code> <code>Brier</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/purchase-intent-calibration"><img src="assets/card-purchase-intent-calibration.svg" width="100%" alt="Calibration on real shopping sessions"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/purchase-intent-calibration">purchase-intent-calibration</a></h3>
      <p>Real UCI shopping sessions: temporal classification, probability calibration and a leakage-aware look at PageValues. 52 tests and reproducible plots.</p>
      <p><code>calibration</code> <code>classification</code> <code>UCI</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/rolling-forecast-lab"><img src="assets/card-rolling-forecast-lab.svg" width="100%" alt="One-step-ahead forecasts against baselines"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/rolling-forecast-lab">rolling-forecast-lab</a></h3>
      <p>Chronological one-step-ahead Ridge backtests against last-value and weekly baselines on a synthetic series. Small and fully reproducible.</p>
      <p><code>Ridge</code> <code>backtest</code> <code>baselines</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/sensor-anomaly-lab"><img src="assets/card-sensor-anomaly-lab.svg" width="100%" alt="Normal-only training against a shifted window"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/sensor-anomaly-lab">sensor-anomaly-lab</a></h3>
      <p>An Isolation Forest trained on normal readings only, with an independent threshold-validation set. A synthetic benchmark, not deployed monitoring.</p>
      <p><code>Isolation Forest</code> <code>anomaly</code> <code>thresholds</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/sentence-polarity-baselines"><img src="assets/card-sentence-polarity-baselines.svg" width="100%" alt="Linear classifiers compared on sentence polarity"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/sentence-polarity-baselines">sentence-polarity-baselines</a></h3>
      <p>Linear text classifiers on the Pang and Lee sentence polarity data: accuracy, calibration and an error analysis. Not production or client work.</p>
      <p><code>text classification</code> <code>calibration</code> <code>NLP</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/sheep-counter"><img src="assets/card-sheep-counter.svg" width="100%" alt="Animals detected as they cross a line"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/sheep-counter">sheep-counter</a></h3>
      <p>Detection, tracking and counting of animals crossing a virtual line, with YOLO26 and BoT-SORT. ID recovery, camera motion compensation and clip-cut handling.</p>
      <p><code>YOLO</code> <code>tracking</code> <code>counting</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/sketch2ride"><img src="assets/card-sketch2ride.svg" width="100%" alt="A hand drawing turned into a shaded vehicle"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/sketch2ride">sketch2ride</a></h3>
      <p>Draw a vehicle by hand and get a shaded cartoon one back. Pure pixel maths in the browser, no libraries and no model.</p>
      <p><code>JavaScript</code> <code>canvas</code> <code>no libraries</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/spotter-freight-rate-prediction"><img src="assets/card-spotter-freight-rate-prediction.svg" width="100%" alt="Freight rates against a time-based model"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/spotter-freight-rate-prediction">spotter-freight-rate-prediction</a></h3>
      <p>A freight-rate assessment with a time-based evaluation, LightGBM against baselines and an error analysis. Input data excluded; retrospective results and limits documented.</p>
      <p><code>LightGBM</code> <code>regression</code> <code>error analysis</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/support-intent-baseline"><img src="assets/card-support-intent-baseline.svg" width="100%" alt="A small intent classifier's confusion matrix"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/support-intent-baseline">support-intent-baseline</a></h3>
      <p>TF-IDF support-intent classification on 30 authored training sentences and 12 test sentences. A tiny baseline, not real customer performance.</p>
      <p><code>TF-IDF</code> <code>intents</code> <code>tiny baseline</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/tictactoe-minimax"><img src="assets/card-tictactoe-minimax.svg" width="100%" alt="The game tree a minimax player searches"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/tictactoe-minimax">tictactoe-minimax</a></h3>
      <p>Console tic-tac-toe against a minimax player, with an exhaustive test that walks all 782 human move sequences.</p>
      <p><code>minimax</code> <code>exhaustive test</code> <code>python</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/unet-image-steganography-experiment"><img src="assets/card-unet-image-steganography-experiment.svg" width="100%" alt="One image hidden inside another"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/unet-image-steganography-experiment">unet-image-steganography-experiment</a></h3>
      <p>A coursework experiment hiding one image inside another with U-Net style networks on UCF101 frames. The result is weak, PSNR 23.47 dB, and the README says so.</p>
      <p><code>U-Net</code> <code>steganography</code> <code>coursework</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MoustafaMZaalouk/wine-classification-lab"><img src="assets/card-wine-classification-lab.svg" width="100%" alt="A confusion matrix across wine classes"></a>
      <h3><a href="https://github.com/MoustafaMZaalouk/wine-classification-lab">wine-classification-lab</a></h3>
      <p>Wine classification with train-only stratified cross-validation, majority, logistic and forest comparisons, and a 45-row holdout.</p>
      <p><code>scikit-learn</code> <code>classification</code> <code>holdout</code></p>
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

## Tools

<img src="assets/art-tools.svg" width="100%" alt="The tools I work with, listed in full below">

<details>
<summary>Full list by area</summary>

| Area | What I use |
| :-- | :-- |
| **Evaluation** | bootstrap confidence intervals, temporal and per-user splits, PR-AUC, MRR@10, calibration, pytest |
| **Modelling** | PyTorch, scikit-learn, LightGBM, sentence-transformers, ONNX |
| **Retrieval and agents** | BM25, dense retrieval, FastAPI, tool-call auditing |
| **On the device** | JavaScript in the browser, Android, on-device OCR, GitHub Pages |
| **Delivery** | Python, Git, GitHub Actions on 3.10 to 3.12 |

</details>

## Recognition

These are the TITAN team's results:

- Presented TITAN Virtual Partner to Egypt's Prime Minister, Dr. Moustafa Madbouly, and the Minister of Communication, Dr. Amr Talaat
- 2nd place, Intra-Africa AI Challenge, hosted at Pharos University
- 2nd place, PUA Olympiad, for innovation and technical creativity
- Research paper presented at the IEEE conference at AASTMT

B.Sc. in Computer Science and Artificial Intelligence, Pharos University, 2025. MSc in Information Technology, Alexandria University.

Working on Arabic NLP, evaluation or on-device ML? [Email me](mailto:mmkz912002@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/moustafa-zaalouk-42b072234/).

<img src="assets/art-footer.svg" width="100%" alt="">

