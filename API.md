# Api for templates

You can create a personal template with the extrafields values. Is very easy and flexible.

First you should add the api library with:

> // require helper file
> JLoader::register('fieldattach', 'components/com_fieldsattach/helpers/fieldattach.php'); 


***


## FUNCTIONS ( ONLY ONE FUNCTION FOR ALL EXTRATYPES )
> fieldattach::getFieldValue($articleid, $fieldid, $category = false)

> Parameters	$id(Article id)<br />
> $fieldsids(field id)<br />
> $category, true or false (default false)<br />
> Return	HTML of field<br />