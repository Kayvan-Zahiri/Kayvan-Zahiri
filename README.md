# Kayvan Zahiri · AI Research, Data Science & Product Development

**How can a voice assistant tell whether someone is pausing or done speaking?** I study that question through speech research and data analysis. At Asurion, I built a pipeline that labeled over 400,000 audio samples to fine-tune a Whisper model for that task.

I co-authored [Slim Attention](https://arxiv.org/abs/2503.05840v3) and founded [BuildGist](https://buildgist.com/) and [ResumeAI](https://withresumeai.com/). As a teaching assistant at the **University of San Francisco**, I've supported three graduate data science courses.

I'm based in San Francisco and open to full-time roles in **research, AI/ML engineering, data science, analytics, product, and strategy**.

[Portfolio](https://kayvan-zahiri.github.io/Portfolio/) · [Résumé (PDF)](https://kayvan-zahiri.github.io/Portfolio/Kayvan_Zahiri_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/kayvan-zahiri/) · [kzahiri@dons.usfca.edu](mailto:kzahiri@dons.usfca.edu)

## Research

**[Slim Attention](https://arxiv.org/abs/2503.05840v3)** · Nils Graef, Kayvan Zahiri and Andrew Wasielewski · arXiv, October 2026 revision

We showed how to halve context memory for multi-head attention while preserving the same computation. On Whisper, context memory fell to one-eighth of the original size. I tested how numerical precision affects cross-attention across Whisper model sizes. [Code](https://github.com/OpenMachine-ai/transformer-tricks) · [Whisper experiments](https://github.com/OpenMachine-ai/transformer-tricks/pull/23)

**[asr-age-gap](https://github.com/Kayvan-Zahiri/asr-age-gap)** · When does a voice agent interrupt?

On 2,760 matched Common Voice clips, Whisper transcribed speakers in their seventies more accurately than speakers in their twenties. A fixed 700 ms silence threshold exposed a different problem. **19.7%** of utterances from speakers in their sixties contained a pause that long, compared with **8.0%** for speakers in their twenties. An agent could cut someone off even when it transcribed every word correctly.

## Open source

As of December 3, 2026, [332 of my pull requests](https://github.com/search?q=author%3AKayvan-Zahiri+is%3Apr+is%3Amerged+-user%3AKayvan-Zahiri+is%3Apublic+merged%3A%3C%3D2026-12-03&type=pullrequests) had been merged into public repositories outside my account, including **101+ in third-party production projects**.

| Project | What I fixed |
| --- | --- |
| [OpenAI Whisper #2836](https://github.com/openai/whisper/pull/2836) | Preserved numbers like `3.1` and `1%` during text normalization. The bug affected both sides of word error rate comparisons, hiding its effect on the score. |
| [Google SentencePiece #1320](https://github.com/google/sentencepiece/pull/1320) | Kept an empty batch from passing a list where the Python binding expected a Boolean. Taku Kudo, the project's creator, merged the fix. |
| [NVIDIA NeMo #16200](https://github.com/NVIDIA-NeMo/Speech/pull/16200) and [#16201](https://github.com/NVIDIA-NeMo/Speech/pull/16201) | Included the last audio frame in speech segments and fixed an evaluator that could report fewer than zero missed detections. |
| [TorchMetrics #3452](https://github.com/Lightning-AI/torchmetrics/pull/3452) and [#3455](https://github.com/Lightning-AI/torchmetrics/pull/3455) | Bounded memory use for precision-recall curves and kept an unscorable speech sample from failing a whole batch. |
| [Hugging Face Transformers #47888](https://github.com/huggingface/transformers/pull/47888) | Corrected stereo-to-mono conversion for channels-last audio in the speech recognition pipeline. |
| [NVIDIA DALI #6471](https://github.com/NVIDIA/DALI/pull/6471) | Converted hue fractions to degrees so a half-turn rotates colors by 180°. |
| [Meta FAISS](https://github.com/facebookresearch/faiss/commit/b4c66ba) | Preserved the HNSW storage index when converting an index to a factory string and back. |

<details>
<summary>More contributions and active reviews</summary>

- **Speech and audio** · [Deepgram #807](https://github.com/deepgram/deepgram-python-sdk/pull/807) and [#767](https://github.com/deepgram/deepgram-python-sdk/pull/767), [pyannote.audio #2049](https://github.com/pyannote/pyannote-audio/pull/2049), [librosa #2087](https://github.com/librosa/librosa/pull/2087), [ElevenLabs #858](https://github.com/elevenlabs/elevenlabs-python/pull/858), [AssemblyAI #234](https://github.com/AssemblyAI/assemblyai-python-sdk/pull/234)
- **Python tooling** · [coverage.py #2258](https://github.com/coveragepy/coveragepy/pull/2258), [uv #21144](https://github.com/astral-sh/uv/pull/21144) and [#21146](https://github.com/astral-sh/uv/pull/21146)
- **Models and documents** · Five graph rewriting fixes in Microsoft ONNX Script and [Docling #4836](https://github.com/docling-project/docling/pull/4836) for multilingual transcription.

[View current open pull requests on GitHub](https://github.com/search?q=author%3AKayvan-Zahiri+is%3Apr+is%3Aopen+-user%3AKayvan-Zahiri+is%3Apublic&type=pullrequests)

</details>

## Projects

- **[BuildGist](https://buildgist.com/)** · My macOS app explains what Claude Code, Cursor and Codex changed, cites relevant code, ranks issues by severity and hands tasks between agents. I built an evaluation suite that checks factual accuracy and planted-bug detection alongside latency and inference cost.
- **[ResumeAI](https://withresumeai.com/)** · I built this resume editor solo with Next.js, TypeScript, Supabase, Claude and Stripe. It scores ATS compatibility, rewrites bullets and exports PDF and DOCX files. The app and Chrome extension reached users in 7+ countries.
- **[ParkCast SF](https://github.com/Brandonminer333/ParkCast-SF)** · Our parking occupancy API covers 12,700 San Francisco blocks. The LightGBM model achieved 8.98 MAE and 0.73 R². GitHub Actions retrains it and compares candidates on a shared test set before deployment to Cloud Run. [Live map](https://parkcast-sf.vercel.app/)
- **[Fieldglass](https://github.com/Kayvan-Zahiri/fieldglass)** · Compare a pendulum's predicted period of 0.999 seconds with the measured 1.023 seconds, then change its length and inspect the models. [Interactive demo](https://kayvan-zahiri.github.io/fieldglass/)
- **[State of ATS 2026](https://github.com/Kayvan-Zahiri/state-of-ats-2026)** · An open dataset and Node.js API covering 738 employers. The November 9 snapshot has 436 verified entries and 565 recorded application hosts.

<details>
<summary>More projects in speech, agents, apps and data science</summary>

- **Voice AI** · [turntune](https://github.com/Kayvan-Zahiri/turntune) compares turn detectors across 40 conversations. [speko-voicebench](https://github.com/Kayvan-Zahiri/speko-voicebench) measures transcription accuracy and latency on the same 15 clips.
- **Agent evaluation** · [EARTHBENCH](https://github.com/Kayvan-Zahiri/earthbench) checks when a geospatial agent should decline to answer. [Cost-aware agent router](https://github.com/Kayvan-Zahiri/cost-aware-agent-router) measures the cost of completing a task. [Structured output agent](https://github.com/Kayvan-Zahiri/structured-output-agent) compares ways to repair invalid model responses.
- **Developer tools** · [agent-hands](https://github.com/Kayvan-Zahiri/agent-hands) records and replays workflows in legacy web apps. [handoff-note](https://github.com/Kayvan-Zahiri/claude-code-handoff) carries context between coding agents. [brainwire](https://github.com/Kayvan-Zahiri/neuralink-compression) compresses electrode recordings losslessly.
- **Apps** · [PantrIQ](https://apps.apple.com/us/app/pantriq/id6746662127) turns pantry items into recipes and shopping lists. [IceBreaker Bay](https://github.com/Kayvan-Zahiri/icebreaker-bay) helps communities plan hockey programs.
- **Data and search** · [Music streaming analysis](https://github.com/Kayvan-Zahiri/593-final-project), [Semiparametric Regression Visualizer](https://github.com/Kayvan-Zahiri/Semiparametric-Regression) and [Java search engine](https://github.com/Kayvan-Zahiri/SearchEngine-kzahiri1).

[Full project portfolio](https://kayvan-zahiri.github.io/Portfolio/#work)

</details>

## Experience and education

From October to December 2026, I worked as a software engineer at **Clipboard Sports**, building and testing features across the frontend and backend with the founder and engineering team.

At **Asurion**, I built a pipeline that automatically labeled over 400,000 audio samples for Whisper fine-tuning. Labeling accuracy improved from 50% to over 88%. I deployed the model in a real-time LiveKit pipeline for testing conversational agents.

Earlier, I built data pipelines at **Spotly Jobs**, trained and evaluated language models at **Outlier AI**, and developed software for **USF** and **Founders Network**. [Full work history](https://kayvan-zahiri.github.io/Portfolio/#experience)

- **University of San Francisco** · M.S. in Data Science and Artificial Intelligence (2026) · B.S. in Computer Science (2025)
- **Certifications** · AWS Certified Cloud Practitioner · Google Cloud Digital Leader

## Tools I use

| Area | Technologies |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, Java, C, SQL |
| Speech and ML | PyTorch, Whisper, LiveKit, LightGBM, scikit-learn, LLM fine-tuning, RLHF, RAG, model evaluation |
| Web and mobile | React, Next.js, React Native, Expo, FastAPI, Tauri, Supabase, Stripe |
| Data and infrastructure | PostgreSQL, SQLite, MongoDB, PySpark, pandas, NumPy, Dagster, dlt, dbt, Airflow, MLflow, Docker, GitHub Actions, AWS, GCP |
