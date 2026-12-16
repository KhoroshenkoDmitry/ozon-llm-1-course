# Семинар по теме "Мультимодальные LLM"

1. Toy-пример работы SVD-разложения на задаче линейной регрессии.
2. Пример дообучения VLM при помощи LoRA-адаптера.

Примененный датасет: 
https://huggingface.co/datasets/merve/vqav2-small

Для скачивания датасета и установки зависимостей можно использовать uv.
Чтобы скачать датасет:
```
uv tool install hf
hf download merve/vqav2-small --repo-type=dataset
```

Для установки зависимостей:
```
uv init 
source .venv/bin/activate
uv pip install torch==2.4.1 torchvision==0.19.1 numpy==2.2.6 datasets==5.2.0
uv pip install transformers==5.14.1 peft==0.22.0 "huggingface_hub==1.33.0"
```
либо воспользоваться `uv add`

Далее выполняйте ячейки по порядку.
Семинар воспроизводился локально на Macbook Pro M4 Pro (24 гб. ОЗУ), поэтому при наличии cuda следует заменить `mps` на `cuda` в соответствующих ячейках.
