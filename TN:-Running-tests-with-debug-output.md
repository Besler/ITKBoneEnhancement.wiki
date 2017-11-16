If you run tests normally and they fail:
```bash
cd Build
ctest
```
You will get very uninformative errors. To get informative errors, run with `--output-on-failure` flag
```bash
ctest --output-on-failure
```
