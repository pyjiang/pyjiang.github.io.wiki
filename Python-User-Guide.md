## Environment setup (For Python)

While we normally use conda to set up the environment with a YAML file, here we need to use mamba as the environment manager to set up. 

Here is the detailed link for support:

[Environment Setup Guide](https://asurc.atlassian.net/wiki/spaces/KESC/pages/1914667538/Managing+Python+Modules+Through+the+Mamba+Environment+Manager)

- You can create different mamba environments for different python versions, and install dependent packages under specific a python version. You need to activate the environment every time before you perform any analysis. 

- Say you want to create a mamba environment for python 3.3, use
`conda create -y --name py33 python==3.3.0`

- To load the above-created environment, use 
`source activate py33` (or more generally: `source activate <envname>`)

- Use `source deactivate` to leave the current environment.

However, if you are using a YAML file to set up your environment, I strongly recommend you not to follow the instructions from the link but directly use the command line:
`conda env create -n <envname> -f <filename>`

While setting up your environment, you can use `-h` frequently to see the guides to remove, update, create, list packages, and etc.

## Jupiter environment setup(for Python)
https://asurc.atlassian.net/wiki/spaces/KESC/pages/1915224178/Preparing+Python+Environments+for+Jupyter