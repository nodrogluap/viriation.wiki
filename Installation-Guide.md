Running Viriation requires installing various dependencies, both for Viriation itself and for the submodules it utilizes. As a result, multiple environments need to be set up.

# Prerequisites
Before you start, ensure you have the following installed on your machine:
- [Python 3.11.5](https://www.python.org/downloads/)
- [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) (Anaconda or Miniconda)
- [Git](https://git-scm.com/downloads)
- [pip](https://pip.pypa.io/en/stable/installation/)
  
Optional:
- [Virtual Environment](https://docs.python.org/3/library/venv.html) for isolating dependencies

# Step 1: Clone the repository
Open your terminal and run the following command to clone the project repository:
```bash
git clone https://github.com/davidhy8/viriation.git --recursive
cd viriation
```

# Step 2: Set up environments
Create Conda environment for submodule dependencies and python virtual environment for viriation:

### BERN2 environment
```
# Install torch with conda (please check your CUDA version)
conda create -n bern2 python=3.7
conda activate bern2
conda install pytorch==1.9.0 cudatoolkit=10.2 -c pytorch
conda install faiss-gpu libfaiss-avx2 -c conda-forge

# Check if cuda is available
python -c "import torch;print(torch.cuda.is_available())"

# Install BERN2
cd submodules/BERN2
pip install -r requirements.txt
```

In order to run BERN2, you will also need to run:
```
wget http://nlp.dmis.korea.edu/projects/bern2-sung-et-al-2022/resources_v1.1.b.tar.gz
tar -zxvf resources_v1.1.b.tar.gz
md5sum resources_v1.1.b.tar.gz
# make sure the md5sum is 'c0db4e303d1ccf6bf56b42eda2fe05d0'
rm -rf resources_v1.1.b.tar.gz

# (For Linux Users) install CRF 
cd resources/GNormPlusJava
tar -zxvf CRF++-0.58.tar.gz
mv CRF++-0.58 CRF
cd CRF
./configure --prefix="$HOME"
make
make install
cd ../../..

# (For Windows Users) install CRF 
cd resources/GNormPlusJava
unzip -zxvf CRF++-0.58.zip
mv CRF++-0.58 CRF
cd ../..
```
### Auto-Corpus environment
```
conda create -n autocorpus python=3.8.19
cd submodules/autocorpus
conda activate autocorpus
pip install .
```
You might get an error here ModuleNotFoundError: No module named 'skbuild' if you do then run
```
$ pip install --upgrade pip
```

### Viriation environment
```
# Goto base directory
cd ../../
conda env create --name viriation --file=viriation.yaml
conda activate viriation
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Next, run pokay to load the current annotations we have available. Afterward, you will need to verify that submodules/pokay/output.json has no issues.
```
# Load pokay
cd submodules/pokay
perl text2ui VOCs.tab data/literature/NC_045512/ html/ output.json
```

# Step 3: Download pre-trained model
Download this [folder](https://drive.google.com/drive/folders/1qW7AAjQoAgopW4FVELnfDyCa_Y9Olv7l?usp=sharing) and put it inside `models/`

# Step 4: Setup directory
This includes creating the necessary directories and downloading pre-trained PubMedBERT models
```
bash setup.sh
```

# Step 5: Running the program
To run the program, you need to specify the date range that you would like to study. Replace the `$start` and `$end` (format=YYYY-MM-DD)
```
bash run.sh -s $start -e $end
```