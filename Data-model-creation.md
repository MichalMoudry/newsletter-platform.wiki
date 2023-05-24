The data model is created by running .sql scripts with the .up suffix that are placed in the database/migrations folder.

These scripts are: 

                   001_user_related_tables.up (the script creates tables to store user related data, **users ** and **password_reset_tokens**)

                   002_create_table_newsletter.up (this script creates the **Newsletter **table, which contains information about the newsletters)

                   003_create_table_post.up (this script creates the **Post** table, which contains the individual posts)

                   004_subscriptions.up (this script creates tables containing data about subscriptions: **subscribers** and **newsletter subscriptions**


The relation between the tables is described on the data model above.

Tables are dropped by .sql scripts with the .down suffix which are placed in the database/migrations folder.