# Aamzon-Deals

Django deal-scraping application that collects product offers from Slickdeals and displays saved results through a template-based frontend. Built as a university project using Django, Requests, Beautiful Soup, and SQLite.

## Features

- Extract deal titles, prices, stores, ratings, images, and source links.
- Store collected offers in the Django `Products` model.
- Render saved offers through the product listing page.

## Project structure

- `scrapper/` — models, views, routes, and database migrations.
- `templates/` — listing and shared page templates.
- `static/` — styles and images.
- `db.sqlite3` — supplied development database.

## Technology

Python and Django.

## Local setup

The supplied archive is incomplete: `manage.py` references `amznDeals.settings`, but the `amznDeals` package is absent. Restore the original settings, URL configuration, and WSGI/ASGI entry points before running.

Create a virtual environment, install `requirements.txt`, configure the restored settings, and run Django migrations before starting the development server. The supplied dependencies are unpinned; validate compatible versions in your development environment.

`db.sqlite3` is included as requested. It contains existing Django authentication and session records; treat it as a legacy development dataset, not a production database.

## Deployment

A server capable of running Python/Django is required. GitHub Pages cannot execute this application.

## Repository contents

Source files and supplied assets are retained. Generated build output and Python caches are excluded. Keep private credentials in local environment configuration.

## License

No project license was supplied. Review ownership and third-party asset licenses before redistribution.
