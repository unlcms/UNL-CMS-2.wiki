3/10/2016

```
[erasmussen@ucommrasmussen group_menu (MenuForm_construct)]$ git diff
diff --git a/group_menu.module b/group_menu.module
index 2080bfe..08404b1 100644
--- a/group_menu.module
+++ b/group_menu.module
@@ -44,7 +44,7 @@ function group_menu_entity_type_alter(array &$entity_types) {
   // Use a different list builder to exclude group menus.
   $config = \Drupal::config('group_menu.settings');
   if ($config->get('group_menu_hide_list')) {
-    $entity_types['menu']->setHandlerClass('storage', 'Drupal\group_menu\Entity\GroupMenuEntityStorage');
+    //$entity_types['menu']->setHandlerClass('storage', 'Drupal\group_menu\Entity\GroupMenuEntityStorage');
     $entity_types['menu']->setHandlerClass('list_builder', 'Drupal\group_menu\GroupMenuListBuilder');
   }
 
@@ -170,7 +170,7 @@ function group_menu_form_node_form_alter(&$form, FormStateInterface $form_state)
         $account = \Drupal::currentUser();
         if ($group->hasPermission('edit group menus', $account)) {
           $entity_id = $group_content->get('entity_id')->getValue()[0]['target_id'];
-          $available_menus[$entity_id] = $entity_id;
+          $available_menus[] = $entity_id;
         }
       }
     }
[erasmussen@ucommrasmussen group_menu (MenuForm_construct)]$ git status
On branch MenuForm_construct
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	renamed:    src/MenuListBuilder.php -> src/GroupMenuListBuilder.php

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   group_menu.module

