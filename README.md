# Language models for linguistic research

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25212024.svg)](https://doi.org/10.5281/zenodo.25212024)

**C-LaBL Methods Workshop** · [Center for Language, Brain & Learning (C-LaBL)](https://en.uit.no/research/clabl), **UiT The Arctic University of Norway, Tromsø** · Tuesday 20 and Thursday 22 October 2026  
Taught by [Lisa Bylinina](https://bylinina.github.io) (Utrecht University)

Slides, Google Colab notebooks and reading lists for a two-day workshop on language models in linguistic research: what these models are and how they learn, which measures you can take from them (surprisal, entropy, minimal-pair preferences, attributions, similarity of hidden states), how to train small models on controlled input, and how to look inside a model.

**Who it is for.** Researchers and students in psycholinguistics, theoretical linguistics, language acquisition and multilingualism, and neighbouring fields such as psychology, who want to use language models in their own work. No background in machine learning is assumed, and you don't need to know Python: all notebooks run in the browser and are filled in through forms. The first practical also comes in an R version.

## Schedule and materials

Each session is a lecture followed, after coffee, by a hands-on practical in Google Colab. To run a notebook, open it and choose **File → Save a copy in Drive**, then work in your copy.

### Day 1 · Tuesday 20 October · Room U06, Nedre Lysthus

| Time | Session | Materials |
|---|---|---|
| 10:00–10:50 | **Lecture:** LLM anatomy and computation: tokens, probabilities, attention, decoding | [Slides](https://docs.google.com/presentation/d/18EjiQ3Q95rrcwtfLRTsic0BgHEVNBNwecFZuTvbXR5E/edit?usp=sharing) · [PDF](slides/lecture1_llm_anatomy_and_computation.pdf) |
| 11:05–12:00 | **Practical 1:** Language models up close: tokens, probabilities, surprisal | [Notebook](https://colab.research.google.com/drive/15pMrcr9aITF3wIolI6N0RMB9KcDd_TaU?usp=sharing) · [R version](https://colab.research.google.com/drive/1rwPdTQMDvfN_4N8S4QHfduX4qLvSfG7P?usp=sharing) · [.ipynb](notebooks/practical1_language_models_up_close.ipynb) · [R .ipynb](notebooks/practical1_language_models_up_close_R.ipynb) |
| 13:00–13:50 | **Lecture:** Training and post-training: training objective, loss, data and scale; evaluation | [Slides](https://docs.google.com/presentation/d/1IONS_Z85dJ4osFSgYW51RFecN9V9B0Av6ksrJq_zcfU/edit?usp=sharing) · [PDF](slides/lecture2_training_and_post-training.pdf) |
| 14:05–15:00 | **Practical 2:** Watch a model learn, then test it: a tiny GPT, minimal pairs | [Notebook](https://colab.research.google.com/drive/1po-O-olZlpcCI72MNbh1R3la7GrX8DNR?usp=sharing) · [.ipynb](notebooks/practical2_watch_a_model_learn.ipynb) |

### Day 2 · Thursday 22 October · Room 2.072, ILP building

| Time | Session | Materials |
|---|---|---|
| 10:00–10:50 | **Lecture:** Models as learners: input, controlled rearing, grounding | [Slides](https://docs.google.com/presentation/d/1Ov44Y3gPWT0BVax5FG5wc1vxbtd_rJnXqKh6OEOkIwA/edit?usp=sharing) · [PDF](slides/lecture3_models_as_learners.pdf) |
| 11:05–12:00 | **Practical 3:** Controlled rearing with tiny models: word order, first language | [Notebook](https://colab.research.google.com/drive/1GhoGQAQI_ktxzxZr_v9jKSJXXcTMkf-O?usp=sharing) · [.ipynb](notebooks/practical3_controlled_rearing.ipynb) |
| 13:00–13:50 | **Lecture:** Opening the black box: entropy, attribution, probing, similarity | [Slides](https://docs.google.com/presentation/d/18Oha_la639PtLh-gJ8srRIZmJeTqQxfMMrlptFICJFQ/edit?usp=sharing) · [PDF](slides/lecture4_opening_the_black_box.pdf) |
| 14:05–15:00 | **Practical 4:** Entropy, attribution, probing, similarity across languages | [Notebook](https://colab.research.google.com/drive/1axpAG9R5EPWDjpq7jfZmHu3fxMv9e7wk?usp=sharing) · [.ipynb](notebooks/practical4_entropy_attribution_probing_similarity.ipynb) |

Coffee 10:50–11:05 and 13:50–14:05; lunch 12:00–13:00. Both days are also streamed on Teams.

**Reading lists:** [Day 1](reading/day1.md) · [Day 2](reading/day2.md). Each of them starts with a short list of what to read first, followed by every source cited on the slides and in the notebooks, by topic.

## Before the workshop

Nothing needs installing: everything runs in the browser, in Google Colab.

1. **Google account.** Sign in at [colab.research.google.com](https://colab.research.google.com). A personal Google account works best; a university one only if your university allows Colab.
2. **Hugging Face account and token.** Create a free account at [huggingface.co/join](https://huggingface.co/join), then a token of type *Read* at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens). In Colab, save it as a secret (key icon in the left sidebar) named `HF_TOKEN`, and switch on *Notebook access*. Downloads also work without a token, but anonymous downloads are rate-limited, which a whole room on one network can run into.
3. **API keys.** Optional parts of the notebooks ask chat models through the OpenAI and Anthropic APIs. Workshop participants get short-lived keys in the Teams channel; save them as the Colab secrets `OPENAI_API_KEY` and `ANTHROPIC_API_KEY`. Never paste a key into a notebook cell.
4. **Teams.** Workshop participants: join the workshop's Teams channel. Links, keys and questions go there.
5. **Your own data (optional).** To get the surprisal of your own stimuli in practical 1, save them as a CSV file in the format described in [data/README.md](data/README.md).

## About the workshop

Language models are appearing more and more often in experimental and theoretical linguistics, as a source of estimates for psycholinguistic measures, and increasingly as objects of study in their own right. The first part of this workshop covers what these models actually are: how transformers are built, what happens during training and what the training objective optimises for, and how scale, architecture and training data shape the behaviour we observe. No background in machine learning is assumed. Alongside the large models that get most of the attention, we will look at small ones trained on developmentally plausible amounts of text, and at multilingual models — often the more useful instruments for linguistic research, and small enough to run and intervene on.

The second part turns to research practice. We will go through the measures that can be extracted from a model, how to obtain them and how they can be used, working through concrete cases from recent research with an emphasis on methods. We will view language models as learners with controllable linguistic and extralinguistic experience. This allows us to design targeted manipulations of the learning environment — remove a construction from the input, change word order, add or withhold visual grounding — and observe the consequences. This raises the question of observation: how to measure, in a faithful and interpretable way, what a model has learned about language as a result of training — by probing its internal representations, and by modelling its behaviour as a function of its experience. Examining those representations also gives us a way to quantify language similarity on different levels.

The practical sessions run in the browser, with no local installation, and are set up to be as compatible as possible with already existing workflows; no prior experience with Python is required. Participants are welcome to bring their own questions and data.

## How to cite

If you use or adapt these materials in your research or teaching, please cite them:

> Bylinina, L. (2026). *Language models for linguistic research: Materials for the C-LaBL Methods Workshop*. UiT The Arctic University of Norway, Tromsø, 20 and 22 October 2026. https://github.com/bylinina/c-labl-methods-workshop

```bibtex
@misc{bylinina2026lmling,
  author       = {Bylinina, Lisa},
  title        = {Language models for linguistic research: Materials for the {C-LaBL} Methods Workshop},
  year         = {2026},
  howpublished = {\url{https://github.com/bylinina/c-labl-methods-workshop}},
  note         = {Course materials. UiT The Arctic University of Norway, Troms{\o}, 20 and 22 October 2026}
}
```

GitHub's **Cite this repository** button (from [`CITATION.cff`](CITATION.cff)) gives the same entry in APA and BibTeX. Please also cite the papers, datasets and tools each notebook uses: they are listed at the end of every notebook and in the reading lists.

## Contact

Lisa Bylinina · [bylinina.github.io](https://bylinina.github.io) · bylinina@gmail.com

## Repository structure

```
README.md      this page: who it is for, schedule with slides and notebooks, setup, how to cite
CITATION.cff   citation metadata (GitHub's "Cite this repository")
LICENSE        MIT License, for the code
LICENSE-CONTENT.md   CC BY 4.0, for the slides, text and reading lists
slides/        PDF copies of the four lectures
notebooks/     copies of the five Colab notebooks (.ipynb), as taught
reading/       reading lists, one per day
data/          the stimulus file format for your own data, with a small example file
```

The Colab links in the schedule point to the live notebooks and slides. The copies in `slides/` and `notebooks/` are snapshots of the versions taught in Tromsø, so that the materials stay available and citable if a link changes.

## License

The code in the notebooks is released under the [MIT License](LICENSE). The slides, the text of the notebooks, the reading lists and this README are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CONTENT.md): you may reuse and adapt them, also in your own teaching, as long as you credit the source (see *How to cite*). Figures and other material from other authors that appear on the slides remain under their own licenses.
