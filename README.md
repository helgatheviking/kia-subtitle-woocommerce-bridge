# KIA Subtitle WooCommerce Bridge

Automatically show the KIA Subtitle on WooCommerce products.

[Download plugin file](https://github.com/helgatheviking/kia-subtitle-woocommerce-bridge/archive/refs/heads/master.zip)

## Known theme incompatibilities

1. Ocean WP theme has it’s own hooks in the WooCommerce templates. You can use the following code snippet instead of this plugin:

```
// Disable 4.2.0's default template hooks (which place the loop subtitle above the image in OceanWP).
// Note: 4.2.0 still handles Cart, Checkout, Orders, and Emails automatically!
add_filter( 'kia_subtitle_woocommerce_template_hooks', '__return_empty_array' );

// Single product (OceanWP hook).
function kia_add_subtitle_to_single_product() {
	if ( function_exists( 'the_subtitle' ) ) {
		the_subtitle( '<h2 class="subtitle">', '</h2>' );
	}
}
add_action( 'ocean_after_single_product_title', 'kia_add_subtitle_to_single_product', 7 );

// Loop product (OceanWP hook - places subtitle inside .woo-entry-inner under product title).
function kia_add_subtitle_to_loop_product() {
	if ( function_exists( 'the_subtitle' ) ) {
		the_subtitle( '<h4 class="subtitle">', '</h4>' );
	}
}
add_action( 'ocean_after_archive_product_title', 'kia_add_subtitle_to_loop_product', 20 );

// Shop loop page header subtitle.
function kia_add_subtitle_to_shop() {
	if ( function_exists( 'get_the_subtitle' ) && function_exists( 'is_shop' ) && is_shop() ) {
		$subtitle = get_the_subtitle( wc_get_page_id( 'shop' ) );
		if ( $subtitle ) {
			echo '<h2 class="subtitle">' . $subtitle . '</h2>';
		}
	}
}
add_action( 'woocommerce_archive_description', 'kia_add_subtitle_to_shop' );
```

[support thread source](https://wordpress.org/support/topic/compatibility-with-latest-wp-and-wc/#post-15456180).
