# data_science

Repozytorium do nauki analizy danych w Pythonie: podstaw NumPy i algebry liniowej na przykładach w notebookach Jupyter.

## Uruchomienie notebooków

Z katalogu repozytorium utwórz środowisko, zainstaluj Jupyter i NumPy, a następnie otwórz notebooki:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyter numpy
jupyter notebook
```

W interfejsie Jupyter wybierz notebook i uruchamiaj komórki po kolei.

## Notebooki

- [`intro.ipynb`](intro.ipynb) — notebook startowy, który wypisuje powitanie i sprawdza, że środowisko Jupyter działa.
- [`algebra_liniowa.ipynb`](algebra_liniowa.ipynb) — liczy wektory, normę wektora i iloczyn macierzy w NumPy.
- [`numpy/numpy.ipynb`](numpy/numpy.ipynb) — wprowadza tablice NumPy: tworzenie, typy i kształty, działania, liczby losowe, agregacje oraz indeksowanie.
