# Setup Guide for GeoAI Training

## Environment Setup

### Option 1: Using pip and virtual environment
```bash
# Create virtual environment
python -m venv geoai-env

# Activate virtual environment
# On Windows:
geoai-env\Scripts\activate
# On macOS/Linux:
source geoai-env/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Option 2: Using conda
```bash
# Create conda environment
conda env create -f environment.yml

# Activate environment
conda activate geoai-training
```

## GPU Setup (Optional but Recommended)

### For NVIDIA GPUs with CUDA support:
```bash
# Install TensorFlow with GPU support
pip install tensorflow[and-cuda]

# Verify GPU availability
python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
```

## Data Setup

The EuroSat dataset will be automatically downloaded when you run the notebook. Ensure you have:
- **Stable internet connection** for initial download (~2GB)
- **Sufficient disk space** (~5GB including extracted data)

## Troubleshooting

### Common Issues:

1. **CUDA/GPU Issues**
   - Ensure NVIDIA drivers are up to date
   - Check CUDA compatibility with TensorFlow version

2. **Memory Issues**
   - Reduce batch size in training configuration
   - Close other applications to free up RAM

3. **Dataset Download Issues**
   - Check internet connection
   - Clear TensorFlow datasets cache: `rm -rf ~/tensorflow_datasets`

4. **Jupyter Kernel Issues**
   - Install ipykernel: `pip install ipykernel`
   - Register kernel: `python -m ipykernel install --user --name geoai-training`
