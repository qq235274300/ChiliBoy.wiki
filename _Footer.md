conda create --name SD-lcm-tpupython=3.10
conda activate SD-lcm-tpu
pip install -U pip

# Install SD-lcm-tpu
pip install git+https://github.com/ZillaRU/SD-lcm-tpu

# Install requirements
pip install -r requirements.txt