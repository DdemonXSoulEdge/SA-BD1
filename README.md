# Beisbol regression model

Mejor modelo: RandomForest_best

Uso:
```python
import joblib
model = joblib.load('best_model.joblib')
print(model.predict([[5659]]))
```
