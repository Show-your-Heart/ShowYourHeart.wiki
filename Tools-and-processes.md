# Development set-up

The instructions for setting up a development environment are described in the app's [README](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/README.md#local-environment-setup-for-development).

# Necessary steps when pulling an updated version in your development environment

When you pull new changes, they'll often come with changes in the database structure, the environment settings, the Docker image and/or the python dependencies.

These are the steps to make sure you can run the app correctly again:

## Update the .env

It's not common that updating the .env is needed, and it will help everyone for whoever publishes a change affecting the .env to remind the rest of the team.
Nonetheless, check if there's any change in the `.env.example` file and update accordingly.

## Delete the Postgres container so the database will be recreated

Prior to deploying the app in production we'll keep resetting the migration files by deleting them and running `makemigrations`.
That will let us reach 1.0.0 with every app having only the `0001_initial` migration plus any manually written data migration.
This reset is often done at the end of a development iteration, but it can happen in the middle of it, i.e. when 2 developers change the databases and then need to merge their changes.

For that reason, just running `migrate` might not work.

In `/docker` folder, first remove the docker containers:

`docker compose down`

Then re-start them, which normally is...

`docker compose up`

...but you'd rather re-build the docker image first, as explained in the next point.

## Re-build the Docker image

If any change was made to the `Dockerfile` file or in the project's dependencies (which are in `pyproject.toml`), you need to either first build the image again with `docker build`, or directly from the docker compose command, with:

`docker compose up --build`

The build process will also run `npm install`. Please read the [Dockerfile](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/docker/Dockerfile) for more information.

## Run migrations and other start-up commands

Now you can connect to the container's shell and run

`python manage.py migrate`

