# Kaizen Theme Search and Department Recommendation

A Streamlit application for finding related process-improvement themes and identifying departments associated with them.

The search module normalises text, builds unigram and bigram TF-IDF features, ranks themes by cosine similarity and filters results by a configurable threshold. Recommendations are taken from matching theme records and deduplicated.

**Contents:** [Run](#run) · [Structure](#structure)

## Run

```bash
python -m pip install -c constraints-ci.txt -r requirements.txt
streamlit run app.py
```

The default dataset is synthetic. To use another approved dataset, set `KAIZEN_DATA_PATH` to a CSV or Excel file containing the columns `Theme Title`, `Dept` and `Recommended Departments`.

## Structure

- [app.py](app.py): Streamlit interface
- [recommendation.py](recommendation.py): text search and recommendation logic
- [data/demo.csv](data/demo.csv): synthetic example
- [tests/](tests/): unit and Streamlit integration tests

```bash
python -m unittest discover -s tests -v
```

The original workplace data is excluded from the current checkout. Use only authorised, non-sensitive records. Recommendations retrieve historical associations rather than predict optimal department assignments.
