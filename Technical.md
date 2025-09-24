# Create db dump and restore it locally

## Create db dump

1. Access to the server:

```
ssh showyourheart-test.devs.coop
```

2. Change to the `django` user:

```
sudo su - django
```

3. Go to project folder
```
cd /home/django/ShowYourHeart/docker
```

4. Create the dump:

```
docker exec "showyourheart-db" pg_dump -U "showyourheart" "showyourheart" > "showyourheart-$(date +"%d-%m-%y").sql"
```


## Restore backup locally

1. Open a terminal locally and copy the dump from the server

```
scp <user>@showyourheart-test.devs.coop:/home/django/ShowYourHeart/docker/file-name.sql .    
```

2. Stop the Django app container and start the db container:

```
docker stop showyourheart-app
docker start showyourheart-db
```

3. Drop the database:

```
docker exec showyourheart-db dropdb -U showyourheart showyourheart
```

4. Create the new DB:

```
docker exec showyourheart-db createdb -U showyourheart showyourheart
```

5. Restore the dump in the new DB. 
Make sure you have the right variables set in your .env file.

```
cat /home/user/file-name.sql | docker exec -i showyourheart-db psql -U showyourheart showyourheart
```

6. Start the Django app and db container:

```
docker compose up --build
```

Your database should be restored correctly. Make sure you have the right variables set in your .env file.
