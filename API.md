# Api for templates

You can create a personal template with the extrafields values. Is very easy and flexible.

First you should add the api library with:

> // require helper file
> JLoader::register('fieldattach', 'components/com_fieldsattach/helpers/fieldattach.php'); 


***


## FUNCTIONS ( ONLY ONE FUNCTION FOR ALL EXTRATYPES )
> fieldattach::getFieldValue($articleid, $fieldid, $category = false)<br />
> Parameters	$id(Article id)
> $fieldsids(field id)
> $category, true or false (default false)
> Return	HTML of field