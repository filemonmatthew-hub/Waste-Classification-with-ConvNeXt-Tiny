# Waste Classification with ConvNeXt-Tiny

Classifies waste into five categories (`organik`, `recycle`, `non_recycle`, `medical`, `hazardous`) from camera images, with a correction feature so wrong predictions can be used for retraining.

## Files
- `Klasifikasi_Sampah_ConvNeXt_web.ipynb`: dataset preparation, training, evaluation, camera demo, ONNX export (Google Colab, T4 GPU)
- `index.html`: web app that runs the model in the browser (ONNX Runtime Web)

## Dataset
- [TrashBox](https://github.com/nikhilvenkatkumsetty/TrashBox)
- [Garbage Classification (12 classes)](https://www.kaggle.com/datasets/mostafaabla/garbage-classification)

The mapping of source folders to the five classes is our own.

## Result
95% accuracy on 1,431 validation images. The validation set was also used to select the best epoch, and there is no separate test set.

## Web app
The model file `model.onnx` is not included. Export it from the notebook (Sel 10) and put it next to `index.html`, or select it from the page.
