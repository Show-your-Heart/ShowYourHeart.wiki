# Create db dump and restore it locally

## Create db dump

1. Access to the server:

```
ssh <user>@46.225.106.239 -p36120
```

2. Change to the `django` user:

```
sudo su - django
```

3. Go to project folder
```
cd ShowYourHeart/docker
```

4. Create the dump:

```
docker exec "showyourheart-db" pg_dump -U "showyourheart" "showyourheart" > "showyourheart-$(date +"%d-%m-%y").sql"
```


## Restore backup locally

1. Open a terminal locally and copy the dump from the server

```
scp -P 36120 <user>@46.225.106.239:/home/django/ShowYourHeart/docker/file-name.sql .    
```

2. Stop the Django app container and start the db container:

```
docker stop showyourheart-app
docker start showyourheart-db
```

3. Drop the database:

```
docker exec <docker-db-container> dropdb -U <db-user> <db-name>
```

4. Create the new DB:

```
docker exec <docker-db-container> createdb -U <db-user> <db-name>
```

5. Restore the dump in the new DB. 

```
cat /home/user/file-name.sql | docker exec -i <docker-db-container> psql -U <db-user> <db-name>
```

6.Make sure you have the right variables set in your .env file.
```
DB_USER=<db-user>
DB_NAME=<db-name>
DB_HOST=<docker-db-container>
```

7. Start the Django app and db container:

```
docker compose up --build
```

Your database should be restored correctly. Make sure you have the right variables set in your .env file.

---

# Indicators

## JS expressions that add logic to indicators

The current implementation of indicators make use of JS expressions to handle the logic between indicators. For example, if we want to show or hide an indicator based on the answer of an other we will use the `condition` field and an expression such as `q0001 == 1`. 

There are **3 fields that enable logic between indicators**:
- Condition
- Validation
- Formula (for indirect indicators)

    Important: currently there are no js keywords supported other than the operators. Therefore you cannot use `true`, `if`, etc. in your expressions.

There are indicators that group a collection of values (lists or tables), e.g. gender indicators. This indicators relay in one or two *group* which are formed by items. When we want to make use of a specific value of a group indicator we'll have to use the unique suffix that group item has. As an example if we want to get the women's value for a n indicator we can use an expression such as: `q0002_women > q0002_men`. Suffixes are unique, user defined and associated with a group item on creation.

`_total`: the total suffix is reserved and can be used automatically with any group indicator, it'll add all the values of the indicator.

## Indicators with options

Indicators that make use of options can have a single answer or multiple ones based on its options. The first ones store the id of the option selected, the second ones store a array of ids separated by "|". 

In the front-end the value of the html option element is also the option id but the value tracked by the js librery stores an object containing both the option id and the value asigned to it to be able to load values in expressions. To allow this beahvior, an array of objects with option id and value are prepared in the MethodFillMixin.

The load of values in indicators with options is handled by the "loadIndicatorResult" which will load the value field of the option in case of single-response answers or an array of the values of each option in case of multiple answers. Therefore in case we want to check for a value in a multiple answers indicator we'll have to use js expressions such as: `q0002.find(v => v == 5)`. This feature needs testing yet and keywords have to be added to the parser to avoid errors derived from trying to find an indicator with code "find". Also an error should be raised when a code contains js keywords. 

## Group indicators (lists and tables)

Group indicators allow to group related (and otherwise repetitive) indicators in a one. In order to create a group indicator you have to mark the `Is group indicator?` option and assign an existing Group to the indicator.

Currently the only types that are supported for group indicators are: `String`, `Integer` and `Decimal`

### Features and limitations

The current implementation group related values under one indicator. This design decision has several outcomes:

PROs:

- The implementation is simple.
- The UX integration is smooth, list and tables can be generated with a few clicks. 
- Targeted dependencies can be configured, you can create a second indicator that uses a specific value of a list or table.
- A keyword `total` is defined to access list, table rows and table column, totals, e.g. `q0024_mad_total` for a table row or column, `q0013_total` for a list. 

CONs:

- The indicator is no longer the smallest structure since we can find complex indicators.
- Targeted validation is not posible, you cannot add individual validation to each group item.
- Validation is triggered only for the last item edited


Pending features:

- Add support for column-independant units, validation, condition, formula and indicator type

--- 

# Development notes

There are several technical considerations that have been taken into account for some frontend features. The purpose of this document is to justify some decisions in order to clarify the meaning of some implementations and ease the change of them without unexpected side-effects.

## Method fields related scripts

### Loading Alpine data structures and stores

We have to make sure that Alpine data structures and stores get initialized once Alpine is ready. When we use HTMX and Alpine is already initialized we can manually define our Alpine.data() or Alpine.store() but if Alpine is not initialized we'll have to use the event listener `alpine:init`.

### Loading Alpine stores data

The scripts:

- indicatorsStore.js
- surveyStore.js

Define Alpine stores, this scripts need to be initialized after Alpine has initialized and **the initial data is loaded** (the json files that contained the fields initial values, sections data, etc.). This condition has to be met in two different scenarios:

- When the user enters the method fill view, in which case all data is loaded at the same time and therefore we can use an event listener to wait for `alpine:init`.
- When an admin wants to edit a user's survey, in which case the page and alpine is already initialized but its HTMX the library in charge of loading the initial data. In this scenario we have to manually trigger the store init methods or load the data.

### Initializing Flowbite dynamic components loaded with HTMX

When an HTMX request loads flowbite dynamic components like Tabs, we need to trigger Flowbite's init function for such components, as described in this post: 

https://stackoverflow.com/questions/76051980/flowbite-component-not-working-when-loaded-via-htmx-django-project

This will make Flowbite scan the loaded HTML to find new components and create their instances.

In order to do this we can add a script element at the begining of the page with the following code: 

```js
htmx.onLoad(function() {
    initTabs()
    initModals()
    //...
    initiFlowbite() // this would trigger all of the init functions
})
```

# Deploying a new release

1. Update CHANGELOG file usign git-cliff and create a commit in the `develop` branch with conventional commit type "chore"
2. Merge or PR from `develop` to `main` (you can squash commits)
3. Create the release version tag in the main branch by running: `git tag vX.X.X` and `git push origin vX.X.X`
4. Create a new release in Github by going to the (releases page)[https://github.com/Show-your-Heart/ShowYourHeart/releases], add last section of changelog in the description and the version as title. 
4. Deploy `main` branch to prod server (documented in the [ShowYourHeart-inventory repo](https://github.com/Show-your-Heart/ShowYourHeart-inventory) )

