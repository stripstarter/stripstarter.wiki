## Searching

We have *autocomplete*!

On the main page, the search box will use [jQuery-UI](http://jqueryui.com/download/#!version=1.10.4) to ping `/search.json?query="Sto"` to find any Performers or Campaigns that have a word starting with "Sto".  In addition to jQuery-UI, we're using [Redis](http://redis.io/) and [Soulmate](https://github.com/seatgeek/soulmate).

###### Endpoints

In addition to `/search`, we also have `/performers/search` and `/campaigns/search` for autocomplete searches unique to Performers or Campaigns, respectively.  You can see this on the campaign's index page, for example.

###### Services

I wrote a rake task to locally sync soulmate/redis with our database:

`bundle exec rake ss:soulmate:reset`

It'll just flush Redis and call `#load_into_soulmate` on all our searchable models.  Likewise, I wrote a capistrano script to do the same on production:

`bundle exec cap ss:soulmate:reset`

###### Other notes

The endpoints must respond to JSON GET requests.  Their response should not have a root node, which `#to_json` won't do on the search results, but I added `root: false` to the controller action just to be safe.