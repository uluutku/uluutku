# Utku Ulu

AI Engineer at BosphorusISS in Istanbul, where I have spent the last two years building applied
machine learning for industry: computer vision, local LLM systems, and predictive models, taken
from research through to production and a real interface.

The work runs at a systems level, not wrapper code over an AI API. I train models that solve a
concrete problem, then own everything around them: serving, retraining, the API, and the UI.

## Focus

- Vision AI: real-time detection on live cameras, paired with vision-language models that read the
  scene and judge it against rules written in plain language. Runs on site, on edge GPUs.
- LLMs and RAG: fully local retrieval-augmented systems running on GPU over custom datasets, with no
  dependence on external APIs, including Model Context Protocol (MCP) integrations.
- Forecasting and tabular ML: LSTM predictive-maintenance models on real factory data,
  gradient-boosted trees (XGBoost), and calibrated ensembles with proper backtesting and honest
  uncertainty.
- Production: FastAPI, Streamlit and Next.js services, packaging, model versioning, and CI.

## Selected work

[Aegix](https://aegix.vision) is the AI video analytics platform I work on at BosphorusISS. It watches
a site's existing cameras for safety risks and operational events. Detection runs next to the cameras,
an AI agent checks frames against the customer's rules, and incidents reach operators on the web and
on their phones. An assistant answers questions about the site in natural language.

[Kilden](https://github.com/uluutku/kilden) is a game asset studio that runs on your own graphics card.
Describe what you need or drop in a picture, and get a game-ready 3D model, a rigged character, an icon
or a texture. It compares each finished model with its design and repairs the broken ones. Unity and
AI agents can use it directly. Built with TypeScript on top of ComfyUI and Blender.
[See it turn a sentence into a walking fox](https://utkuulu.com/kilden/).

[Burrow](https://github.com/uluutku/burrow) turns cloud storage you do not have to trust into cold
storage for a long-term archive. Files are encrypted twice on your own computer, so the cloud only
ever holds unreadable pieces. Every upload is verified by hash without downloading it again, and
videos can be streamed straight from the encrypted archive. Built with Python on top of restic and
rclone, and tested against lost, damaged and interrupted uploads.
[See what the cloud gets](https://utkuulu.com/burrow/).

Most of my computer vision and LLM work is built at BosphorusISS, so those repositories are private.

## Stack

Python, PyTorch, vision-language models, OpenCV, scikit-learn, XGBoost, FastAPI, Streamlit, with React
and Next.js for the interfaces that ship alongside the models.

## Side projects

I also build small web and mobile apps. One of them,
[PawPicker](https://play.google.com/store/apps/details?id=com.pawpicker), is live on Google Play.

## Contact

[utkuulu.com](https://utkuulu.com), [LinkedIn](https://www.linkedin.com/in/utkuulu/), [Email](mailto:utkuulu01@gmail.com)
