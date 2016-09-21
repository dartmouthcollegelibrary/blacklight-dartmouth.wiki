**RAILS cheat sheet**

  http://www.pragtob.info/rails-beginner-cheatsheet/#

**To delete all documents from Solr**

  `curl “localhost:8983/solr/blacklight-core/update?stream.body=%3Cdelete%3E%3Cquery%3E%2A%3A%2A%3C%2Fquery%3E%3C%2Fdelete%3E&commit=true”`

**Get help for postgresql**

  `pg_ctl --help`

**Configuring a Database in RAILS**

  http://guides.rubyonrails.org/configuring.html#configuring-a-database

**Update local gems** 
(like the blacklight and blacklight-marc gems)

  `bundle update`