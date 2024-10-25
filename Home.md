This project combines state-of-the-art BERT models with gradient boosting to monitor the latest scientific publications for discussions on new variants of the virus under study. It identifies, flags, and summarizes mutations and their effects, consolidating the information into a comprehensive summary file.

![Pipeline overview](https://github.com/nodrogluap/viriation/blob/865a914f6bf55aae005dd83dba653b8c4410297b/pipeline.jpg)

# Introduction 
As the viral landscape evolves, keeping up-to-date with the latest mutations and their implications is critical for research and public health. To date, over 600,000 papers discussing COVID-19 have been published, with an additional 100 to 400 papers released daily. This sheer volume of literature highlights the urgent need for an automated solution to efficiently identify and flag relevant studies, ensuring that researchers can stay informed about new viral mutations amidst the overwhelming influx of information. Viriation automates the surveillance of recent publications, identifying and summarizing novel variants and their potential impact on the virus. This repository currently focuses on tracking SARS-CoV-2 variants, but our ultimate goal is to create a versatile framework that can be applied to monitor and analyze variants of any viral type.

## Key Features
- **Automated Literature Retrieval**: Continuously scans and retrieves the latest publications and preprints, ensuring up-to-date content on relevant topics.
- **Paper Classification**: Uses an ensemble model of PubMedBERT and LightGBM to classify full-text biomedical literature based on relevance.
- **Named Entity Recognition**: Automatically extracts critical entities such as genes, diseases, chemicals, species, mutations, cell lines, cell types, DNA, and RNA using neural network-based NER.
- **Interactive Web Interface**: Provides a user-friendly interface to display flagged papers, with discussions on new viral mutations and tools for user annotation and feedback.
- **Comprehensive Mutation Database**: Maintains a living repository of viral mutations and their associated effects, constantly updated with new findings.
- **Self-Training Model**: Continuously improves classification accuracy through self-training, using user annotations and feedback to retrain the ensemble model over time.

# Project structure
```
├── app                                     # Flask interface
│   └── templates         

├── data                                    
│   ├── database                            # User annotations & intermediaries
│   ├── other                               
│   ├── pipeline_data                       # Data input and output for pipeline  
│   ├── pokay                               # Model training data
│   ├── scraper                             # Literature retrieval

├── models                                  # Model checkpoints
│   ├── NeuML
│   ├── chunks-pubmed-bert
│   ├── chunks-pubmed-bert-v2
│   ├── digitalepidemiologylab
│   └── dmis-lab

├── notebooks                               # Jupyter notebooks for explorative tasks
├── scripts                                 # Python scripts for pipeline
├── submodules                           
│   ├── BERN2                               # Named Entity Recognition
│   └── autocorpus                          # File conversions
└── tests                                   # Testing for core functionalities
```

# Model Training
In the Viriation project, our model training process was conducted in two key steps to ensure accurate classification of scientific literature discussing viral mutations. A significant challenge we encountered was the token size limitation of BERT architectures, which restricts the model’s ability to process full-text documents. To address this, we segmented the papers into smaller chunks and performed classification on each chunk before combining the results for an overall prediction.

1. **Fine-Tuning PubMedBERT for Binary Classification:**
We fine-tune the PubMedBERT model to perform binary classification on 512-token chunks that specifically focus on viral mutations within scientific papers. This process uses a dataset called Pokay, which was previously managed and regularly updated by our lab. PubMedBERT, pre-trained on biomedical literature, is particularly well-suited for this task, allowing us to enhance its performance for mutation-specific detection. Each chunk is independently classified, which helps overcome the limitations posed by BERT's token constraint while maintaining a high level of accuracy in identifying relevant content.

2. **Training a Gradient Boosting Model for Paper-Level Classification:**
After chunk-level classification, we use a gradient boosting model with LightGBM to aggregate the results and provide an overall classification of each paper. This model is trained on manually labeled data, where each paper is annotated based on its discussion of viral mutations. By combining predictions from all the chunks, the model delivers a comprehensive assessment, ensuring that even scattered mentions of mutations are captured in the final classification. This two-step process enables us to classify scientific literature more effectively despite the inherent token size constraints of BERT-based models.

# Literature Mining
We conduct a systematic scraping of papers from PubMed, BioRxiv, and MedRxiv using specified key terms. For SARS-CoV-2, we align our search terms with those used by LitCovid to ensure consistency. This page provides an overview of our scraping process and its implementation.

**PubMed Scraping**: PubMed papers are retrieved through a command-line process using the `esearch` tool. This tool incorporates additional logic to batch search results, allowing us to automatically retrieve an arbitrary number of papers without hitting API limits. The output is an XML file that undergoes further processing to extract relevant information.

**BioRxiv & MedRxiv Scraping**: For BioRxiv and MedRxiv, we utilize the `paperscraper` package. This package first downloads comprehensive paper dumps from each repository. It then manually filters these dumps to identify papers relevant to our key terms. The output is a JSONL file, which is subsequently processed to extract and organize the data. For preprints that cannot be directly converted into BioC JSON format using the Rxiv APIs, the submodule, _AutoCorpus_, is used for conversion.

**Customization and Outputs**: Our program allows users to specify custom start and end dates, tailoring the scraping process to their specific needs. The program generates two output files:
1. A dictionary containing the BioC JSON for all scraped papers.
2. A CSV file with metadata for each paper, including the author, publication date, and title.

# Flagging Relevant Literature
**Goal**:

The primary goal of this system is to streamline the process of identifying papers that introduce new viral mutations. By focusing on papers with mutation-specific content, we can stay current with the evolving landscape of viral genomes, ensuring that our analyses and research reflect the most up-to-date information.

The flagging system in our Viriation project is designed to identify scientific papers that introduce new viral mutations. This allows us to stay on top of rapid changes in the virus genome and ensures that the latest mutation data is captured and processed.

**Process Overview:**
1. Chunking the Full-Text Paper: Each full-text scientific paper is divided into smaller segments, or chunks, of 512 tokens. To preserve context, there is a 1-sentence overlap between consecutive chunks. This segmentation is necessary because BERT-based models like PubMedBERT have a token limit and cannot process an entire paper in one go.

2. Classifying Each Chunk Using Fine-Tuned PubMedBERT: After chunking the paper, each individual chunk is classified using a fine-tuned version of PubMedBERT. The model is specifically trained to identify whether a given chunk discusses new viral mutations. PubMedBERT's biomedical specialization helps in capturing even subtle mentions of mutations within the text.

3. Combining Classifications for Overall Paper Prediction: Once all chunks have been classified, the results are combined to provide an overall prediction for the paper. A LightGBM model, trained using gradient boosting, aggregates the chunk-level predictions to determine whether the paper as a whole is relevant (i.e., whether it introduces new mutations).

# Identification and Annotation of Mutations

In the Viriation project, we extract discussions of new viral mutations using Named Entity Recognition (NER) with the BERN2 submodule. This process leverages Bio-LM, as the backbone and incorporates a two-layer Multi-Layer Perceptron (MLP) with ReLU activation as a task-specific layer. The NER functionality is applied only to the segments of text that have been pre-processed and classified as relevant using BERT. This ensures that the focus remains on the most pertinent portions of the text, maximizing both efficiency and precision. Once the model identifies and extracts mutations, a web interface is provided for users to label additional details such as the mutation’s effect (e.g., impact on transmissibility or resistance) and its genomic location.

# Annotation Database
Once users annotate the extracted viral mutations with information regarding their effects and locations, these annotations are saved in a centralized database. This database serves as a living repository, continuously updated to ensure that researchers have access to the most recent and accurate mutation data for the virus of interest.