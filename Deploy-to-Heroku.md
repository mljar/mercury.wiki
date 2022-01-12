## Prepare the notebook

First step is to install Mercury:

```
pip install -U mljar-mercury
``` 

Please create the `requirements.txt` file and add there the `mljar-mercury` package and all packages needed by your notebooks.

The next step is to create a YAML config in your notebook. You can use the following command to observe how the notebook app will look like in the Mercury:

```
mercury watch <path_to_your_notebook>
```

You can see the Mercury running at `http://127.0.0.1:8000`.

You can find an example repository at [https://github.com/pplonski/mercury_demo_1](https://github.com/pplonski/mercury_demo_1).