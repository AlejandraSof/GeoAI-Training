# Data Directory

This directory will contain the EuroSat dataset once downloaded.

## Dataset Structure

After running the notebook, you'll see:
```
data/
├── tensorflow_datasets/
│   └── eurosat/
│       ├── rgb/
│       └── all/
└── downloaded/
    └── eurosat_rgb.zip
```

## Dataset Information

- **Source**: Sentinel-2 satellite imagery
- **Total Size**: ~2GB compressed, ~5GB extracted
- **Classes**: 10 land-use categories
- **Images**: 27,000 labeled samples
- **Format**: 64×64 RGB images
- **License**: Creative Commons

## Manual Download (Alternative)

If automatic download fails, you can manually download from:
- **Official source**: https://github.com/phelber/eurosat
- **TensorFlow Datasets**: Will be automatically downloaded when running the notebook

## Note

Large dataset files are excluded from git tracking via .gitignore to keep the repository lightweight.
