The Code Snippets comes with its own set of hooks to help you control how it works. The below books are all filters.

### `code_snippets_table` (string)

The name of the table used to store site-wide snippets.

**Example:** Change the snippet table name to `wp_my_snippets`

    function my_custom_snippet_table( $table ) {
    	global $wpdb;
	return $wpdb->prefix . 'my_snippets';
    }
    add_filter( 'code_snippets_table', 'my_custom_snippet_table' );

### `code_snippets_multisite_table` (string)

The name of the table used to store network-wide snippets.

**Example:** Change the multisite snippet table name to `my_mu_snippets`:

    function my_custom_multisite_snippet_table( $table ) {
    	global $wpdb;
    	return $wpdb->base_prefix . 'my_mu_snippets';
    }
    add_filter( 'code_snippets_multisite_table', 'my_custom_multisite_snippet_table' );

### `code_snippets_admin_manage` (string)

The page slug for the _Snippets > Manage_ page.

**Example:** Change slug of the _Snippets > Manage_ page to `manage-code-snippets`:

    function my_custom_manage_snippets_url( $slug ) {
    	return 'manage-code-snippets';
    }
    add_filter( 'code_snippets_admin_manage', 'my_custom_manage_snippets_url' );

### `code_snippets_admin_single` (string)

The page slug for the Edit/Add New Snippet page.

**Example:** Change the slug of the Edit/Add New Snippet page to `add-new-snippet`:

    function my_custom_edit_snippet_url( $slug ) {
    	return 'add-new-snippet';
    }
    add_filter( 'code_snippets_admin_single', 'my_custom_edit_snippet_url' );