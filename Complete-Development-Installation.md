
h2. Set up the mysql database

Open <code>config/database.yml</code> in the allourideas.org directory and edit the development block in the file, making sure the user (perhaps root) has access. I added the lines: 
<pre><code>host: localhost
username: root
password: my_password
</code></pre>

Create the database with <code>./bin/rake db:create</code> and then <code>./bin/rake db:schema:load</code>

h2. Start the server

<code>bundle exec ruby ./script/server -p 3001</code>

At this point, you should be able to see a rendered version of the front page by visiting http://localhost:3001. If you try to create a question, it will probably error due to not having permission to access the pairwise API.

h2. Create an authorized 'allourideas' user on the pairwise site.

Since the pairwise api server authenticates each request we make to it, we'll need to create an allourideas user and photocracy user on the pairwise site.  These commands should be run on your install of the pairwise API.
<pre><code>cd ../pairwise-api
./bin/rake util:useradd[pairwisetest@dkapadia.com,wheatthins]
./bin/rake util:useradd[photocracytest@dkapadia.com,saltines]
</code></pre>

h2. Add entry to local hosts file

To trigger photocracy, the code checks for the string "photocracy" in the URL.  What I've done is added an entry to my <code>/etc/hosts</code> file:

<code>
0.0.0.0 photocracy
</code>

This allows you to visit http://photocracy:3001/.

At this point, you should be able to navigate to http://localhost:3001/questions/new and create your own question. Once you've created a question, verify that voting and other site functionality work as expected.

h2. Start Delayed Job Workers

If you want to enable the export results as CSV feature, you'll need a delayed_job worker for All Our Ideas code and pairwise.  For development, you can use <code>./bin/rake jobs:work</code>