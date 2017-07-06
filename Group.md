Example of getting the current Group:

```
  // If we're on a Group entity page.
  $group_route_context = \Drupal::service('group.group_route_context');
  $contexts = $group_route_context->getRuntimeContexts(['group']);
  $group = $contexts['group']->getContextValue();

  // If we're on a Node entity page.
  use Drupal\group\Entity\GroupContent;
  $node = \Drupal::request()->attributes->get('node');
  if ($node) {
    $group_content_array = GroupContent::loadByEntity($node);
    foreach ($group_content_array as $group_content) {
      $group = $group_content->getGroup();
    }
  }
```


Load Group By Id
```
$id = 3;

$group_entity = \Drupal::entityTypeManager()->getStorage('group')->load($id);
```

Adding node to Group from regular node creation form (/node/add/article, for instance)
https://www.drupal.org/node/2772975