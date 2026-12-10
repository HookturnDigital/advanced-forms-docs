# `af/field/sanitize`

Controls whether a submitted field value is sanitised before Advanced Forms stores it in an entry, a post or a user. Sanitising is on by default for every field and every user, and runs `wp_kses_post()` on each text value. This matches how ACF treats values from its own front-end forms.

Return `false` to store a field's value as it was submitted. Only do this for fields whose stored value you escape wherever you output it.

[htdocs_highlight]

Note, this filter is only available in version 1.9.3.10 and later.

[/htdocs_highlight]

```php
<?php

function store_field_unsanitised( $sanitize, $field, $form ) {
    // Turn sanitising off for one field.
    if ( $field['key'] === 'field_5e5e5e5e5e5e5' ) {
        return false;
    }

    // Turn sanitising off for every field in one form.
    if ( $form && $form['key'] === 'form_62bd15508b9c9' ) {
        return false;
    }

    return $sanitize;
}
add_filter( 'af/field/sanitize', 'store_field_unsanitised', 10, 3 );
```

## Parameters

- `$sanitize` (bool): whether to sanitise the value. Default `true`.
- `$field` (array): the ACF field.
- `$form` (array|false): the form. On the entry edit screen this is `false` if the form no longer exists.

## Sub fields

Sub field values, such as those within a repeater, group or flexible content field, do not pass through this filter on their own. The parent field passes through the filter, and its decision applies to all of its sub field values.

## Entry edit screen

The filter also runs when an entry is opened in the admin, so the values shown there follow the same decision. If you turn sanitising off for a field, the entry edit screen shows that field's stored value unchanged.
