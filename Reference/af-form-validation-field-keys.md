# `af/form/validation_field_keys`

Controls which posted field values Advanced Forms lets ACF validate in the browser. With ACF 6.8.13 or later, Advanced Forms removes every posted value that is not in the form's field groups before ACF runs its validation.

Add a key here if your code adds an extra ACF field to a form, for example in `af/form/before_fields`. If you do not add it, that field's rules (such as "required") do not run during browser validation. Your `af/form/validate` callbacks also do not see that field's value during browser validation.

[htdocs_highlight]

Note, this filter is only available in version 1.9.3.10 and later.

[/htdocs_highlight]

```php
<?php

function add_extra_validation_field( $keys, $form ) {
    // Validate an extra field that custom code renders into one form.
    if ( $form['key'] === 'form_62bd15508b9c9' ) {
        $keys[] = 'field_5e5e5e5e5e5e5';
    }

    return $keys;
}
add_filter( 'af/form/validation_field_keys', 'add_extra_validation_field', 10, 2 );
```

## Parameters

- `$keys` (array): the top-level field keys of the form. A seamless clone field adds the clone field's key, not the keys of its sub fields.
- `$form` (array): the form.
