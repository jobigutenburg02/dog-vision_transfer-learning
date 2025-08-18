# Food Vision Model 🍔🥗

This repo contains the training code and notebook for my Food Vision project.

⚡ Pretrained Model  
Download the fine-tuned EfficientNetB0 model [here](https://drive.google.com/file/d/1SYL5Ddy5OC4hGtKTZWs1rW7eYX-_zaQ8/view?usp=drive_link).

Once downloaded, place it in the `models/` folder before running the notebook:

```python
from tensorflow import keras
model = keras.models.load_model("models/foodvision_model.keras")
```
