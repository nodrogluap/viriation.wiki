This tutorial will guide you through adapting the viriation program for any virus of your choice. The process primarily involves fine-tuning BERT and gradient boosting models to suit your specific needs.

# Installation
Follow steps 1, 2, 3, and 5 of the [installation guide](https://github.com/davidhy8/viriation/wiki/Installation-Guide) to setup the program. 

Visit the notebook [`notebook/tutorial.ipynb`](https://github.com/nodrogluap/viriation/blob/35c43c3b9f174bbebe9f97298861edb465d3c0a2/notebooks/tutorial.ipynb) for complete details.

# Modify models
The current PubMedBERT model is specifically trained to identify text chunks discussing SARS-CoV-2 mutations, so it will not flag texts reporting mutations from other viruses. To adapt the BERT model for your virus of interest, we recommend following the same procedure we used to train our PubMedBERT model, as outlined in `notebook/train.ipynb`. You can find detailed instructions [here](https://github.com/nodrogluap/viriation/wiki/Model-Training-for-COVID%E2%80%9019).

## Fine-tune BERT model
If a database of mutations is not available for your virus of interest, you may need to manually prepare data to train the BERT model. In our study on SARS-CoV-2, we used 300 positive and 300 negative examples of literature (publications, preprints, and grey literature) reporting SARS-CoV-2 mutations. We recommend preparing a similar amount of data for your virus if possible. If very few relevant publications are available for your virus, it may be useful to use our pre-trained SARS-CoV-2 model as a base model and fine-tune it with the limited data you have.

The second step in training the BERT model involves fine-tuning it with annotated text chunks, each containing 512 tokens. This process of data annotation is made easy with the notebook `notebook/dataset_labeller.ipynb`, which reads a dataframe containing columns for DOI and text (the full document) and splits the document into chunks for labeling in the command line. In the SARS-CoV-2 study, approximately 100 text chunks were annotated.

## Fine-tune gradient boosting model
The gradient boosting model was originally trained to assess the positional importance of each text chunk within a paper when predicting the paper's overall relevance. Since positional information in literature (e.g., abstracts, conclusions) typically remains consistent, fine-tuning the gradient boosting model is optional. If you choose to fine-tune it, refer to `notebook/train.ipynb` and `notebook/lightGBM_train.ipynb` for guidance. Note that the original model was trained using over 10,000 text chunks from 600 papers.

# Refactor program for virus
## Literature scraping
The web-scraping program was originally designed to capture new literature on SARS-CoV-2. To collect papers discussing your virus of interest, you will need to update the search terms in `run.sh` and `app/scripts/scrape_papers.py`.