Within the migrations that will run, some are data migrations, and one of them (`0002_data_superuser.py`) will create an initial superuser using the `SUPERUSER_EMAIL` and `SUPERUSER_PASSWORD` settings, as explained [here](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/README.md#commands).

After that you might want to populate your database with some sample data and users.

The command for it is:

`python manage.py loaddevdata`

Check the [Commands](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/README.md#commands) documentation to learn more about it.

# Steps when finishing an iteration

## Preparations before sending the PR for review

These steps are meant for the developer who is going to create the PR and send it for review.

### Make the Selenium tests

In most situations it's not practical to update the Selenium test during the development of the iteration, as it's time consuming and very prone to be redone as the iteration development progresses.

When no more changes are expect to happen in the interface, it's time to update them.

Remember that when a feature is very complex to test by navigating with Selenium, it's probably worth doing it with unit tests instead. Please include documentation in the Selenium test explaining these cases to make it clear that is not covered there intentionally.

### Reset migrations

#### When the project is not yet in 1.0.0 (or not in production)

All the apps will have to include only one automatic migration, the `0001_initial.py` one (in some situations, apps might have multiple `initial` migrations; this is still correct).

After that, each app might have their data migrations, like `0002_data_superuser.py` and so one. It's correct that data migrations are separated in different files for a better separation of concerns.

An easy way to see if new migrations were generated during the iteration is to create the PR and check the changed files.

To re-generate them you need to temporarily move the data migrations to another folder, delete all the automatically generated ones (including the initial migrations), then run `makemigrations`, and then put the data migrations back in their place.


#### When the project is already in production

The goal is that every iteration adds a maximum of 1 new automatic migration to each app. During the development is Ok (and desirable) to keep running `makemigrations` and generate a new migration file for every change you make. But at this step of the process all newly created migrations will have to be deleted and recreated again, being very careful to not delete manually created data migrations in the process.

### Check that it works with `DEBUG` disabled

Before disabling the `DEBUG` setting you need to run the `collectstatic` command in the container's shell.

After that, change the setting and re-run the docker containers.

If you skip the `collectstatic` step, when the app starts up it will try (more precisely: the Whitenoise library will try) to find every static file referenced in any template using the `static` template tag, and if the file does not exist in the collected statics folder, it will crash.

A common crash is that even after having done the `collectstatic` Whitenoise is missing some file. That means that there's a file wrongly referenced in some template using the `static` tag. Note that if the HTML is commented out with `<!--`, any `static` file referenced in it needs to actually exist in the `assets` folder (so the `collectstatic` will copy it to the "statics" folder).

### Update translations

First, generate the .po files as explained [here](https://github.com/Show-your-Heart/ShowYourHeart?tab=readme-ov-file#translations).

After that, the PR review process must include a check on the .po changes, to identify possible problems like strings not in english, very similar strings that should be the same, typos, etc.

Then the developers might be able to translate the strings to catalan and spanish if necessary, but an external collaborator will be needed for the rest of the languages.

**To do**: define the steps to send the files for translation when it's decided who's in charge of that.

### Check format, linting and tests

Github itself will alert when the code doesn't pass the linting or formatting check, but the github action is not running tests for now.
Until we automate that too, make sure tests are passing manually. Here's the [documentation](https://github.com/Show-your-Heart/ShowYourHeart?tab=readme-ov-file#testing).

### Send the PR for review

**To do**: there's a proposal for cleaning up the commit history before sending the PR for review. Pending to define the steps and commands to do so.

**To do**: we'll need a template for the description of the PRs. This template should include a list of steps for the developers to check before sending it.

The github notification for the person assigned to review the PR might get lost among the potentially high volume of github notifications received. Please make sure that they get actually notified of the pending PR review.

## Once the PR is approved

### Generate the new version and tag/release

**To do**: we know we'll use semantic versioning, but it's pending to write here the 

### Update the pre-production environment and send it to the product owner

For now, Codi Cooperatiu is in charge of that, although the goal is to have a system that lets people from the different contributing cooperatives to update it by themselves.
Until then, notify Codi Cooperatiu about the new release and they'll take care of it.

# Development manual

This project is based on the [Codi Cooperatiu's Django's boilerplate](https://github.com/codicoop/boilerplate_django), which includes some libraries, classes, commands, etc. to speed up the project set-up and development.

At the beginning of the development, this [demo app](https://github.com/codicoop/boilerplate_django/tree/develop/src/apps/demo) can be helpful to find examples to follow. Once the Show Your Heart app development advances, look for examples in the app itself.

## Working with models

Most of the models have to extend `project.models.BaseModel`.

The fields are declared as usual, but when rendering them in forms it's using [this library](https://github.com/codicoop/codi-cooperatiu-internal-tools) that replaces the renderization with a custom one in which we use Tailwind and the FlowBite components library to make them beautiful and extend functionality. More information about these technologies in the app's README.

The way codi-cooperatiu-internal-tools replaces the form's renderization is by monkey patching, please check its documentation and code.

**To do**: document the process of extending codi-cooperatiu-internal-tools field declarations to modify their CSS classes or behavior.


## Registering models in the admin panel

For those models using `BaseModel`, extend `project.admin.ModelAdmin`. Check `project.admin.ModelAdminMixin` to see the features that come with it.

## User roles and permissions approach

Superuser accounts are reserved for developers. That way we can include sections in the admin panel that could be dangerous for users to change and protect data that we are setting programmatically. i.e. the user Groups.

We (developers) want to make sure that we can design the user roles by creating specific user groups (which triggered in the post migration signal in `apps.users.signals.py`).
Therefore, **any change in the permission Groups needs to be included in this script**. Check the file for more information about how to do it.

Meaning that **permission groups should never be edited in the admin panel in production**, and outside production it only make sense doing it temporarily for testing purposes.

For that reason it's not a good practice to use the superuser account when developing. Instead, you must use each of the different user roles to make sure that your changes will work fine for each or them. That's the main reason the `loaddevdata` command creates an Administrator user.

**Whenever a new user role is needed, you must edit the `loaddevdata` command to include it.**

## Working with templates

Normally in Django projects the templates are stored in each app's folder. Instead of that, we're centralizing all the templates in the `src/templates` folder.
Inside this folder, please create sub-folders for each app, section, components, etc. to keep it well organized.

