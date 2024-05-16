Based on **Hexon** sitemap code

`<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:image="http://www.google.com/schemas/sitemap-image/1.1">
	<url>
	        <loc>http://yourdomain.nl/</loc>
	        <lastmod></lastmod>
	        <changefreq>monthly</changefreq>
	        <priority>0.8</priority>
	</url>
	<?php echo file_get_contents('https://www.voorraadmodule.nl/c456/sitemap.xml?include=true'); ?>
</urlset>`

I created a function to include the external sitemap into a custom sitemap:

`function generate_custom_sitemap() {
    // Fetch the external sitemap content
    $external_sitemap_content = file_get_contents('https://www.voorraadmodule.nl/c456/sitemap.xml?include=true');
    
    // Check if the content was successfully fetched
    if ($external_sitemap_content === FALSE) {
        return; // Handle error accordingly, maybe log it or show an error message
    }
    
    // Prepare the custom sitemap content
    $custom_sitemap = '<?xml version="1.0" encoding="UTF-8"?>';
    $custom_sitemap .= '<urlset xmlns="https://www.sitemaps.org/schemas/sitemap/0.9" xmlns:image="https://www.google.com/schemas/sitemap-image/1.1">';
    $custom_sitemap .= '<url>';
    $custom_sitemap .= '<loc>https://www.yourdomain.nl/</loc>';
    $custom_sitemap .= '<lastmod>' . date('c') . '</lastmod>';
    $custom_sitemap .= '<changefreq>monthly</changefreq>';
    $custom_sitemap .= '<priority>0.8</priority>';
    $custom_sitemap .= '</url>';
    $custom_sitemap .= $external_sitemap_content;
    $custom_sitemap .= '</urlset>';

    // Set the header to XML and output the custom sitemap
    header('Content-Type: application/xml');
    echo $custom_sitemap;
    exit;
}

// Hook the function to a custom endpoint in WordPress
add_action('init', function() {
    if (isset($_GET['custom_sitemap'])) {
        generate_custom_sitemap();
    }
});`

## How to Use:
1. Add the above code to your functions.php file in your active theme.
2. To view the custom sitemap, navigate to your website URL with the ?custom_sitemap parameter, like this: http://www.yourdomain.nl/?custom_sitemap
## Explanation:
1. Function Definition: The generate_custom_sitemap function is defined to fetch the external sitemap and combine it with your custom XML content.
2. Fetch Content: file_get_contents is used to fetch the external sitemap XML. Proper error handling is included to manage failures.
3. Build Sitemap: The custom XML content is concatenated with the fetched external content.
4. Output Sitemap: The custom sitemap is output with an XML header and the script exits.
5. Custom Endpoint: The function is hooked to the WordPress init action and checks if the custom_sitemap query parameter is present in the URL, triggering the sitemap generation.

After this I 

`add_filter( 'wpseo_sitemap_index', 'add_sitemap_custom_items' );
function add_sitemap_custom_items($sitemap_content) {
    // The URL of your custom sitemap
    $custom_sitemap_url = 'http://www.hulshofhorsetrucks.nl/?custom_sitemap';

    // Add the custom sitemap to the index
    $sitemap_custom_items = '<sitemap>';
    $sitemap_custom_items .= '<loc>' . htmlspecialchars($custom_sitemap_url) . '</loc>';
    $sitemap_custom_items .= '<lastmod>' . date('c') . '</lastmod>';
    $sitemap_custom_items .= '</sitemap>';

    return $sitemap_content . $sitemap_custom_items;
}`