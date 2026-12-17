# solar-storm-dst-forecasting
# Prévision des tempêtes géomagnétiques (Indice Dst)

Mini-projet de séries temporelles comparant **LightGBM** (*lags* temporels) et un réseau récurrent **GRU (PyTorch)** pour prédire l'indice géomagnétique **Dst** à **t + 1h** à partir des données satellites NASA/NOAA (*Solar Wind Dataset*).

* **LightGBM :** RMSE Globale = `4.91 nT` | RMSE Tempêtes (`Dst < -50 nT`) = `18.11 nT`
* **GRU (PyTorch) :** RMSE Globale = `9.23 nT` | RMSE Tempêtes (`Dst < -50 nT`) = `55.35 nT`

Voir le notebook pour le détail du prétraitement, de l'entraînement et des courbes.
