# Training model
## training.py
Change hyperparameters and training config in class ModelConfig  
Calculations will be computed on CPU
## Weights
All weights must be at weights folder  
mask_rcnn_coco.h5 can be downloaded here: https://github.com/matterport/Mask_RCNN/releases/download/v2.0/mask_rcnn_coco.h5  
trained weights will be saved in weights folder too
# Preprocessing
Extract dataset in Pascal VOC format in train folder and run preprocess.py so as it was correctly structured for model
# Metrics
## metrics.py
change CLASS_NAMES in order to edit output class names  
to add another metric add:  
- "metric"_list to class in __init__ method  
- method to calculate metric  
- method to add info about each object to "metric"_list  
- add generate method to generate_metrics and to visualize_data  
## Visualization
Put images to images folder and then just run metrics.py  