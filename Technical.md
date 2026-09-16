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

    Important: currently there are no js keywords supported other than symbol operators and this custom keywords: `val`, `true`, `false`, `and`, `AND`, `&&`, `or`, `OR`, `||`, `null`. Therefore you cannot use other keywords like `if`, `else`, etc. in your expressions.

## In-survey indicators update lifecycle

When a user is filling a survey indicators have to be updated in real time since there are internal dependencies configured with the expressions (condition, formula, validation), therefore surveys state-machines. ShowYourHeart handles this process with the following steps:

1. Update user-edited indicator
2. Update indicator dependencies
    2.1 Recursive search of dependencies
    2.2 Creation of update queue
    2.3 Sorting of queue taking into account dependencies between indicators
    2.4 Process update one by one

On the one hand this strategy has one big benefit, it eliminates duplicated calculations when updating dependencies making the update very quick and resource efficient.

On the other hand, the sorting process is non-trivial since there might be deep dependencies between indicators. ShowYourHeart only takes into account first level dependencies, **deep dependencies are not supported**. In theory, deep dependencies might lead to unexpected results since the sorting algorithm might update an indicator before one of its deep dependencies has been updated, providing an incorrect value to the rest of the queue. Please contact us if you find such a scenario or have an alternative approach.

Its also worth noting, **ShowYourHeart will warn admins if first-level dependency circles are created but not if this happens with higher levels of depth** (e.g. i-003 depends on i-002 which depends on i-001 which finally depends on i-003).



## Indicators with options

Indicators that make use of options can have a single answer or multiple ones based on its options. The first ones store the id of the option selected, the second ones store a array of ids separated by "|". 

In the front-end the value of the html option element is also the option id but the value tracked by the js librery stores an object containing both the option id and the value asigned to it to be able to load values in expressions. To allow this beahvior, an array of objects with option id and value are prepared in the MethodFillMixin.

The load of values in indicators with options is handled by the "loadIndicatorResult" which will load the value field of the option in case of single-response answers or an array of the values of each option in case of multiple answers. Therefore in case we want to check for a value in a multiple answers indicator we'll have to use js expressions such as: `q0002.find(v => v == 5)`. This feature needs testing yet and keywords have to be added to the parser to avoid errors derived from trying to find an indicator with code "find". Also an error should be raised when a code contains js keywords. 

## Group indicators (lists and tables)

Group indicators allow to group related (and otherwise repetitive) indicators in one by defining a list or a table. In order to create a group indicator you have to mark the `Is group indicator?` option and assign one (lists) or two (tables) existing Groups to the indicator.

Currently the only types that are supported for group indicators are: `String`, `Integer` and `Decimal`

### Features and limitations

The current implementation groups related values under one indicator. This design decision has several outcomes:

PROs:

- The implementation is simple.
- The UX integration is smooth, list and tables can be generated with a few clicks. 
- Targeted dependencies can be configured, you can create a second indicator that uses a specific value of a list or table.
- A keyword `total` is defined to access list, table rows and table column, totals, e.g. `q0024_mad_total` for a table row or column, `q0013_total` for a list. Read more about how to use this operators in expressions in the [functional documentation](https://github.com/Show-your-Heart/ShowYourHeart/wiki/Funcional-documentation#7-group-items-value-access)

CONs:

- The indicator is no longer the smallest structure since we can find complex indicators.
- Targeted validation is not possible, you cannot add individual validation to each group item.
- Validation is triggered only for the last item edited


Pending features:

- Add support for column-independant units, validation, condition, formula and indicator type

## Indicators sets (collections)

An indicators set allows to group independent indicators and create as many instances of the collection as the user needs when filling the survey, therefore sets are displayed as accordions and multiple instances can be created with the `Add one` button. An example could be a collection of vehicles that belong to the cooperative, where we need to collect data for each vehicle without prior knowledge of the number of vehicles each cooperative will have (license number, model, color...).

Indicators set support all types of indicators inside them.

### Features and limitations

The current implementation groups related indicators under one set. This design decision has several outcomes:

PROs:

- The implementation is simple.
- The UX integration is smooth, sets can be generated with a few clicks. 
- Sets have a conditional field to manage display conditions depending on external indicators.
- A keyword `set` is defined to access specific fields totals (the sum of all instances), e.g. `q0024_set` for a set where `q0024` collects the price of each vehicle, will gives the total amount spent in vehicles by the cooperative. Read more about how to use this operators in expressions in the [functional documentation](https://github.com/Show-your-Heart/ShowYourHeart/wiki/Funcional-documentation#9-set-indicator-instances-total)
- Validation is triggered per indicator taking into account current instance.

CONs:

- The indicators sets an upper structure that needs independent configuration and code management that adds a field to the indicator model (`instanceId`) propagating complexity to all the code base related with indicators.
- Too many instances of a collection may result in performance loss and sets don't have a max number of instances defined or configurable.
- Each instances has a unique identifier (numbers starting from #1). Once an instance has been deleted the number won't be reused, this might be confusing for end-users but has been considered necessary to manage client-server independency.   


Pending features:

- Support dependencies inside a collection, e.g. display the car model only when a car brand has been chosen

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

1. Update translations and commit directly to the `develop` branch
1. Update CHANGELOG file usign git-cliff and create a commit in the `develop` branch with conventional commit type "chore"
1. 2. Create the release version tag in `develop` branch by running: `git tag vX.X.X` and `git push origin vX.X.X`
1. 3. Merge or PR from `develop` to `main` (you can squash commits)
1. 4. Create a new release in Github by going to the [releases page](https://github.com/Show-your-Heart/ShowYourHeart/releases), add last section of changelog in the description and the version as title. 
1. 4. Deploy `main` branch to prod server (documented in the [ShowYourHeart-inventory repo](https://github.com/Show-your-Heart/ShowYourHeart-inventory) )


