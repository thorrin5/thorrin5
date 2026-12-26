<p align="center">
  <img src="assets/header.svg" width="100%" alt="Tibor Horcsin: AI, computer vision, robotics and web" />
</p>

## About me

I study artificial intelligence at the Technical University of Košice. I train and evaluate models, program robots in simulation, and design and build websites and apps for real use.

## Skydesk

<img src="assets/skydesk.jpg" width="100%" alt="Skydesk operations console with a 3D map of Košice Airport and a queue of clearance requests" />

An operations and dispatch system for Košice Airport. Dispatchers clear every landing, taxi and takeoff on a live map of the real airfield, flown by simulated traffic. A LightGBM model predicts delays and the system suggests preventive measures; on 16,666 test flights it caught **74 %** of the delayed ones, against 67 % for logistic regression.

**My role:** AI expert in a team of four.

`NestJS` `React` `Python` `LightGBM` `MySQL` `Docker`

## Fraud detection in RapidMiner

<img src="assets/rapidminer-studio.jpg" width="100%" alt="Parameter optimisation of a decision tree in Altair AI Studio" />

Knowledge discovery project with Martin Duračka on PaySim, a simulated dataset of 6.36 million mobile payments where only 0.13 % are fraud. We built 13 processes in Altair AI Studio (RapidMiner), from data preparation to model tuning, clustering and association rules. On the test period the decision tree flagged 1,050 transactions with **85 % precision** and caught 21 % of the frauds, which made up **51 % of the stolen amount**.

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/rapidminer-process.png" width="100%" alt="Full decision tree process" /><br /><sub>The full process: training, validation, tuning and export</sub></td>
    <td width="50%" valign="top"><img src="assets/rapidminer-rules.jpg" width="100%" alt="Association rules that lead to fraud" /><br /><sub>Association rules that point to fraud</sub></td>
  </tr>
</table>

## Bachelor thesis

### [CLIP vs. BLIP-2 for image-text retrieval](https://github.com/thorrin5/clip-vs-blip2-image-text-retrieval)

How well do the two models match images with text, what does it cost, and does it carry over to scientific figures?

| Dataset | Setting | CLIP, mean R@1 | BLIP-2, mean R@1 |
|---|---|---:|---:|
| Flickr30K | zero-shot | 75.06 | **91.55** |
| SciCap | zero-shot | 21.65 | **26.30** |
| SciCap | fine-tuned on 45,000 pairs | **33.95** | 30.00 |

BLIP-2 wins out of the box, but its evaluation on Flickr30K took 4,247 s against 5 s for CLIP. After fine-tuning on scientific figures, CLIP came out ahead.

## StudyApp

<img src="assets/studyapp-home.jpg" width="100%" alt="StudyApp home screen: a climber reaches the summit after finishing 31 of 31 cards for the day" />

A flashcard app I designed and built for my own studying. Two memory models can schedule the reviews: the FSRS-7 algorithm and RWKV, a pretrained neural network that runs on the device. The app compares how well each one predicts my answers and switches to the more accurate one. It also plans reviews around exam dates and turns each day's cards into a climb to the summit. Runs as a Windows desktop app and as a PWA on the phone.

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/studyapp-plan.jpg" width="100%" alt="Exam planner with a calendar" /><br /><sub>Exam planner with estimated readiness</sub></td>
    <td width="50%" valign="top"><img src="assets/studyapp-decks.jpg" width="100%" alt="Card decks with daily progress" /><br /><sub>Decks with daily progress</sub></td>
  </tr>
</table>

`Next.js` `TypeScript` `Electron` `Supabase` `Dexie` `FSRS-7` `RWKV`

## Emotion detection in five languages

<img src="assets/emotions-app.png" width="100%" alt="The deployed web app: an English sentence is recognised as fear, with a probability for each emotion" />

SemEval-2025 Task 11: a multilingual model that finds up to six emotions in a short text. I implemented and ran the second-stage experiments in a team of four. Mean macro-F1 rose from 0.57 for the baseline to **0.72**.

