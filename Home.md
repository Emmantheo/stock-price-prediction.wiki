Welcome to the stock-price-prediction wiki!

# Running the project for the first time

# Pre-requisites
1. Install [VSCode](https://code.visualstudio.com/download) and get it running on your machine

2. Install [Docker](https://docs.docker.com/get-docker/) on your machine

# Getting started
1. Clone the repo and open it in VSCode.

2. Open the terminal in VSCode and make sure that you are in the folder: stock-price-prediction

3. Create a new python environment to host the project.
   
   _*conda create -n stock-price-prediction python==3.10.9 -y*_

4. Activate your conda environment
   
   *conda activate stock-price-prediction*
``<span id="copy-text"<conda activate stock-price-prediction>/span>``
``<button onclick="copyToClipboard()">Copy</button>``

``<script>``
``function copyToClipboard() {``
  ``const text = document.getElementById('copy-text').innerText;``
  ``const textarea = document.createElement('textarea');``
  ``textarea.value = text;``
  ``document.body.appendChild(textarea);``
  ``textarea.select();``
  ``document.execCommand('copy');``
  ``document.body.removeChild(textarea);``
``}``
``</script>``


5. Since this is a kedro project, the first thing you will need to do is install kedro in your environment.
   
   *pip install kedro*

   The first time you do this, you may get some error messages about missing packages. This is expected, do not worry about them, the next step will 
   install them.

6. Now that you have installed kedro, you must install all the project dependencies.
   
   *pip install -r src/requirements.txt*

7. Before building the dockerfile run 
   
   *pip install kedro-docker*

8. Initiate docker to have dockerignore and other docker files
    
   *kedro docker init*

9. Create the data preprocessing and data science pipelines by running the following
    
    data preprocessing pipeline: 
    
    *kedro pipeline create data_preprocessing* 
    
    data science: 
    
    *kedro pipeline create data_science*

10. Now time to build the dockerfile
    
    *kedro docker build*

11. After builidng the dockerfile, you can now migrate to the container by running
    
    *docker run -it stock-price-prediction bash*

12. To run the entire project after completing the whole task, run
    
    *kedro run*

13. Visualize your pipeline with the following
    
    *kedro viz*






