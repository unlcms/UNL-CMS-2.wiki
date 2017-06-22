### Rendering a single External Entity field

```
<ul>
  {% for i, value in node.field_my_unl_id.entity.field_knowledge_papers %}
    <li>{{ node.field_my_unl_id.entity.field_knowledge_papers[i].value }}</li>
  {% endfor %}
</ul>
```
```
{{  node.field_my_unl_id.entity.field_knowledge_papers.view({'label':'hidden'}) }}
```


### Debugging

https://www.chapterthree.com/blog/debug-drupal-8-twig-templates-twigxdebug-module
https://www.chapterthree.com/blog/drupal-8-theming-setting-up-theme-debugging