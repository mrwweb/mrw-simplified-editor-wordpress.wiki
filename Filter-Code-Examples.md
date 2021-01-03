## Block Editor Filters

### Hide or Unhide a Block

```php
add_filter( 'mrw_disabled_blocks', 'show_verse_hide_comments' );
function show_verse_hide_comments( $disabled_blocks ) {

	// Unhide the Verse Block (hidden by default)
	$disabled_blocks = array_diff( $disabled_blocks, array( 'core/verse' ) );

	// Hide the Latest Comments block (not hidden by default)
	$disabled_blocks[] = 'core/latest-comments';

	return $disabled_blocks;

}
```

### Unhide default Block Variations hidden by the plugin

```php
add_filter( 'mrw_disabled_style_variations', 'show_rounded_img_and_separator_styles' );
function show_rounded_img_and_separator_styles( $disabled_style_variations ) {

	// Unhide (show) one specific variation for a block type
	$disabled_style_variations['core/image'] = array_diff(
		$disabled_style_variations['core/image'],
		array( 'rounded')
	);

	// Unhide (show) *all* variations for a block type
	unset( $disabled_style_variations['core/separator'] );

	return $disabled_style_variations;

}
```

### Show Editor Settings hidden by the plugin

```php
add_filter( 'mrw_block_editor_disable_settings', 'show_drop_cap_heading_1' );
function show_drop_cap_heading_1( $features ) {
	return array_diff( $features, array( 'drop-cap', 'heading-1' ) );
}
```

## Classic Editor

### Unhide the More button ([and more block](https://github.com/mrwweb/mrw-simplified-editor-wordpress/wiki/Filter-Reference#note-more-tag-filter-behavior))

```php
/* Add "Insert More Tag" Button and Block */
add_filter( 'mce_buttons', 'mrw_mce_add_more_tag_button' );
function mrw_mce_add_more_tag_button( $buttons ) {
    $buttons[57] = 'wp_more';
    ksort($buttons);
    return $buttons;
}
```