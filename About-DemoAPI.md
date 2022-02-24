# What is DemoAPI ?
- Created by 622-122 (=R.F)
- IF I would like to tell my basic creating API skills, I present this.
- And, my written article's demo.
  * Please check my written: https://qiita.com/622-122
- Design
  * please look the spreadsheet: https://docs.google.com/spreadsheets/d/1x3sa6rUVtkWRfz-9Tpa0WrfrSEEjT1liQ9LjLNC1uL8/edit#gid=705193169

# Please check this API
If you have a few time, I hope you would run this API.<br>
But when you busy, please read this page so that you could understand about this.

## Functions in this API
- Restful
  * Using Spring boot. Requests and Responses by JSON.
  * Library is Spring Boot2.
  * Using annotation on Spring.
- Connecting Multiple DBs
  * Using two Datasource and connecting two DBs.
  * Library is MyBatis2 and JDBC.
  * SELECT Query use on each DBs. 

## Otfer point of would like to you check
- Declaring memory conscious variables.
  * If use variable in `for`, declare the variable above the `for`.
  * Thinking difference between new instance and declare null.
- Consciding performance.
  * use only `add` and `for`, using `LinkedList`.

## Try to run
### Requirements
- Java over 11
- Docker and Docker-Compose
### How to start
1. **Prepare MySQL**<br>
MySql called in this API, so MySql container by Docker-Compose or same needed.<br>
If you have Docker-Compose, please use file by directory `DockerCompose` in my project.<br>
On the directory of `./DockerCompose/mysql_user`and `./DockerCompose/mysql_world`, please enter the following command on the command line.

```bash
Docker-Compose build
Docker-Compose up -d
```

2. **Run the file of jar**<br>
I builded DemoAPI and stored DemoAPI.jar in `./build/libs`.
When enter this command there on the command line, that boot up.

```bash
java -jar DemoAPI.jar
```

3. **Call DemoAPI**<br>
The command there is will call it and return the response.
```bash
curl -X POST      -H 'Content-Type:application/json'      -d '{
         "name": ["Masami", "Haruhisa", "Saaya"]
     }' http://localhost:8080/
```
# End
Thank you for your looking.