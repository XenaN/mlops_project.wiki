It's study project, so if you wnat to experiment with docker you can repeat several steps.


**Build images**
* log in docker in bash/cmd
* go to your project path
* build mlflow server
 ```
 docker build -f docker/mlflow_image/Dockerfile -t mlflow_server .
 ```
* build model service
 ```
 docker build -f docker/model_service/Dockerfile -t model_service .
 ```
* run docker-compose
 ```
 docker-compose up -d --build
 ```
Note! model_service wil be exited.

**Find IP address**
* write 
 ```
 docker ps -a
 ```
* find postgres container, use its id to find **"IPAddress"**, save it.
 ```
 docker inspect <id>
 ```

**Create database server**
* go to http://127.0.0.1:5050/ in browser
* log in with credentials from docker_compose.yaml file (pgadmin/environment)
* click "Add New Server"
* fill:
    - Name = mlflow_backend
    - Connection/Host name = {**IPAddress **that you save above}
    - Connection/Username = {POSTGRES_USER from .env}
    - Connection/Maintenance database = {POSTGRES_DB from .env}
    - Connection/Password = {POSTGRES_PASSWORD from .env}

**Create bucket s3**
* go to http://127.0.0.1:9001/ in browser
* log in with credentials from .env (AWS_ creds)
* create bucket named as AWS_S3_BUCKET from .env

**Make experiment**
* in http://127.0.0.1:5000/ you can see mlflow experiments, which save after each dvc repro, make at least one experiment.
* in http://127.0.0.1:5000/ choose best model version and change "Stage" on "Staging" for that version

**Run model service container**
* arter that may be it will be necessary to repeat _run docker-compose_ step

**Test prediction service** 
* create test data in .csv format, which should contain one column with AQI the day before
* in folder with test data open bash/cmd and write
 ```
 curl -X "POST" -L -F "file=@<test file name>.csv" http://127.0.0.1:8003/invocation
 ```
* or use Postman for creation post request with http://127.0.0.1:8003/invocation and load test file in body.



PS: for Windows in path _C:\Users\<your user name>\.aws_ add file **_credentials_** with 
```
[default]
aws_access_key_id=
aws_secret_access_key=
aws_bucket_name=

[admin]
aws_access_key_id=
aws_secret_access_key=
```
from .env 


If you want to **build your docker images**, use nexus. 
1. Find password for nexus
```
docker exec -it nexus bash
cd nexus-data
cat admin.password
```
2. Go to http://127.0.0.1:8081/ and log in with password, create new one.
3. Create repo (settings -> repositories -> create new -> docker(hosted))
4. Write name, http 8123, enable v1
5. Create tag for your current model and push your model
```
docker tag mlflow_server:<tag> 127.0.0.1:8123/mlflow_server
docker push 127.0.01:8123/mlflow_server:<tag>
```
Also you can pull any model.
