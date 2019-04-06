+ No Continuous integration (yet).

+ Install the testing libraries
```
pip install pytest-cov
pip install coverage
pip install coverage-badge
```

+ Run the tests:
```
pytest
```

+ Run the test and generate the coverage report and update the badge:
```
pytest --cov --cov-report html
coverage html
open htmlcov/index.html
coverage-badge -f -o coverage.svg  # optional to update the coverage badge
```