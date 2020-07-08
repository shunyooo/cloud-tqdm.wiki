### Generate Build
```bash
python setup.py bdist_wheel
```

### Deploy
```bash
twine upload --repository pypi dist/* --verbose
```