We trained a version that also covers Slovak and deployed it as a **working public web app**. You type a sentence and it shows the probability of each emotion. It was deployed on Azure with Docker and HTTPS, and a tester from outside the team tried it on their own sentences. **[Try the live app →](https://rozpoznavanie-emocii.denmarkeast.cloudapp.azure.com)**

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/emotions-app-sk.png" width="100%" alt="The web app in Slovak" /><br /><sub>The app in Slovak</sub></td>
    <td width="50%" valign="top"><img src="assets/emotions.png" width="100%" alt="Macro-F1 per language, baseline against the final model" /><br /><sub>Macro-F1 per language, baseline against the final model</sub></td>
  </tr>
</table>

`PyTorch` `XLM-RoBERTa` `Transformers` `FastAPI` `Docker` `Azure`

## Robotics

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/omni-nav360.png" width="100%" alt="omni_nav360: camera-only navigation" />
      <h3>omni_nav360: camera-only navigation</h3>
      <p>A ROS 2 robot that finds obstacles purely from a stitched 360° colour panorama. Completed <strong>40 of 40</strong> randomised runs with no collisions.</p>
      <p><code>ROS 2</code> <code>Gazebo</code> <code>OpenCV</code> <code>Python</code></p>
      <p><a href="https://github.com/Milmonk/omni_nav360"><strong>View the code →</strong></a><br /><sub>With Martin Duračka</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/marbor.gif" width="100%" alt="MARBOR: robot vacuum in Webots" />
      <h3>MARBOR: robot vacuum in Webots</h3>
      <p>A robot modelled from scratch. It maps a randomly furnished room with a 360° RGB-D camera and plans its path with A*. Reached the goal in <strong>50 of 50</strong> test runs.</p>
      <p><code>Webots</code> <code>Python</code> <code>A*</code></p>
      <p><sub>Private repository</sub></p>
    </td>
  </tr>
</table>

## Websites

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/senaro-bed.jpg" width="100%" alt="Senaro" />
      <h3>Senaro</h3>
      <p>Online shop for a furniture store that makes upholstered beds to order: product catalogue, bed configurator, cart and a content admin.</p>
      <p><code>HTML</code> <code>CSS</code> <code>JavaScript</code> <code>Python</code> <code>PHP</code></p>
      <p><sub>In development · private repository</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/zaryaplant.jpg" width="100%" alt="Zaryaplant" />
      <h3>Zaryaplant</h3>
      <p>Website for a garden design company, in Slovak, English and Hungarian. Built without a framework or a build step, with scroll animations and a project gallery.</p>
      <p><code>HTML</code> <code>CSS</code> <code>JavaScript</code> <code>GSAP</code></p>
      <p><sub>Private repository</sub></p>
    </td>
  </tr>
</table>

## Smaller machine learning projects

- **[Sentiment Analysis](https://github.com/thorrin5/SentimentAnalysis)**: Flask app that rates movie reviews with an LSTM trained on IMDB.
- **[Handwritten Digits](https://github.com/thorrin5/HandWrittenDigits)**: draw a digit in the browser and a CNN recognises it.
- **[Bone Tumor Segmentation](https://github.com/thorrin5/TumorSegmentationCNN)**: PyTorch replication of a published paper, comparing U-Net, DeepLab v3 and Mask R-CNN on X-ray images.

## Tech stack

**Languages**<br />
<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript" /> <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" /> <img src="https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" /> <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />

**AI and computer vision**<br />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" /> <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" /> <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />

**Data mining and robotics**<br />
<img src="https://img.shields.io/badge/Altair_RapidMiner-E4572E?style=for-the-badge&logo=&logoColor=white" alt="Altair RapidMiner" /> <img src="https://img.shields.io/badge/LightGBM-2E7D32?style=for-the-badge&logo=&logoColor=white" alt="LightGBM" />
<img src="https://img.shields.io/badge/ROS_2-22314E?style=for-the-badge&logo=ros&logoColor=white" alt="ROS 2" /> <img src="https://img.shields.io/badge/Gazebo-F58113?style=for-the-badge&logo=gazebo&logoColor=white" alt="Gazebo" /> <img src="https://img.shields.io/badge/Webots-B22222?style=for-the-badge&logo=&logoColor=white" alt="Webots" />

**Web and tools**<br />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" /> <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" /> <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" /> <img src="https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white" alt="Git" />

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/thorrin5/thorrin5/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/thorrin5/thorrin5/output/snake.svg" width="100%" alt="Contribution graph animation" />
</picture>
