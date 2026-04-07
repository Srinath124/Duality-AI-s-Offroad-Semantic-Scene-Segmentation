# Offroad Segmentation Scripts

Fast segmentation training and inference for the off-road dataset.

## Folder Layout

- `train_segmentation.py` - trains a Custom Efficient UNet model (`OffRoadSegNet`)
- `test_segmentation.py` - loads the trained model and writes predictions
- `app.py` - Streamlit interactive dashboard for testing multiple images and viewing real-time metrics
- `visualize.py` - colorizes grayscale segmentation masks
- `ENV_SETUP/` - Windows batch scripts for environment setup
- `config.py` - Configuration parameters
- `dataset.py` - Dataset loading and augmentations
- `losses.py` - Loss functions
- `metrics.py` - IoU Evaluation metrics
- `model.py` - Model definition (Custom Efficient UNet `OffRoadSegNet`)
- `Offroad_Segmentation_Training_Dataset/` - train and validation data
- `Offroad_Segmentation_testImages/` - test images and masks

## Setup

Run the Windows setup script (which will orchestrate environment creation and package installation):

```bash
ENV_SETUP\setup_env.bat
```

This will run `create_env.bat` first to create the Conda environment, then `install_packages.bat` to install dependencies.

## Train

```bash
python train_segmentation.py
```

Useful options:

```bash
python train_segmentation.py --epochs 10 --batch_size 4 --image_width 384 --image_height 216
```

The trained checkpoints are saved as `offroadnet_best.pth` and `offroadnet_final.pth` by default.

## Dashboard

You can explore your best saved models interactively via the built-in Streamlit dashboard. It features live multi-file image upload processing alongside visual logging from the recent offline training stats.

```bash
streamlit run app.py
```

## Test

```bash
python test_segmentation.py --model_path models\offroadnet_best.pth
```

## Visualize Masks

Colorize grayscale segmentation masks with the class-aware palette:

```bash
python visualize.py path\to\masks
```

Options:

```bash
python visualize.py path\to\masks --output_folder path\to\output --use_random_colors
```

This writes colorized masks to `colorized/` subfolder by default, or to your specified output folder.

## Notes

- Training and testing both use the same raw-mask class mapping.
- The current default training resolution is smaller than the original data to keep training faster.

## Outputs and Results

The most recent training run achieved the following results on the validation set:

- **Best Validation IoU**: 0.5249
- **Total Epochs**: 60

**Training Curve Summary (Last Epochs)**:
```text
  Ep       Loss     ValIoU           LR
----------------------------------------
...
  58     0.3853     0.5234     3.74e-06
  59     0.3850     0.5249     1.68e-06
  60     0.3858     0.5246     1.00e-06
```

Detailed metrics and generated training plots are collected in the `train_stats/` folder:
- `evaluation_metrics.txt`: Full epoch-by-epoch loss and mIoU tracking.
- `training_curves.png`: Loss and metrics progression plotted vs. epochs.
"# Duality-AI-s-Offroad-Semantic-Scene-Segmentation"
