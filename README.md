# Titanic Survival Prediction (Random Forest)

Repositorio con un **baseline** para la competición clásica de Kaggle: *Titanic - Machine Learning from Disaster*.

## Qué incluye
- Notebook reproducible con:
  - Carga de datos portable (Kaggle / Colab / local)
  - EDA rápida (nulos, tipos, gráficos básicos)
  - Preprocesado robusto con `Pipeline` + `ColumnTransformer`
    - Imputación numérica (mediana)
    - Imputación categórica (moda) + `OrdinalEncoder` con categorías desconocidas
  - Entrenamiento + validación rápida (accuracy)
  - Entrenamiento final + generación automática de `submission.csv`

## Estructura
```
.
├─ Titanic_RandomForest_Pipeline.ipynb
├─ requirements.txt
├─ data/
│  └─ .gitkeep
└─ .gitignore
```

## Cómo ejecutar (local)
1. Crea un entorno (opcional):
   - `python -m venv .venv`
   - Activa el entorno
2. Instala dependencias:
   - `pip install -r requirements.txt`
3. Coloca los ficheros en `data/`:
   - `data/train.csv`
   - `data/test.csv`
4. Abre el notebook y ejecútalo de arriba abajo.

## Cómo ejecutar (Kaggle)
- Sube el notebook a Kaggle y ejecútalo. Detectará automáticamente las rutas:
  - `/kaggle/input/titanic/train.csv`
  - `/kaggle/input/titanic/test.csv`

## Output
- Se genera un fichero `submission.csv` (PassengerId, Survived) listo para subir a Kaggle.

## Próximos pasos (ideas)
- Feature engineering: `Title` (desde Name), `FamilySize`, bins de `Age`, etc.
- Ajuste de hiperparámetros (RandomizedSearchCV / GridSearchCV)
- Validación cruzada
