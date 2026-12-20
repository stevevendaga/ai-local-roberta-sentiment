# Local AI sentiment analysis with RoBERTa

A device-aware Python notebook runs a RoBERTa sentiment model outside Colab.

[Read the notebook](main.ipynb)

## Try it

Try a mixed review and compare the overall label with the labels of each sentence.

## Setup

Copy `.env.example` to `.env` and fill in HF_TOKEN. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```
