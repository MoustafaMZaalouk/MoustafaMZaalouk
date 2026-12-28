<img src="assets/hero-dark.svg" width="100%" alt="Moustafa Zaalouk, machine learning engineer in Alexandria. I build retrieval and evaluation systems, on-device tools and honest baselines.">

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
