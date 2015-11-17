The routing syntax I'm spiking in [#1](https://github.com/blaix/wren/pull/1) puts the resource at the top level (as opposed to the request method) and ties it to one specific url:

```ruby
resource "articles", at: "/articles" do
  on "get", call: "list_articles"
  on "post", call: "create_article", # etc...
  # etc...
end
```

This is intentional. I want to think in terms of a resource _and then_ what actions can be performed on that resource. And I want that resource to have one canonical URL. This should make for sensible, restful apis. Imagine getting a nice OPTIONS response with all the methods supported for a resource for free (i.e. entirely handled by the framework based on your routes). It could even provide a nice set of HTML docs using your routes and docstrings from your actions.

But that means you can only have one action per request method per resource. This means the concept of a singular model instance and a collection of instances, _and_ forms that act on that model, are all separate resources. For example, in Rails you just say you have an "articles" resource and it creates routes like this:

```
The "articles" resource:
GET    /articles             articles#index
POST   /articles             articles#create
GET    /articles/new         articles#new
GET    /articles/:id/edit    articles#edit
GET    /articles/:id         articles#show
PATCH  /articles/:id         articles#update
DELETE /articles/:id         articles#destroy
```

In Wren, this would be multiple resources:

```
"article collection" resource
/articles
GET    get_article
POST   create_article

"article form" resource
/article/form
GET    render_article_form

"article" resource
/articles/:id
GET    get_article
PATCH  update_article
DELETE delete_article
```