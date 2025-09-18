# Create db dump and restore it locally

## Create db dump

1. Access to the server:

```
$ ssh https://showyourheart-test.devs.coop
```

2. Change to the `django` user:

```
$ sudo su - django
```

3. Create the dump:

```
$ docker exec "showyourheart-db" pg_dump -U "showyourheart" "showyourheart" > "showyourheart-$(date +"%d-%m-%y").sql"
```


## Restore backup locally

1. Copy the dump from the server

```
scp user@showyourheart-test.devs.coop:/home/django/ShowYourHeart/docker/file-name.sql .    
```

2. Stop the Django app container:

```
$ docker stop showyourheart-app
```

3. Drop the database:

```
$ docker exec -i psql dropdb -U showyourheart showyourheart
```

4. Create the new DB:

```
$ docker exec -i psql createdb -U showyourheart showyourheart
```

5. Restore the dump in the new DB. The app container must be up before executing this command.

```
$  cat /home/user/file-name.sql | docker exec -i showyourheart-db psql -U showyourheart showyourheart 
```
