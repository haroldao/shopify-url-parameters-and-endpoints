# Shopify URL parameters and endpoints


When working with Shopify URLs, you can use various query parameters and JSON endpoints to control the page behavior and interact with Shopify's storefront data. Below are some commonly used parameters and a list of useful (JSON) endpoints.


## Common Shopify URL parameters


<table>
  <tr><th width="450">Parameter</th><th>Description</th></tr>
  <tr><td><code>?_fd=0</code></td><td>Prevents domain forwarding, ensuring the URL remains unchanged when navigating between Shopify and your custom domain.</td></tr>
  <tr><td><code>?pb=0</code></td><td>Hides the Shopify preview bar, providing a cleaner view of the page, useful for screenshots or sharing the page without the preview tools visible.</td></tr>
  <tr><td><code>?view=&lt;view-name&gt;</code></td><td>Allows you to load a specific alternate template view for a page, useful for testing or displaying custom views (e.g., ?view=wholesale).</td></tr>
  <tr><td><code>?sort_by=&lt;filter&gt;</code></td><td>Applies a filter for the collection page, allowing users to sort or display items based on certain parameters (e.g., ?sort_by=price-ascending).</td></tr>
  <tr><td><code>?customer_posted=&lt;true|false&gt;</code></td><td>Used after submitting forms related to customer data (e.g., after submitting a contact form)</td></tr>
  <tr><td><code>?q=&lt;search-query&gt;</code></td><td>Performs a search on the store based on the query entered (e.g., ?q=shoes).</td></tr>
  <tr><td><code>?ab=&lt;?&gt;</code></td><td>Used to enable/disable the preview bar. (Deprecated as of <a href="https://shopify.dev/changelog/the-ab-cookie-will-no-longer-be-set">July 12, 2025</a>)</td></tr>
  <tr><td><code>?sc=&lt;?&gt;</code></td><td>Purpose unknown.</td></tr>
  <tr><td><code>?variant=&lt;variant-id&gt;</code></td><td>Automatically selects a specific variant on the product page when loading (e.g., ?variant=123456789).</td></tr>
  <tr><td><code>?selling_plan=&lt;selling_plan&gt;</code></td><td>Selects a specific selling plan (e.g., ?selling_plan=123456789).</td></tr>
  <tr><td><code>?checkout[shipping_address][country]=&lt;country&gt;</code></td><td>Prefills checkout fields, in this case, the shipping country.</td></tr>
  <tr><td><code>?preview_theme_id=&lt;theme-id&gt;</code></td><td>Allows you to preview a specific theme on your store without publishing it.</td></tr>
  <tr><td><code>?preview_privacy_banner=1</code></td><td>Allows you to preview the cookie privacy banner.</td></tr>
  <tr><td><code>?page=&lt;page-number&gt;</code></td><td>Used for pagination on collection pages, allowing users to navigate between multiple pages of products.</td></tr>
  <tr><td><code>?type=&lt;collection-type&gt;</code></td><td>Collection type query to filter products by specific types.</td></tr>
  <tr><td><code>?filter=&lt;filter-query&gt;</code></td><td>Applies filtering options to collections, such as price or tag filters.</td></tr>
  <tr><td><code>?limit=&lt;number&gt;</code></td><td>Applies a custom pagination limit. Useful for querying products on a store in bulk, or retrieving a small subset of products for a specific collection.</td></tr>
  <tr><td><code>?accelerated-checkout-preview=&lt;true|false&gt;</code></td><td>Toggle the accelerated checkout preview by setting it to true to enable or false to disable.</td></tr>
</table>


## Shopify endpoints


<table>
  <tr><th width="450">Endpoint</th><th>Description</th></tr>
  <tr><td><code>/cart/counts.json</code></td><td>Retrieves the current number of items in the cart in JSON format.</td></tr>
  <tr><td><code>/cart.js</code></td><td>Retrieves the full cart contents in JSON format, including items, quantities, and total price.</td></tr>
  <tr><td><code>/products/&lt;product-handle&gt;.js</code></td><td>Retrieves product details in JSON format, including variants, price, and availability.</td></tr>
  <tr><td><code>/collections/&lt;collection-handle&gt;/products.json</code></td><td>Retrieves a list of products within a specific collection.</td></tr>
  <tr><td><code>/search/suggest.json?q=&lt;query&gt;&amp;resources[type]=product</code></td><td>Provides product search suggestions in JSON format based on the query.</td></tr>
  <tr><td><code>/pages/&lt;page-handle&gt;.json</code></td><td>Retrieves details for a specific page in JSON format.</td></tr>
  <tr><td><code>/challenge</code></td><td>Redirects to a challenge page, which Shopify uses for security purposes, like verifying the user is human when suspicious behavior is detected.</td></tr>
  <tr><td><code>/variants/&lt;variant-id&gt;</code></td><td>Redirects to a product page with the variant preselected.</td></tr>
  <tr><td><code>/meta.json</code></td><td>Retrieves store metadata.</td></tr>
  <tr><td><code>/browsing_context_suggestions.json</code></td><td>Retrieves geolocation data.</td></tr>
  <tr><td><code>/products.json</code></td><td>Retrieves all products on the store (paginated).</td></tr>
</table>


<br>


**If you have any suggestions or improvements for this repository, feel free to open a pull request on GitHub!**



