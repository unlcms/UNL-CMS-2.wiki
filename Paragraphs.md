General boilerplate:

```
{% extends "paragraph.html.twig" %}

{% block content %}
<div {{ attributes.addClass('my-class-im-adding').addClass(classes) }}>
  This is where the HTML goes along with the fields like {{ content.field_example1 }} and {{ content.field_example2 }}
</div>
{% endblock %}
```



Sample of WDN quote:

```
{% extends "paragraph.html.twig" %}

{% block content %}
<div {{ attributes.addClass('wdn-band wdn-band-neutral-seperator wdn-light-neutral-band').addClass(classes) }}>
  <div class="wdn-inner-wrapper">
    <blockquote class="wdn-quote">
      {{ content.field_quote }}
      <cite class="wdn-quoter">
        {{ content.field_quoter }} <span class="quoter-context">{{ content.field_quoter_context }}</span>
      </cite>
    </blockquote>
  </div>
</div>
{% endblock %}
```




Building a layout system for Paragraphs
https://www.previousnext.com.au/blog/building-layout-system-paragraphs

[D8] Responsive Paragraphs with Materialize
http://br0wn.net/blog/d8-responsive-paragraphs-materialize
http://br0wn.net/blog/demo-responsive-paragraphs

How to Create Powerful Container Paragraphs in Drupal 8 
https://www.webwash.net/how-to-create-powerful-container-paragraphs-in-drupal-8/