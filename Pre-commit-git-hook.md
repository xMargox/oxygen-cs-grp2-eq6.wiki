---
<div style="text-align: justify">

## Pre-commit git hook

1. **Static code analysis** : We choose to work with Linter for our static code analysis. 

2. **Black** : We are working with Black to format our code automaticly before a commit.

3. **Tests** : we used python unittest to run our code before every commit. If a test doesn't pass, we cancel the build and the commit.

```python pre-commit 
#!/bin/sh

# Install project dependencies
pip install --no-cache-dir pylint black

# Run tests
python -m unittest discover -s test
test_exit_code=$?
if [ $test_exit_code -ne 0 ]; then
  echo "Tests failed. Aborting commit."
  exit $test_exit_code
fi

# Run Pylint for static code analysis
pylint src

# Run Black for code formatting
black src

exit 0
```

---
</div>