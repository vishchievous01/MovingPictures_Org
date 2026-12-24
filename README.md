# Moving Pictures

A Django project for exploring movie, series and celebrity page layouts.

## Where to start

[Application routes](moving_pictures_org_App/urls.py) map each layout to a [view](moving_pictures_org_App/views.py). Start here when a page is missing or renders the wrong template. The presence of a route does not establish that the page uses live data.

## Local preview

Use Python 3.11 in an isolated development environment. From the repository root, create a virtual environment and activate it with the command for your shell.

```sh
python -m venv .venv
# bash
source .venv/bin/activate
# Windows PowerShell users can instead run .\.venv\Scripts\Activate.ps1
python -m pip install "Django~=5.1.6" djangorestframework Pillow
python manage.py check
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

The dependency list is inferred from project settings and imports. It has no lockfile. Keep this historical development setup local. Review secrets and update dependencies before any deployment.

## Check the result

Use [localhost](http://127.0.0.1:8000/). Compare `/movieGrid/` with `/movieList/`, then visit `/celebrityGrid01/` and `/seriesSingle/`. Check that the templates load and inspect missing static assets in the browser network panel.

If Django reports missing tables, inspect `python manage.py showmigrations` and confirm you are using the intended database before changing it.
