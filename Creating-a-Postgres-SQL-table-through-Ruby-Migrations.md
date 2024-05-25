## Starting the docker containers

The first step to adding a table through Ruby is to have the Ruby container, postgres container, and hasura container running in docker.

## Creating the ruby files

When adding an SQL table we must first create the migrations file through the ruby CLI. This allows for version controlled migrations to be deployed automatically.

A migration can do things like create a table, update a table or delete a table.

A migration file is prefixed with the date. This is how the migrations CLI will manage versions by recognizing the last ran migration date, and can apply all newer migrations. This is not normally done when downloading a snapshot from staging in the local dev env as the tables will be set up without the need to run the db commands through ruby to generate the tables.

### Brainstorming the table design

The first step in creating a table is to think about what the table should look like! To do so you should open up a new tab in Visual Studio code to start writing out your code before you execute it, this way no accidental changes are made before they are meant to.

You can continue on with the following steps, but it is a good idea to first enter in all commands in a blank tab, ensure they are what you want, then execute the code through the steps below.

### Designing the ruby query

A command to create a table in ruby is as follows (note all words wrapped in {} are placeholders)

```bash
rails g migration create_{TABLE_NAME} {COLUMN_NAME}:{DATA_TYPE} {COLUMN_NAME}:{DATA_TYPE}
```

Looking past the rails g migration part, the first part of the command `create_` tells ruby that we are creating a table, and what follows the underscore is the desired table name for the table we want to create

Then we can pass in a number of columns with the column name followed by the column type. For example we can look at some code to create the labs table:

```bash
rails g migration create_labs released_at:timestamp user_id:integer context:string labbable_id:integer labbable_type:string data:jsonb
```

Here we can see that the table name is `labs` and we have a few columns that are being created. for example we can see `user_id` is of type `integer` or `released_at` is of type `timestamp`. Note: the columns `created_at` and `updated_at` will be created on the table by default, and will be of type timestamp.

### Opening a rails shell

To generate the code we need to open a rails shell to interact with ruby. To do so we open a terminal in the hardcover mono repo and type

```bash
make rails-shell
```

### Generating the migrations file

We can copy the ruby query we created into the rails shell and run it. This should generate a ruby migrations file in the format:
`rails/db/migrate/{DATETIMESTAMP_filename}.rb`

It will be at the bottom of the folder for the newest file created. The file name should be output into the terminal and you should be able to see the file name there.

You can open this file to double check that the code is correct. In our case of the labs example we had to add

```ruby
create_table :labs do |t|
      t.timestamp :released_at
      t.integer :user_id, null:false
      t.string :context, null:false
      t.integer :labbable_id, null:false
      t.string :labbable_type, null:false
      t.string :title, null:false
      t.jsonb :data, default:{}, null:false

      t.timestamps
    end
```

to some columns to give default values, or make columns non nullable, as well as add

```ruby
    add_index :labs, :user_id
    add_index :labs, [:labbable_id, :labbable_type]
```

to add indexes. These are placed right after the create table do end block. By looking at the code we can see it is fist calling `add_index` followed by `:{COLUMN_NAME}`. We can add a multi column index by passing in columns in square brackets like `[:{COLUMN_NAME}, :{COLUMN_NAME}]

## Running the code

### Executing the Ruby Command

We first need to execute the ruby command to create the postgres table. To do so in the rails shell we run

```bash
rake db:migrate
```

This will run all the latest migration files we created in ruby

IMPORTANT NOTE: To undo changes, we run the command

```bash
rake db:rollback
```

This will undo the previous migration. But DO NOT do this if you push your change up to the git repository! If your table is pushed, to remove the table you should create a migration file that will delete it. This will cause headaches if you do not do this! (and no one likes git headaches)

### Executing the hasura commands

#### Install the hasura CLI

We need to run a hasura command to make sure that all the changes persist after container restarts. First we must make sure that the hasura CLI is installed. You can check by running

`hasura version`

If no version comes up, go and install the hasura CLI!

#### Running the hasura command

In a terminal in the hardcover directory (make sure you aren't in a ruby shell) run the command:

```bash
make hasura-metadata-export
```

#### Tracking the table

1. In a web browser navigate to `localhost:8080`
2. Navigate to the data tab
3. Click on public schema
4. Locate new table name in un tracked table
5. Click the track button

#### Permissions

Follower, someone who follows the user? (needs clarification)
Guest: Non logged in user, (note: logged in users will by default get guest permissions)
Owner: The owner / creator of the row (Custom rule! This should be a custom permission {"user_id": {"\_eq":"X-Hasura-User-Id"}}. This will compare the passed in JWT token and the passed in argument for user_id automatically)

#### Relationships

This will allow for data to be "joined" and grabbed through the different tables. In our use case we are using the "able" postfix joins. In the labs example a lab can be related to either a book or a series. To make the labs joinable to the books table we shall:

1. Navigate to data tab
2. Find the table you want to make a relationship for under public schema
3. click on the relationships tab
4. Press the add relationship button on the bottom of the grid
5. Name the relationship name of the join, in this case book
6. from source is the 'able' id, in our case labbable_id
7. to reference is the table name and id, in our case book and id
8. press the create relationship button
