# Api for templates

You can create a personal template with the extrafields values. Is very easy and flexible.

First you should add the api library with:

> // require helper file
> JLoader::register('fieldattach', 'components/com_fieldsattach/helpers/fieldattach.php'); 


***


## FUNCTIONS ( ONLY ONE FUNCTION FOR ALL EXTRATYPES )
> fieldattach::getFieldValue($articleid, $fieldid, $category = false, $write = false)

> Parameters	$id(Article id)<br />
> $fieldsids(field id)<br />
> $category, true or false (default false)<br />
> $write, true or false (default false)<br />
> Return	HTML of field<br />

***

## Render all fields to article
> fieldattach::getAllFieldValue($articleid,  $category = false)

> Parameters	$id(Article id)<br /> 
> $category, true or false (default false)<br /> (It don't work yet)

***

## Get name

> fieldattach::getName($id, $fieldsids, $category=false)
 
> Parameters	$id(Article id)
> $fieldsids(field id)
> $category (boolean)  
> Return	Value of name of field

## Get only value

> fieldattach::getValue($id, $fieldsids, $category=false)
> Parameters	$id(Article id)
> $fieldsids(field id)
> $category (boolean) 
> Return	Value of field, without HTML tags. ONLY for a input, textarea and select extratypes