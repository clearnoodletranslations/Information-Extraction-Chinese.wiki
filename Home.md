# Setup

## Requirements

* Python3.11 (Highest version the Tensorflow supports for now.)
* Tensorflow
* Scikit-learn
* Jieba

```
pipenv install -r requirements.txt
```
This will generate Pipfile.

## Troubleshooting

### jieba
```
ERROR: Failed building wheel for jieba
```
```
pipenv run pip install --upgrade pip setuptools wheel
pipenv run pip install jieba

```