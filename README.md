# Aamzon Deals

A small Django project that gathers product offers from Slickdeals and displays the saved results in a web page. It was built as a university project with Python, Django, Requests, Beautiful Soup, and SQLite.

## What it does

- Collects deal titles, prices, stores, ratings, images, and source links.
- Saves offers through the `Products` model.
- Displays saved offers with the supplied page templates.
- Tries to fetch and parse the current Slickdeals results when the homepage is requested. This depends on network access and the page markup staying compatible with the scraper.

## Project files

- `scrapper/` contains the models, views, routes, and migrations.
- `templates/` contains the listing page and shared templates.
- `static/` contains the styles and images.
- `db.sqlite3` is the development database supplied with the project.

## Run it locally

The supplied archive is missing the `amznDeals` package, so `manage.py` cannot load `amznDeals.settings`. Restore the Django project package or recreate the settings and root URL configuration. Register `scrapper` as an installed app, include `scrapper.urls` at the root, and configure Django to use `templates/`, `static/`, and SQLite.

After restoring the project package, activate a Python virtual environment and run these commands:

```sh
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/`. The dependencies in `requirements.txt` do not pin versions.

The supplied SQLite database contains existing Django user and session records. It is included as requested and should be treated as a development database.

## Known limitations

The homepage refreshes offers during the page request. Live refresh still needs a corrected search URL and handling for missing fields or an unavailable Slickdeals response. Until that work is done, a refresh failure can also prevent the saved list from rendering.

## Hosting

This application needs a host that can run Django. GitHub Pages only serves static files and cannot run the Python application.

## License

No license file was included with the project. Confirm ownership and asset permissions before redistributing it.
