## R

If [R](https://cran.r-project.org/) and [RStudio](https://www.rstudio.com/products/rstudio/) are not already installed, install from links below

Run the following commands using the latest AACT 2.0 connection information

    install.packages("RPostgreSQL")

    library(RPostgreSQL)

    drv <- dbDriver("PostgreSQL")

    con <- dbConnect(drv, dbname="AACT2_Public_dbname",host="AACT2_host",port=5432,user="AACT2_Public_user",password="AACT2_Public_password")

    stuff <- dbGetQuery(con,"select distinct study_type from studies")

    write.csv(stuff, file='r.csv')

## SAS

Copy about SAS

## pgAdmin3

Copy about pgAdmin