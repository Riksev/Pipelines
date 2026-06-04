# Augmented dog-example DreamBooth LoRA demo dataset

Цей Kaggle-ready dataset створено на основі публічного демонстраційного dataset `diffusers/dog-example`.

Він містить 20 зображень, отриманих із 5 оригінальних фото через легкі deterministic augmentations:

- оригінальне зображення
- горизонтальне віддзеркалення
- невеликий поворот + легка зміна яскравості
- невеликий поворот у протилежний бік + легка зміна контрасту

Рекомендовані значення для DreamBooth LoRA:

```python
UNIQUE_TOKEN = "sks"
CLASS_NOUN = "dog"
INSTANCE_PROMPT = "a photo of sks dog"
INSTANCE_DIR = "/kaggle/input/<your-kaggle-dataset-name>/images"
```

Це навчальний демонстраційний dataset. Augmented images не замінюють реальні нові фото об'єкта. Для фінальної студентської роботи краще використовувати 10-20 реальних фото одного безпечного неособистого об'єкта.
