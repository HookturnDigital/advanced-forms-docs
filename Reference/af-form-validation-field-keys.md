# `af/form/validation_field_keys`

Controls which field keys a form sends to ACF when ACF validates the form in the browser. With ACF 6.8.13 or later, Advanced Forms sends only the fields in the form's field groups. ACF removes any other posted value before its validation runs.

Add a key here if your code adds an extra ACF field to a form, for example in `af/form/before_fields`. If you do not add it, that field's rules (such as "required") do not run during browser validation.

[htdocs_highlight]

Note, this filter is only available in version x.x.x and later.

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

## Sub fields

Use the key of the top-level field. Advanced Forms keeps sub field values, such as repeater rows, with their parent field.
