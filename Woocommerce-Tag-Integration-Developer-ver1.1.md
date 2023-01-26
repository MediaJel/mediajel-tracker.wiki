# You need the following:
-	Need Woocommerce Store Access – this will be provided by the Client.
-	Mediajel Tag – this will be generated using the Mediajel Dashboard.

# Mediajel Tag 
1.	Log in to mediajel.io
2.	Go to Display>”wrench” icon>Universal Tag

![Woo1](https://user-images.githubusercontent.com/99343995/214873091-614e40e7-c6ab-41ae-b118-b2b13e95557f.jpg)

![Woo2](https://user-images.githubusercontent.com/99343995/214873160-435b64c7-bfc0-42f9-8346-ef23cfebf229.jpg)

3.	Fill up Ecommerce Cart Provider and App Id. Ecommerce Cart Provider can be acquired by right clicking the app then View page source. Then search for Cart Provider on the app by choosing from the dropdown on the Ecommerce Cart Provider (dashboard). For App Id, copy the client URL without https:// and ".com". Click Generate and copy the tag.

![Woo3](https://user-images.githubusercontent.com/99343995/214873310-226fd398-de2e-4e74-848d-78b6f688d498.jpg)

4.	Add the generated Mediajel Tag below. 

### (Mediajel Tag script Example)

function woocommerce_tracker() 

{ ?>

<!-- Header scripts go here -->

  <script src='https://tags.cnna.io/?appId=Test&environment=woocommerce'> </script>

<!-- Header scripts go here -->

<?php
  $product = array();
    global $wp_query;
    if( !empty( $wp_query->query_vars[ 'order-received' ] ) ) {
    $order = wc_get_order( $wp_query->query_vars[ 'order-received' ] );
    $items = $order->get_items();
    if(!empty($items)) {
      foreach($items as $item) {
        $product[] = $item->get_data();
      }
    }

    $check = get_post_meta( $order->get_id(), 'thank_you_page_check', true );
    if ( $check ) {
      return;
    }
    update_post_meta( $order->get_id(), 'thank_you_page_check', true );
?>
    <script> 
      var transactionOrder = <?php echo $order; ?>;
      var transactionItems = <?php echo json_encode($product); ?>;
    </script>
<?php }
}
add_action( 'wp_head', 'woocommerce_tracker' ); 





# Woocommerce/Wordpress Process

1.	Log in to Client’s Woocommerce/Wordpress web page.

2.	To add tag go to: Wordpress - Snippets - Add New. 

Note: if Snippets is not visible or not yet installed, go to Plugins and search for Snippets and install it.

   To Install Snippet:
    a.	Log into your WordPress admin.

    b.	Click Plugins.

    c.	Click Add New.

    d.	Search for Code Snippets.

    e.	Click Install Now under "Code Snippets"

    f.	Activate the plugin.
