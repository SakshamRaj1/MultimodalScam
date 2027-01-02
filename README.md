# Multimodal Machine Learning Framework for Scam Detection

*A scam detection system built on Indian scam data. Give it a message, with or without a link, and it tells you whether it is a scam, estimates the scam risk and identifies the category if it is one. It also explains its result, showing which words and warning signs led to its decision.*

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Status](https://img.shields.io/badge/status-academic%20project-lightgrey)

Final-year project, Department of Computer Science, Atma Ram Sanatan Dharma College, University of Delhi.

## Overview

Scam messages reach people every day: a "KYC expiring" alert from a bank, a job offer that asks for a registration fee, a lottery prize nobody entered for. Many of them look genuine, and one tap on the wrong link can cost someone their savings.

This project checks a message the way a careful person would. It reads the text, looks at any link inside it, and combines both into one decision. Along with the verdict, it gives a risk score and level, names the type of scam, and explains why the message looks suspicious. The models are lightweight and explainable, and the project pays particular attention to Indian scam patterns such as fake KYC updates, fake job offers and lottery or prize claims.

## Objectives

1. Build a machine learning model that detects scam messages from their text.
2. Build a separate model that detects suspicious or phishing URLs using structural features of the link.
3. Combine the results of both models with a trained fusion model, and make sure the scores are calibrated.
4. Give every input a risk score and a risk level (Low, Medium or High).
5. Support inputs that contain only text or only a URL.
6. Explain each prediction using SHAP, feature importance and the most influential words.
7. Compare text-only, URL-only and fusion models using the same evaluation.
8. Test how well the models generalise on new, unseen data, and on Indian scam patterns where suitable labelled data exists.
9. Provide a simple web interface where users can enter a message, a URL, or both.

## Features

- **Scam or legitimate:** a clear verdict for any message.
- **Scam category:** if it is a scam, the type it most likely belongs to, such as a bank/KYC scam, a fake job offer or a lottery prize claim.
- **Risk score and level:** a calibrated score with a Low, Medium or High risk level.
- **Text and link together:** the message and any URL inside it are checked separately, then combined by a trained fusion model.
- **Works with partial input:** a message without a link, or a URL on its own, still gets an answer.
- **Explanations:** the words that raised suspicion, warning signs in the link, and SHAP-based feature importance.
- **Fair comparison:** text-only, URL-only and fusion results reported side by side on the same test data.
- **Tested on unseen data:** results reported on data the models have not seen, not only on a random split.
- **Simple web interface:** enter a message, a URL or both, and see the result and the reasons.

## Team

- [Saksham Raj](https://github.com/sakshamraj1)
- [Harsh](https://github.com/HarshNA044)
- [Kavya](https://github.com/kavya0205)

## Licence

This project is released under the [MIT License](LICENSE). Datasets used in the project keep their own licences.
