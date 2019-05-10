Per https://www.zaferarican.com/post/transfer-learning-training-on-jetson-nano-with-pytorch

## Set up virtualenv and virtualenvwrapper

```
apt install virtualenv
apt install virtualenvwrapper
```

Need to log off, log in to make mkvirtualenv accessible.

## Set up system prereqs (per Zafer)

```
apt install python3-pip
apt install libjpeg-dev
```

## Set up specific Python environment

```mkvirtualenv -p /usr/bin/python3 zafer```

## Continue with Zafer

```
pip3 install pillow==5.4.1
pip3 install numpy

# Keep stuff segregated:
mkdir ~/zafer
cd ~/zafer

# Back to canned instructions:
wget https://nvidia.box.com/shared/static/veo87trfaawj5pfwuqvhl6mzc5b55fbj.whl -O torch-1.1.0a0+b457266-cp36-cp36m-linux_aarch64.whl

# Trying to install numpy again here is superfluous...
pip3 install numpy torch-1.1.0a0+b457266-cp36-cp36m-linux_aarch64.whl

# install pytorch
git clone https://github.com/pytorch/vision
cd vision
# didn't do a sudo here, so that it installs in the zafer virtualenv
python3 setup.py install

# ran python3 / import torch / print(torch.cuda.is_available())
# it ran successfully

# Jupyter install
sudo apt install libfreetype6-dev pkg-config libpng-dev
pip3 install jupyter
pip3 install matplotlib

# get data
cd ..
# pwd is now ~/zafer
wget https://download.pytorch.org/tutorial/hymenoptera_data.zip

mkdir data
cd data
unzip ../hymenoptera_data.zip 

# get notebook
cd ..
# pwd is now ~/zafer
wget https://pytorch.org/tutorials/_downloads/62840b1eece760d5e42593187847261f/transfer_learning_tutorial.ipynb

# set up notebook (one time)

# the docs only had -generate-config. needs '--' not '-'
jupyter notebook --generate-config
jupyter notebook password
```
