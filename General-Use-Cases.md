Use cases below.  Does this help and where is the place to deposit this? I'll adjust based on feedback

* direct query connected to the SQL database - need to design a couple (easy/hard/expensive) queries

    1 Count of trials grouped by start year

    2 Count of distinct trials and total participants grouped by state, type, start year and some calculated field based on text search (trials and facilitites tables joined) (sample search might be search brief description and build a CASE/IF statement for containing a phrase and flagging the record based on inclusion/exclusion of the phrase)

    3 Some "broken" query that open joins a couple large tables - (do we need some type of "regulator" to avoid trying to run slow/expensive queries?

* full snapshot download

    1 Just download of the database - how are we setting this up, is it preprocessed or on demand and what is file/bandwidth
* tableau dashboard use - When we create Tableau Public dashboard, need to understand load/performance for various dashboards we make

* clinwiki app use - once we have this running, it seems like it is more a concurrent user / scalability issue for the app - some trial searches/displays and basic edit functionality and queries based on user content/criteria
