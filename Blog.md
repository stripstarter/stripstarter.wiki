## Blog

The stripstarter blog is located in a [separate repo](http://github.com/stripstarter/blog).

To add a blog post, fork the blog repo.  Add a post under the `posts/` directory, get it merged into the Github repo, and (from the app directory) do:

```ruby
bundle exec cap ss:blog:update
```

That's it!

The blog is served by Jekyll, backed by a God keepalive script.  When you run that capistrano script, it'll pull down the latest copy of the repo and kill the Jekyll process.  God will start it back up again with the changes.

Still to do:

- Add nginx routing rules for `blog.stripstarter.us` > `localhost:4000`