For years, this theme has been a collection of templates based on the Bootstrap framework. This is primarily because the markup included class names specific to that framework.

This has made upgrades hard and tedious when new versions of the framework come out and using other frameworks a chore because you have to change virtually all templates for the class names without really bothering with the markup.

The [semantic markup](https://github.com/pinax/pinax-theme-bootstrap/pull/133/) pull request aims to solve this problem.  Using this approach, we will use class names that are not specific to the Bootstrap (or any) CSS framework but instead it will be based more on the meaning of what it is.  Many times this can be achieved with no class on the element at all, but we use a parent element's class to set the context.

For example:

```html
<section class="pinax-blog-post">
  <article>
    <h1>{{ post.title }}</h1>
    <div class="meta">
        <span class="author">{{ post.author.get_full_name }}</span>
        <span class="date">{{ post.published_at }}</span>
    </div>
    <div class="teaser">{{ post.teaser }}</div>
    <div class="content">{{ post.content }}</div>
  </article>
</section>
```

Here there is nothing framework specific and are free to define the mappings to framework classes and mixins inside LESS or Sass.

Once this effort is complete, we will rename this package `pinax-templates` to be more in line with what it will have become.  Kind of fitting that the semantic effort will prompt the name change.

To provide the _theming_, we will publish npm packages that will contain the semantic to framework mapping.  These will be modular so you only need to install what you are going to need.  Then you can install and import these packages into your main LESS or Sass project static build pipeline and extend/customize even more.
