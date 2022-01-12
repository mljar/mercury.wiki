
You can find an example repository at [https://github.com/pplonski/mercury_demo_1](https://github.com/pplonski/mercury_demo_1).

## Setup Heroku account and CLI 

In this guide, we assume that you have a Heroku account and Heroku CLI. 

- Heroku signup [page](https://signup.heroku.com/)
- Heroku command-line interface (CLI) installation [docs](https://devcenter.heroku.com/articles/heroku-cli)

In this guide, we will use **free** dyno. 

Please go to your project's directory and login to Heroku:

```
heroku login
```

Then, please create a new Heroku app:

```
heroku create your_app_name
```

If you can also run `heroku create` and the Heroku service will create some random name for you. Please remember the URL of your app. You can open it by running:

```
heroku open
```

## Prepare the notebook

The first step is to install Mercury:

```
pip install -U mljar-mercury
``` 

Please create the `requirements.txt` file and add there the `mljar-mercury` package and all packages needed by your notebooks.

The next step is to create a YAML config in your notebook ([docs](https://github.com/mljar/mercury#convert-notebook-to-web-app-with-yaml) about YAML construction). You can use the following command to observe how the notebook app will look like in the Mercury:

```
mercury watch <path_to_your_notebook>
```

You can see the Mercury running at `http://127.0.0.1:8000`.

## Prepare the `.env` file

Please add the `.env` file in your main directory. The example content:

```
DEBUG=True
SERVE_STATIC=True
ALLOWED_HOSTS=mercury-demo-1.heroku.com
```

Please set `ALLOWED_HOSTS` to your server IP address or your domain address, you can define multiple hosts, that are comma-separated (without spaces).



## Additional packages

We will need last additional package: `gunicorn`. It will be used to serve django endpoints. Please add `gunicorn` in your `requirements.txt`.