# Augmented dog-example DreamBooth LoRA demo dataset

This Kaggle-ready dataset is derived from the public `diffusers/dog-example` DreamBooth demo dataset.

It contains 20 images generated from the 5 original images by mild deterministic augmentations:

- original image
- horizontal mirror
- small positive rotation + mild brightness change
- small negative rotation + mild contrast change

Recommended DreamBooth LoRA settings:

```python
UNIQUE_TOKEN = "sks"
CLASS_NOUN = "dog"
INSTANCE_PROMPT = "a photo of sks dog"
INSTANCE_DIR = "/kaggle/input/<your-kaggle-dataset-name>/images"
```

This dataset is intended for educational demonstration only. Augmented images are not equivalent to real new photos of the subject. For final student work, use 10-20 real photos of one safe non-personal object.
