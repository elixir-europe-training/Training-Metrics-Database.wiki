## Deployment guide
There is a cron job pulling in the latest changes in the `main` branch each morning. In the case of migration conflicts, manual intervention would be required.

1. Log into the machine.
2. Pull in the latest changes from this repository. This is the time to make any changes to the data files to the `raw-metrics-data` folder. The `example-data` subfolder actually contains all the events, as exported from the TMD in production, parsed through a script (Brane).
3. Set up the environment files `.env` and `postgres/.env` by copying from the `.default` files provided.
4. Run `docker compose up`. 
4. Run `docker compose exec tango python manage.py load_data`.

## Data migration

There is a script to extract data from the old database in the `data_migration` folder, though insertion has to be done manually for now.

## Maintenance guide

This project aims to use few dependencies to reduce the maintenance overhead.

**Django**

* [Release notes](https://docs.djangoproject.com/en/4.2/releases/)
* [Upgrade Django ](https://docs.djangoproject.com/en/4.2/howto/upgrade-version/)

**Dash**

* [Django Plotly Dash documentation](https://readthedocs.org/projects/django-plotly-dash/)

**Bootstrap**

The Bootstrap framework is used in this project via CDN.

## User management guide
There are three types of users currently supported by Tango

- **Administrators/maintainers:** They have the responsibility of statically defining the users' accounts as pairs of usernames and passwords. Currently, this must be implemented manually by the administrator (e.g. through a script) and it is planned to stay this way until external authentication mechanisms are implemented, as discussed in https://github.com/elixir-europe-training/ELIXIR-TrP-Training-Metrics-Database-Tango/issues/13
- **Users:** These are the user accounts that are created for each ELIXIR Node, by the administrator.
- **Anonymous:** These correspond to all guests visiting Tango

## Data model overview
- Questions with free text answers were removed
- Created and Modified fields were put on top of each table
- Obsolete questions (Excelerate WP related, for instance) were removed
