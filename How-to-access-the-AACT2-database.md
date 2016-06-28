## Accessing the database

URL: postgres://u6tajt5e4aid6p:pbjdnmq8irf21l9pq444rjds5ru@ec2-52-204-234-58.compute-1.amazonaws.com:5432/dbi48bf8l0n1fi

User: u6tajt5e4aid6p

PW: pbjdnmq8irf21l9pq444rjds5ru

## R

Make sure that you have [R](https://cran.r-project.org/) and [RStudio](https://www.rstudio.com/products/rstudio/) installed on your machine.

Run the following commands using the latest AACT 2.0 connection information

    install.packages("RPostgreSQL")

    library(RPostgreSQL)

    drv <- dbDriver("PostgreSQL")

    con <- dbConnect(drv, dbname="AACT2_Public_dbname",host="AACT2_host",port=5432,user="AACT2_Public_user",password="AACT2_Public_password")

    stuff <- dbGetQuery(con,"select distinct study_type from studies")

    write.csv(stuff, file='r.csv')

## SAS

There are two ways to access the AACT2 database using SAS.

The first is to connect directly to the PostgreSQL database using the credentials provided above.

The second is to import the pipe delimited CSV copy of the database made available from the [AACT2 website](http://aact2-staging.herokuapp.com/).

## pgAdmin3

To add a new server connection to the pgAdmin tree, navigate to the "New Server Registration" menu, and enter the database credentials listed above. For more information on connecting to pgAdmin3, reference [their documentation](https://www.pgadmin.org/docs/dev/connect.html).