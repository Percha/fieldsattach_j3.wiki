Now, from the package 2.8.6.2 and upper,  we have more control to the HTML output of extrafields.

We can change the format of all extra type or of one id extra type.

For example if we need change the input type output:

1- Copy the source template: /plugins/fieldsattachment/input/tmpl/input.tpl.php

2- Paste to /templates/[YOUR TEMPLATE]/html/com_fieldsattach/fields/input.tpl.php

If you, only want change one id field, you can  change the name for (field id example = 1 ):
/templates/[YOUR TEMPLATE]/html/com_fieldsattach/fields/1_input.tpl.php

3- Edit the file and change the format.

And this,  for all types (it have some exception like listunit)
