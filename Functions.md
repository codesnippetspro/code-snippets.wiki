The Code Snippets plugin includes many functions and methods for easily manipulating your snippets. You will need to add the line `global $code_snippets;` to the start of your function/file in order to use them.

`$code_snippets->activate( $ids, $scope )`

This function takes an array of snippet IDs and sets their active status to activated. 

$code_snippets->deactivate( $ids, $scope )

This function takes an array of snippet IDs and sets their active status to deactivated.