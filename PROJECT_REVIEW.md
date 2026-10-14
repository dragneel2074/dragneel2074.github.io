# Public project review — October 14, 2026

Source: live, paginated GitHub and Hugging Face public APIs, available README/model cards, and file listings or Space app UI labels where documentation is generic.

Counts: 32 GitHub repositories, 13 models, 13 Spaces, 0 public Hugging Face datasets. These are the API results at review time, rather than the cached profile headline count.

The inventory below records the full review. The displayed portfolio was subsequently narrowed at the owner's request: Tools & applications, Learning & experiments, Flutter image generator, ChatMobileLLM, and Kokoro TTS were removed from both cards and directory. Whisper Small, Medium, Large-v3, and CTranslate2 each have a separate card. Homepage selection is six cards.

## Corrections

- Added direct Medium model link and individual ASR cards.
- Added all separately published small-model checkpoints to the directory; no assumption that their weights are identical.
- Separated the Flask novel recommender from the FAISS/FastAPI experiment. Their READMEs do not establish that they are the same implementation.
- Kokoro is presented as a hosted demo, not a model trained by the portfolio owner.
- Empty repositories and starter templates remain in the directory with explicit descriptions.
- VITS2 remains labeled experimental.

## Documentation issues to address upstream

- Whisper Small usage snippet points at another account; verify intended provenance and correct the example.
- Ticket classifier example quotes YOUR_MODEL_PATH literally and retains placeholder developer/license fields.
- ticket-classification-v1 front matter lacks an opening delimiter; mBART metadata appears partly outside front matter; Phi-3 language metadata says English despite Nepali use.
- Several repositories use starter READMEs, missing descriptions, or placeholder clone URLs.
- Model-card WER values are self-reported. CTranslate2 and Medium cards report different WERs without enough evaluation details to establish a controlled comparison; no performance ranking is shown on the portfolio.
- The earlier Mywhisper-small-nepali checkpoint has no model card.

## Inventory

### Hugging Face models

