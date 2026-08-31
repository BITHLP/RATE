Official repository of **"Beyond Literal Mapping: Benchmarking and Improving Non-Literal Translation Evaluation"**
[![arXiv](https://img.shields.io/badge/arXiv-2601.07338-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.07338)

## 🌟 The MENT Dataset
We introduce **MENT** (<u>M</u>eta-<u>E</u>valuation dataset of <u>N</u>on-Literal <u>T</u>ranslation), a human-annotated meta-evaluation dataset to systematically assess MT evaluation metrics. 

Download: You can download the dataset from [![HuggingFace](https://img.shields.io/badge/HuggingFace-MENT-ffd700?logo=huggingface&logoColor=yellow)](https://huggingface.co/datasets/yztian/MENT).

<p align="center"> <img src="assets/data.png" width="800">

## 📊 Meta-Evaluation on Non-Literal Translation Content
Our comprehensive meta-evaluation reveals the unreliability of MT metrics on non-literal content. Traditional metrics are fundamentally limited by the lack of deep semantic understanding, while LLM-as-a-Judge paradigms are hindered by the static knowledge cutoff and inherent score inconsistency.

<p align="center"> <img src="assets/figure1.png" width="400">

The scripts of meta-evaluation are based on [MT-Metrics-Eval (MTME)](https://github.com/google-research/mt-metrics-eval). All scripts are located in `meta_eval/`.

## 🚀 The RATE Evaluation Framework
We explore the agentic MT evaluation framework **RATE** (<u>R</u>eflective <u>A</u>gentic <u>T</u>ranslation <u>E</u>valuation), architected around a centralized Core Agent, and orchestrates three functional sub-agents: the Evaluation Agent for pointwise assessment, the Search Agent for online knowledge retrieval, and the Comparison Agent for calibration by pairwise evaluation.

<p align="center"> <img src="assets/rate-framework.png" width="300">

The core implementation of the framework is located at `agentic/` directory.

# Citation

If you find our work helpful, we would greatly appreciate it if you could cite our paper:

```bibtex
@inproceedings{tian-etal-2026-beyond,
    title = "Beyond Literal Mapping: Benchmarking and Improving Non-Literal Translation Evaluation",
    author = "Tian, Yanzhi  and
      Wang, Cunxiang  and
      Liu, Zeming  and
      Huang, Heyan  and
      Yu, Wenbo  and
      Song, Dawei  and
      Tang, Jie  and
      Guo, Yuhang",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Proceedings of the 64th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-long.205/",
    doi = "10.18653/v1/2026.acl-long.205",
    pages = "4490--4524",
    ISBN = "979-8-89176-390-6",
    abstract = "Large Language Models (LLMs) have significantly advanced Machine Translation (MT), applying them to linguistically complex domains-such as Social Network Services, literature etc. In these scenarios, translations often require handling non-literal expressions, leading to the inaccuracy of MT metrics. To systematically investigate the reliability of MT metrics, we first curate a meta-evaluation dataset focused on non-literal translations, namely MENT. MENT encompasses four non-literal translation domains and features source sentences paired with translations from diverse MT systems, with 7,530 human-annotated scores on translation quality. Experimental results reveal the inaccuracies of traditional MT metrics and the limitations of LLM-as-a-Judge, particularly the knowledge cutoff and score inconsistency problem. To mitigate these limitations, we propose RATE, a novel agentic translation evaluation framework, centered by a reflective Core Agent that dynamically invokes specialized sub-agents. Experimental results indicate the efficacy of RATE, achieving an improvement of at least 3.2 points in combined system- and segment-level correlation with human judgments compared with current methods. Further experiments demonstrate the robustness of RATE to general-domain MT evaluation. Code and dataset are available at: \url{https://github.com/BITHLP/RATE}."
}
```
