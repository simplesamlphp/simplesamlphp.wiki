# Major change in translation domain
With the old system, there was lots of translation dictionaries, sometimes several per module. Each dictionary contained all languages. With a gettext-style system, that will be turned on its head: there'll be one file per language per domain, and much fewer domains. Each language will have its own file in `locales`.
 
We'll be aiming for a maximum of one translation domain per module, and also much fewer domains in the base system. We've done some statistics on this, by only loading one language at a time we actually save quite a lot of memory. We also feel that fewer domains will make translations easier: you'll set the domain once per module, and will not have to specify the domain when showing/translating the string.

The old `{module:subdomain:tag}`-style will work for 1.15 but one of the big jobs of 2.0 will be to merge domains and get rid of subdomains. Last but not least, we will switch to human-readable strings and not tags. This will also make sure that an english translation is always available as a backup in case no translation for that tag is found in the selected language. 

# After pre-migrating

In the template a translation can be done in different ways. 

### 1. Tag:
Used for static blocks of text. The %var% notation of placeholders is required when translating using the tag.
* With predefined 'name' variable: `{% trans %}Hello %name%{% endtrans %}`
* Setting the variable inline: `{% trans with {'%name%': 'Marko'}%}Hello %name%{% endtrans %}` 

### 2. Filter:
* Used for strings: `{{ 'Untranslated string'|trans }}`
* Used for variables: `{{ variable|trans }}`
* Used for arrays: `{{ array_var|translateFromArray }}`

### 3. When using placeholders:
* Placeholders of the form `%placeholder%` can be used where the contents of variables should be placed, and pass an associative array to the `trans` filter.
```
{{ variable|trans({'%placeholder%': strg_value}) }}
```
* It is possible to replace strings with placeholders like this: `Session size: %SIZE%` becomes `Session size: {{ size }}`. Put the values of the array into the context, either in the page or in the template. `$this->t('Session size: %SIZE%', array('%SIZE%' => $this->data['sessionsize']))`becomes
```
{% trans %}Session size: {{ size }}{% endtrans %}
```

### 4. Namespacing an array
If there are several replacements, try to namespace the array instead of putting the values directly in context, in order to prevent naming conflicts:

```
$this->data['login_stats'] = array('succeeded': 43214213, 'failed': 32112};
```

Then in the template:

```
{% trans %}There were {{ login_stats.succeeded }} logins and {{ login_stats.failed }} failures.{% endtrans %}
```