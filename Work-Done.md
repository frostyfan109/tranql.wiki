# Search
- Doesn't unhighlight
- Not full-width
- Edge predicate
- Update GitHub pages find tool/help in TranQL website

# Functions
- [Functions Examples](https://frostyfan109.github.io/tranql/examples.html#functions)

# Jupyter Integration
- [Notebook](https://nbviewer.jupyter.org/github/frostyfan109/TranQL-Jupyter/blob/master/test_notebooks/Demo%20Notebook.ipynb)
- TranQL Magic
- Mock/query option
- Graph Visualization
- Tabular Visualization
- Histogram/statistical visualization
- Pandas
- Operators
- [NetComp distance operators + Add to main notebook](https://nbviewer.jupyter.org/github/frostyfan109/TranQL-Jupyter/blob/master/test_notebooks/test_netcomp.ipynb)

# Feature Selection Pipeline
## Query Aggregator Tool
- document query sets, etc
- [Query sets directory](https://github.com/frostyfan109/tranql-gnn/tree/master/tranql_stellargraph/data/query_sets)
- [Response sets directory](https://github.com/frostyfan109/tranql-gnn/tree/master/tranql_stellargraph/data/response_sets)
- [Query set runner](https://github.com/frostyfan109/tranql-gnn/tree/master/tranql_stellargraph/data/data_collector.py)
  * in `/tranql_stellargraph` run `python data/data_collector.py` optional argument `--remake`
- [Building model with response set](https://github.com/frostyfan109/tranql-gnn/blob/master/tranql_stellargraph/run_response_set.py)
```
# in /tranql_stellargraph
python run_response_set.py --source airway_lung_disease.yaml --model build_complex.py --output my_model
python
from tensorflow import keras

my_model = keras.models.load_model("my_model")
my_model.predict(...)
```
  * class that loads original data set and dumped model so that predictions can be made
  * how to do `model.predict`

# GNNs
- Spektral/**StellarGraph**
- [Results Spreadsheet](https://docs.google.com/presentation/d/1yFRacmzesClkUtWIppCHO5vrRQW2tDv5oCkeamvE6tI)
| loss | bin_acc | val_loss | val_bin_acc |
| 1 | 2 | 3 | 4 |
- [ComplEx Notebook](https://nbviewer.jupyter.org/github/frostyfan109/tranql-gnn/blob/master/tranql_stellargraph/notebooks/ComplEx.ipynb)
- [GCN Notebook (and ComplEx)](https://nbviewer.jupyter.org/github/frostyfan109/tranql-gnn/blob/master/tranql_stellargraph/notebooks/Validating%20Results.ipynb)
- Query sets & response sets & spreadsheet


# Documentation
- [GitHub Pages](https://frostyfan109.github.io/tranql/)
- [Sphinx](https://github.com/frostyfan109/TranQL-Jupyter/tree/master/sphinx-api-doc)
## Generation
### GitHub Pages
- Automatically updates after pushing to repo
- Uses "just the docs" for Jekyll
- After merging, go to repository settings->GitHub Pages->source. Set branch="master" and directory="/docs"

### Sphinx
- In /sphinx-api-doc
- Run `make html`
- Builds to `/sphinx-api-doc/build/html`
- Then can go to `/sphinx-api-doc/build/html/index.html`