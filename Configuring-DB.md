Edit app\src\main\resources\application.properties file 

    spring.datasource.url = jdbc:mysql://<URL>/<TABLE>?useSSL=false&serverTimezone=UTC&useLegacyDatetimeCode=false

    spring.datasource.username = <username>

    spring.datasource.password = <password>

For development purposes I recommend using the following as defaults

    spring.datasource.url = jdbc:mysql://localhost:3306/notabarista?useSSL=false&serverTimezone=UTC&   useLegacyDatetimeCode=false
   spring.datasource.username = root
   spring.datasource.password = dorel



### NOTES:
At this point in time the project uses an MySQL database.

It can be changed at any point in time due to the use of hibernate.

