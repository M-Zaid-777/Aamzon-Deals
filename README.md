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

The supplied archive is missing the `amznDeals` package. `manage.py` refers to `amznDeals.settings`, but the settings and project entry points are not included. Restore the original settings, URL configuration, and WSGI or ASGI files before trying to run the site.

After restoring those files, create a virtual environment, install the packages in `requirements.txt`, run the migrations, and start Django's development server. The dependency versions are not pinned, so check compatibility when installing them.

The supplied SQLite database contains existing Django user and session records. It is included as requested and should be treated as a development database.

## Hosting

This application needs a host that can run Django. GitHub Pages only serves static files and cannot run the Python application.

## License

No license file was included with the project. Confirm ownership and asset permissions before redistributing it.
