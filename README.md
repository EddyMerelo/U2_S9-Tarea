Título: U2_S9:Tarea

Resumen: Práctica que complementa la investigación sobre herramientas para evaluar modelos, precision, recall, F1-Score y AUC ROC. 
Descarga el dataset breast_cancer de scikitlearn.datasets.

Estructura: Contiene ocho celdas para ejecutar dividido, dos celdas generan imágenes, la primera imagen que se genera es una
matriz de confusión, la segunda es una curva de ROC. En la primera celda el dataset se divide en datos de entrenamiento y en datos de prueba
con train_test_split. La segunda celda es un pipeline. 

Ejecución: Secuencial.

Metodología: No se aplican técnicas de limpieza o imputación de valores, para asegurar su reproducibilidad se utiliza random_state en 42, el pipeline 
escala los valores con StandardScaler y crea la regresión logística, la validación cruzada utiliza k=5 y k=10 para evaluar que cambios tiene
a mayor iteraciones. Los hiperparámetros utilizados son log_rec__c para controlar que tanto se castiga la magnitud de los coeficientes para evitar
posible sobreajuste, log_reg__penalty define penalización por Ridge o por Lasso l1 y l2 y log_reg__solver minimiza la función de costo para encontrar
los pesos del modelo, liblinear optimiza por coordenadas y saga da descenso de gradiente con reducción de varianza, ambos soportan L1 y L2.

Conclusiones: El principal hallazgo de el dataset gira en torno a que los mejores resultados están en los umbrales 0.5 y 0.6, equilibra precision, recall
y F1 Score a su vez disminuye los falsos positivos.