- [Phi-3-mini-Nepali-Text-Summarization-f16](https://huggingface.co/Dragneel/Phi-3-mini-Nepali-Text-Summarization-f16): Phi-3 Mini fine-tuned for Nepali summarization with Unsloth.
- [Nepali-Text-Summarizer-mBart](https://huggingface.co/Dragneel/Nepali-Text-Summarizer-mBart): mBART fine-tuned for Nepali summarization.
- [Mywhisper-small-nepali](https://huggingface.co/Dragneel/Mywhisper-small-nepali): Earlier Nepali Whisper Small checkpoint; no model card available.
- [whisper-small-nepali](https://huggingface.co/Dragneel/whisper-small-nepali): Whisper Small (244M) fine-tuned on OpenSLR 54.
- [nepali-article-title-generator](https://huggingface.co/Dragneel/nepali-article-title-generator): mBART fine-tuned for Nepali article title generation.
- [Ticket-classification-model](https://huggingface.co/Dragneel/Ticket-classification-model): DistilBERT customer-support ticket classifier.
- [ticket-classification-v1](https://huggingface.co/Dragneel/ticket-classification-v1): DistilBERT ticket classifier for four support categories.
- [whisper-small-nepali-openslr](https://huggingface.co/Dragneel/whisper-small-nepali-openslr): A separately published Whisper Small OpenSLR checkpoint.
- [whisper-medium-nepali-openslr](https://huggingface.co/Dragneel/whisper-medium-nepali-openslr): Whisper Medium (769M) fine-tuned on OpenSLR 54.
- [whisper-large-v3-nepali-openslr](https://huggingface.co/Dragneel/whisper-large-v3-nepali-openslr): Whisper Large-v3 (1.55B) fine-tuned on OpenSLR 54.
- [whisper-medium-nepali-openslr-ct2](https://huggingface.co/Dragneel/whisper-medium-nepali-openslr-ct2): INT8 CTranslate2 conversion for faster-whisper inference.
- [nepali-vits-tts](https://huggingface.co/Dragneel/nepali-vits-tts): Nepali VITS synthesis trained on OpenSLR 43; 100k-step checkpoint recommended.
- [nepali-vits2-tts](https://huggingface.co/Dragneel/nepali-vits2-tts): Experimental 54k-step Nepali VITS2 comparison checkpoint.

### Hugging Face Spaces

- [Recon](https://huggingface.co/spaces/Dragneel/Recon): Streamlit novel recommendation interface.
- [webnovel-recommend](https://huggingface.co/spaces/Dragneel/webnovel-recommend): Web novel recommendation demo.
- [TinyLlama](https://huggingface.co/spaces/Dragneel/TinyLlama): FastAPI language-model API with question and streaming endpoints.
- [qwen_space](https://huggingface.co/spaces/Dragneel/qwen_space): Qwen 2.5 chat interface using an Ollama backend.
- [untold](https://huggingface.co/spaces/Dragneel/untold): Novel chapter scraping and translation interface.
- [loca-misc](https://huggingface.co/spaces/Dragneel/loca-misc): Gradio message reporting interface.
- [test_test](https://huggingface.co/spaces/Dragneel/test_test): Gradio manga OCR translation experiment.
- [Manga_OCR](https://huggingface.co/spaces/Dragneel/Manga_OCR): FastAPI manga image and PDF translation interface.
- [Local_Files](https://huggingface.co/spaces/Dragneel/Local_Files): FastAPI service for creating, reading, editing, and deleting JSON files.
- [Video-Maker](https://huggingface.co/spaces/Dragneel/Video-Maker): Image and audio to 720p MP4 with thumbnail output.
- [Whispher-Medium-Nepali-CT2](https://huggingface.co/spaces/Dragneel/Whispher-Medium-Nepali-CT2): Nepali Whisper Medium transcription demo with microphone and file input.
- [Kokoro-TTS](https://huggingface.co/spaces/Dragneel/Kokoro-TTS): Hosted Kokoro TTS interface with voice selection and streaming.
- [nepali-tts](https://huggingface.co/spaces/Dragneel/nepali-tts): Nepali VITS and experimental VITS2 speech synthesis demo.

### GitHub repositories

- [dragneel2074](https://github.com/dragneel2074/dragneel2074): GitHub profile README.
- [Write4me](https://github.com/dragneel2074/Write4me): Flutter writing assistant with local and cloud models, document retrieval, OCR, and image generation.
- [css-selectors](https://github.com/dragneel2074/css-selectors): Python scraper, CSS selector configuration, and novel/manga trend data.
- [Llama-Flutter](https://github.com/dragneel2074/Llama-Flutter): Android Flutter plugin for GGUF inference through llama.cpp.
- [login_logout_app](https://github.com/dragneel2074/login_logout_app): Flutter login and registration screens; repository has a starter README.
- [dragneel2074.github.io](https://github.com/dragneel2074/dragneel2074.github.io): This portfolio website, built with Jekyll.
- [ANN-RNN-CNN-From-Scratch](https://github.com/dragneel2074/ANN-RNN-CNN-From-Scratch): ANN, RNN, and CNN implementation notebooks.
- [ChatMobileLLM](https://github.com/dragneel2074/ChatMobileLLM): Mobile LLM chat project; README is a Flutter starter template.
- [Video-Generator-ffmpeg](https://github.com/dragneel2074/Video-Generator-ffmpeg): Browser-based image and audio to MP4 conversion using FFmpeg.wasm.
- [untold_url_automate](https://github.com/dragneel2074/untold_url_automate): Novel automation repository; no README.
- [gibl_hackathon](https://github.com/dragneel2074/gibl_hackathon): Empty repository at review time.
- [ollama-web-search](https://github.com/dragneel2074/ollama-web-search): Recipe question answering with FAISS, Ollama, and Jina web search.
- [Bubble](https://github.com/dragneel2074/Bubble): FastAPI manga OCR and translation service.
- [Bank-Data-Aider](https://github.com/dragneel2074/Bank-Data-Aider): FastAPI transaction-data analysis and visualization application.
- [Clustering-Algorithms](https://github.com/dragneel2074/Clustering-Algorithms): Customer-data clustering comparisons.
- [Advanced-RAG-System](https://github.com/dragneel2074/Advanced-RAG-System): Document RAG with OCR, Chroma, Ollama, MongoDB, and Neo4j.
- [flask-app](https://github.com/dragneel2074/flask-app): A demonstration website proxy built with Flask.
- [Web-Novels-Dataset](https://github.com/dragneel2074/Web-Novels-Dataset): Web novel data scraped from multiple novel websites.
- [Generatepress-Webnovel-Theme](https://github.com/dragneel2074/Generatepress-Webnovel-Theme): Empty repository at review time; description proposes a web novel theme.
- [Deploy-TinyLlama](https://github.com/dragneel2074/Deploy-TinyLlama): Empty repository at review time.
- [RAG_LlamaIndex_Qdrant](https://github.com/dragneel2074/RAG_LlamaIndex_Qdrant): CLI document chatbot with LlamaIndex, Gemini, and in-memory Qdrant.
- [bloc_app_test](https://github.com/dragneel2074/bloc_app_test): Flutter connectivity-state experiment using BLoC.
- [keyword-extraction](https://github.com/dragneel2074/keyword-extraction): Keyword extraction repository; no README.
- [CodSoft-Projects](https://github.com/dragneel2074/CodSoft-Projects): Machine learning internship tasks for classification and prediction.
- [Chat_with_pdf_using_gemini_api](https://github.com/dragneel2074/Chat_with_pdf_using_gemini_api): Basic PDF RAG with Gemini, LangChain, and LlamaIndex.
- [Flutter-Image-Generator-App](https://github.com/dragneel2074/Flutter-Image-Generator-App): Flutter text-to-image app using Cloudflare Stable Diffusion XL.
- [Chat-With-Website-Using-Langchain](https://github.com/dragneel2074/Chat-With-Website-Using-Langchain): Website content question answering with LangChain.
- [Nepali-langugage-Sentiment-Analysis](https://github.com/dragneel2074/Nepali-langugage-Sentiment-Analysis): Streamlit Nepali sentiment classification app.
- [sentiment-analysis-reddit-novel](https://github.com/dragneel2074/sentiment-analysis-reddit-novel): Reddit novel sentiment experiment; README has a screenshot only.
- [novel_recom](https://github.com/dragneel2074/novel_recom): Flask content-based novel recommender.
- [search_apilist](https://github.com/dragneel2074/search_apilist): Flutter API search project; README is a starter template.
- [weather_app_bloc](https://github.com/dragneel2074/weather_app_bloc): Flutter weather app with BLoC state management; starter README.
