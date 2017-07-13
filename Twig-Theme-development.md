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
### Outputting file URI for a file field
*From within a node template
```
{{file_url(node.field_funding_application_form.entity.fileuri)}}
```
*From within a field template
```
{{ file_url(element.0['#file'].fileuri) }}
```
file_url() provides the relative path for the file uri otherwise it gives something like this public://file.txt

### Outputting URL of a link/taxonomy field 
```
{{ content.field_name.0["#url"] }}
```

### Debugging

https://www.chapterthree.com/blog/debug-drupal-8-twig-templates-twigxdebug-module
https://www.chapterthree.com/blog/drupal-8-theming-setting-up-theme-debugging