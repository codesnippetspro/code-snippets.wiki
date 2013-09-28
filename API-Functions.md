The Code Snippets plugin includes many functions and methods for easily manipulating your snippets.

For the functions that begin with `$code_snippets->` you will need to add the line `global $code_snippets;` to the start of your function/file in order to use the function.

## Snippet manipulation

`$code_snippets->activate( $ids, $scope )`

This function takes an array of snippet IDs and sets their active status to activated. 

`$code_snippets->deactivate( $ids, $scope )`

This function takes an array of snippet IDs and sets their active status to deactivated.

## Database table operations

`get_table_name( $scope = '', $check_screen = true )`

Returns the snippet table name. If the `$scope` argument is `network` or `multisite` it will return the network table name; otherwise it will return the site table name. If the `$scope` is not set the function will attempt to query the current admin screen to determine if in network admin or not. To disable this behaviour pass `false` for the `$check_screen` argument.

## Snippet administration

`add_snippets_page( $page_title, $menu_title, $capability, $menu_slug, $function = '' )`

Add a submenu page to the snippets menu. Works in the same way as the [other `add_*_page` functions](https://codex.wordpress.org/Administration_Menus#Function_Reference).