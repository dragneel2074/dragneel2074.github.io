# Maintaining the portfolio

The homepage is `_pages/about.md`; the categorized project directory is
`_pages/portfolio.html`. Both use `_layouts/portfolio-page.html` and
`assets/css/portfolio.css`. Older project notes remain in `_portfolio/` at
their original URLs.

Edit `_data/projects.yml` to add or reorder cards. Each entry has a title,
category, description, links, and a `featured` flag. Featured cards appear on the
homepage. Supported categories are `speech`, `mobile`, `retrieval`, and
`language`. `_data/project_directory.yml` contains the selected public
inventory displayed in expandable groups. Projects removed at the owner's request
are omitted from both the cards and directory. See `PROJECT_REVIEW.md` for source
notes and the complete review. Internal links should start with `/`; templates apply the site's
base URL automatically.

Navigation lives in `_data/navigation.yml`. Identity, contact details, and
profile handles live in `_config.yml`.

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

Check both `/` and `/portfolio/` at desktop and mobile widths before publishing.

## Profile review — October 14, 2026

The selection was checked against the public GitHub repository list and
[Hugging Face profile](https://huggingface.co/Dragneel). Projects with unclear
repository descriptions were not assigned speculative features. No download
counts, star counts, or benchmark claims are displayed.

Suggested follow-up improvements to the profiles:

- Pin Llama-Flutter and the document chatbot on GitHub, and Nepali TTS and
  Whisper on Hugging Face, so visitors see the same focus as the website.
- Add concise repository descriptions and topics to the projects you want
  visitors to explore. Several public repositories currently lack descriptions.
- Fix the example model ID in the
  [Whisper small model card](https://huggingface.co/Dragneel/whisper-small-nepali):
  its usage snippet references `fnawaraj/whisper-small-nepali-openslr` rather
  than the model hosted under your account. Confirm intended provenance and
  attribution before editing it.
- Fix the placeholder clone URL in the
  [document chatbot README](https://github.com/dragneel2074/RAG_LlamaIndex_Qdrant).
- Review the pinned Kokoro TTS Space, which showed a build error during review.
  Space status can change; the portfolio does not promise an always-on demo.

The [VITS model card](https://huggingface.co/Dragneel/nepali-vits-tts)
recommends VITS1 for inference; the
[VITS2 card](https://huggingface.co/Dragneel/nepali-vits2-tts) labels that
checkpoint experimental. The portfolio preserves this distinction.

These profile suggestions are documented only; remote profiles were not edited.
