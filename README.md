# GURA: GRU Unit for Recognizing Affect

> [!IMPORTANT]
> **GURA is retired.** It has been replaced by
> [sentiment-bundle-benchmark](https://github.com/NatLee/sentiment-bundle-benchmark), which compares
> today's approaches (TF-IDF, sentence embeddings, fine-tuned ModernBERT and DeBERTa-v3, a local LLM) on
> the same datasets with fixed splits and seeds, and explains what was wrong with the numbers below.
> The dataset links still work:
> [MyAnimeList Comment Dataset on Kaggle](https://www.kaggle.com/datasets/natlee/myanimelist-comment-dataset) and
> [sentiment-classification-dataset-bundle on Hugging Face](https://huggingface.co/datasets/NatLee/sentiment-classification-dataset-bundle).
> This repository stays online, read-only, for reference.

GURA, short for GRU Unit for Recognizing Affect, is a small sentiment classification model built from a `Bidirectional GRU` and `Self-attention`. It reads a sentence or a review and says whether it is positive or negative.

It started as a sample project for the [MyAnimeList comment dataset](https://www.kaggle.com/datasets/natlee/myanimelist-comment-dataset): what do people really think of an anime, going by what they write? It was also trained on five classic English datasets.

<p align="center">
  <img src="docs/images/model.png" alt="The GURA model, layer by layer" width="440">
</p>

## Results

Loss and accuracy while training on each dataset:

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/model-anime.png" alt="Training and validation loss and accuracy per epoch on the MyAnimeList reviews" width="100%">
      <br><b>Anime</b>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/model-imdb.png" alt="Training and validation loss and accuracy per epoch on IMDB" width="100%">
      <br><b>IMDB</b>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/model-mpqa.png" alt="Training and validation loss and accuracy per epoch on MPQA" width="100%">
      <br><b>MPQA</b>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/model-mr.png" alt="Training and validation loss and accuracy per epoch on MR" width="100%">
      <br><b>MR</b>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/model-sst2.png" alt="Training and validation loss and accuracy per epoch on SST2" width="100%">
      <br><b>SST2</b>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/model-subj.png" alt="Training and validation loss and accuracy per epoch on SUBJ" width="100%">
      <br><b>SUBJ</b>
    </td>
  </tr>
</table>

These are validation curves from the original project. For numbers you can compare, use [sentiment-bundle-benchmark](https://github.com/NatLee/sentiment-bundle-benchmark).

## Running the old code

You need Docker and [git-lfs](https://git-lfs.com). The code reads the 2023 files of the dataset bundle. The bundle has since been rebuilt in another format, so check out the old revision:

```bash
git clone https://github.com/NatLee/gura-gru-unit-for-recognizing-affect.git
cd gura-gru-unit-for-recognizing-affect

git lfs install
rm -r data
git clone https://huggingface.co/datasets/NatLee/sentiment-classification-dataset-bundle data
git -C data checkout d1d7692228acbde386a054bcff9e3d0bda907fb3

docker-compose build
```

Then [make the tokenizer and train](docs/usage.md#usage).

## Documentation

| Document | What's in it |
|---|---|
| [Usage](docs/usage.md) | Tokenizer, training, auto-training, evaluation |
| [Datasets](docs/datasets.md) | The six datasets and where they come from |
| [Results](docs/results.md) | The training charts at full size, and the machine they were made on |

## Citation

```
N. Lee, "GURA: GRU Unit for Recognizing Affect," GitHub, 2019. [Online]. Available: https://github.com/NatLee/GURA-gru-unit-for-recognizing-affect.
```

## Contributor

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center"><a href="https://github.com/NatLee"><img src="https://avatars.githubusercontent.com/u/10178964?v=3?s=100" width="100px;" alt="Nat Lee"/><br /><sub><b>Nat Lee</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->
