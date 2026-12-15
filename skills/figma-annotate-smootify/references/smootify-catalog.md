# Smootify catalogue

GENERATO da `tools/contract-to-rules.ts`. Non modificare a mano.
Fonte: `v2/docs/markup-contract.md` §1 nel repo storefront (scritta dai sorgenti 2.0) · rigenerato il 2026-12-15.

Serve ad annotare i layer Figma: dice quale tag mettere in `@tag`, dentro cosa deve stare, cosa deve
contenere e quali attributi sono leciti in `@attr`.

## Come si annota un elemento Smootify

```
@tag: smootify-product @prop: string Product ID @bind: attr:data-id = Product ID
```

Ogni tag qui sotto è un custom tag: `@tag` basta, `@element` non si scrive (il suo valore,
`BY_CUSTOM_TAG`, contiene un underscore e arriverebbe come `BY\_CUSTOM\_TAG`). Il formato completo è in
`annotation-format.md`. Mai `data_whtml_builder`: cancella i tag custom e gli attributi non `data-*`.
Le righe con un selettore (`smootify-product[data-id="wishlist"]`, `[policy]`) sono un tag o un elemento
qualsiasi con quell'attributo.

**Per i valori degli attributi vale il glossario** (`glossary.json` + `glossary-errata.md`): dice su che
tipo di elemento va ogni valore e quali valori ripetono l'elemento. La sezione "Valori leciti" qui sotto
è solo l'elenco dei nomi.

## Elementi (96)

"Dentro" è vincolante: uno di quei contenitori deve essere un antenato. "Fuori contesto" dice cosa succede
se non c'è: si rimuove dalla pagina, resta inerte o dà errore.

| Tag | Cosa fa | Dentro | Deve contenere | Fuori contesto | Richiede | Attributi host |
|---|---|---|---|---|---|---|
| `[policy]` | Writes a shop policy body, in the page language, into the element. | ovunque | — | si rimuove | — | `policy` |
| `[popover][data-is="market-dialog"]` | Suggests the visitor's market once per browser, opening after a delay and after the cookie banner closes. | ovunque | — | resta inerte | — | `disable-blur`, `animation-name`, `animation-duration`, `delay` |
| `[wishlist="count"]` | Shows how many items the wishlist holds (products and variants); on a wishlist page opened from a shared link, how many the shared list holds. | ovunque | — | resta inerte | "Wishlist" | `wishlist` |
| `addon-checkbox` | Checkbox that adds the nested product as an add-on. The fields of every add-on widget can carry any Name (Webflow needs one). From mount they are named ##ignore-addon, which stays out of the cart line. Once the nested product loads, the checkbox becomes #addon|variantId|type|title|price, the quantity #quantity|variantId and the select #addon|SELECT|… (2.0). | `smootify-add-to-cart smootify-product`; non in `.w-condition-invisible` | `input[type="checkbox"]` | si rimuove | — | `quantity`, `id` |
| `addon-dropdown` | Webflow dropdown listing the nested product's variants as add-ons. | `smootify-add-to-cart smootify-product`; non in `.w-condition-invisible` | `.w-dropdown`, `.w-dropdown-link` | si rimuove | — | `quantity`, `show-price`, `allow-unselect`, `id` |
| `addon-popover` | Popover listing the nested product's variants as add-ons. | `smootify-add-to-cart smootify-product`; non in `.w-condition-invisible` | uno fra `[popover] a`, `[popover] button:not([popovertarget])` | si rimuove | — | `quantity`, `show-price`, `allow-unselect`, `id` |
| `addon-select` | Select whose options are the nested product's variants as add-ons. | `smootify-add-to-cart smootify-product`; non in `.w-condition-invisible` | `select` | si rimuove | — | `quantity`, `id` |
| `addon-swatches` | One button per value or variant of the nested product as add-ons. | `smootify-add-to-cart smootify-product`; non in `.w-condition-invisible` | `button:not([popovertarget])` | si rimuove | — | `quantity`, `allow-unselect`, `id` |
| `box-item` | One line of the box, cloned from the first box-item for each picked item. Inside cart-item the cart draws it instead: one copy per component of a line with components, a Magic Box or a Shopify fixed bundle, with no add-on (the Magic Box extension loads only where a smootify-magic-box is). | `smootify-magic-box-cart` o `cart-item` | — | resta inerte | — | `data-hash` |
| `button[data-is="direct-add-to-cart"]` | Button that adds the product's current variant to the cart without a form. | `smootify-product` | — | si rimuove | — | `data-is` |
| `button[data-is="preferences-button"]` | Opens the preferences panel of the page's cookie banner; shown only where the consent applies (2.0). | ovunque | — | si rimuove | — | `data-is` |
| `country-switcher` | Lists the market's countries in a Webflow dropdown or a popover and changes country on a pick; when Shopify has a language with the country's ISO code (IT → Italian) it changes language too. With Webflow Localization (a Webflow locale switcher, or the page's hreflang alternate links) the language goes through Webflow: the page moves to that language's locale (it-IT before it when the site has both), and without a locale for that language only the country changes. Generic build (Astro): the countries are the Shopify markets' (availableCountries of the localization); the locales are the site's [locales] a[hreflang] links, else the head's link[rel="alternate"][hreflang], and a pick that finds a locale for the country's ISO code (IT → the Italian page) changes the country, then the language, then goes to that page; without locales or without a matching one only the country changes and the page stays. On a site with locales the language and market links of [locales] (same page in the other language) are the way, since the country change alone leaves the page's language and prices out of step. | ovunque | uno fra `.w-dropdown .w-dropdown-link`, `[popover] :is(a, button:not([popovertarget]))` | si rimuove | — | — |
| `create-address` | Form that creates an address, with country and zone selects filled from the shop. | ovunque | `form`, `select[name="countryCode"]`, `select[name="zoneCode"]` | si rimuove | Customer Accounts | — |
| `customer-addresses` | Lists the customer's addresses, one row per address, with edit and delete forms armed. | ovunque | `customer-address` | si rimuove | Customer Accounts | — |
| `customer-draft-orders` | 2.0: paged list of the customer's draft orders (quotes: from the cart's quote, or made for them by the merchant), the newest first, one row per draft order. Shopify lists the ones the store sent (invoice sent, then completed) and those it keeps in review: a quote still open in the admin, a cart quote included, appears once the merchant sends its invoice (checked on the E2E store, 2026-10-14). Shopify answers it with the Customer Account API's draft orders permission (Headless channel); without it the list loads empty and sets neither has- nor no-draft-orders | ovunque | `customer-draft-order` | si rimuove | Customer Accounts | `limit` |
| `customer-metafields-editor` | Form that prefills and saves the customer's custom metafields; 2.0: once saved, the customer is read again and the form comes back 5 s after its success message. | ovunque | `form` | si rimuove | Customer Accounts | — |
| `customer-orders` | Paged list of the customer's orders, one row per order. | ovunque | `customer-order` | si rimuove | Customer Accounts | `limit` |
| `customer-subscribe-email` | Form that subscribes the customer to email marketing. | ovunque | `form` | si rimuove | Customer Accounts | — |
| `customer-subscriptions` | Paged list of the customer's subscription contracts, one row per contract. | ovunque | `customer-subscription` | si rimuove | Customer Accounts | `limit` |
| `customer-unsubscribe-email` | Form that unsubscribes the customer from email marketing. | ovunque | `form` | si rimuove | Customer Accounts | — |
| `customer-user-update` | Form that prefills and saves the customer's first and last name; 2.0: once saved, the customer is read again (every [customer] binding of the page follows) and the form comes back 5 s after its success message. | ovunque | `form`, `input[name="firstName"]`, `input[name="lastName"]` | si rimuove | Customer Accounts | — |
| `delete-address` | Form that deletes the address of its row and removes the row. | `customer-address` | `form` | si rimuove | Customer Accounts | — |
| `dynamic-property` | Form control configured by the product's property metaobject with the same label. | `smootify-product` | uno fra `input`, `select`, `button`, `.w-dropdown`, `[popover]` | si rimuove | — | `label`, `delete-parent` |
| `dynamic-swiper` | CMS items become Swiper slides, then Swiper starts with the params of an inner JSON script. | ovunque | `swiper-container` | si rimuove | — | — |
| `edit-address` | Form that edits the address of its row, prefilled by the address list. | `customer-address` | `form`, con `select[name="countryCode"]` anche `select[name="zoneCode"]` | si rimuove | Customer Accounts | — |
| `filter-checkbox` | Multi-choice facet: one checkbox label per facet value. | `smootify-search-discovery` | `form`, `label` | si rimuove | — | `label`, `custom-label`, `selected-value`, `allow-reset`, `show-count`, `hide-parenthesis` |
| `filter-dropdown` | Single-choice facet in a Webflow Dropdown; the toggle text shows the current value. | `smootify-search-discovery` | `form`, `.w-dropdown .w-dropdown-link` | si rimuove | — | `label`, `custom-label`, `selected-value`, `allow-reset`, `show-count`, `hide-parenthesis` |
| `filter-list` | Single-choice facet: one radio label per facet value. | `smootify-search-discovery` | `form`, `label` | si rimuove | — | `label`, `custom-label`, `selected-value`, `allow-reset`, `show-count`, `hide-parenthesis` |
| `filter-popover` | Single-choice facet in a popover; the trigger shows the current value, a pick closes it. | `smootify-search-discovery` | `form`, `[popover] :is(a, button:not([popovertarget]))` | si rimuove | — | `label`, `custom-label`, `selected-value`, `allow-reset`, `show-count`, `hide-parenthesis` |
| `filter-price` | Price range facet with two number inputs, two range handles and a progress bar. The handles move by whole units: with a bound in cents (Shopify's {"price":{"min":0,"max":179.99}}) they run from 0 to 180, a handle at its end means the facet's own bound (the search keeps the 179.99 products when only the other handle moves) and the number inputs and labels show 179.99; a typed number never narrows the range (1.x: the max handle stopped at 179). The host's hide-empty and hide-if-single leave it shown: Shopify gives the price range as one value with count 0 (2.0; 1.x hid it with either). | `smootify-search-discovery` | `form`, `form input[type="number"]`, `form input[type="range"]`, `[filter-price="progress"]` | si rimuove | — | `custom-label`, `selected-value`, `allow-reset`, `show-count`, `hide-parenthesis` |
| `filter-search` | Free-text query of the block; typing or submitting sets the search query, also in a collection (data-collection). | `smootify-search-discovery` | `form` | si rimuove | — | — |
| `filter-select` | Single-choice facet in a native select; the first option is the placeholder. | `smootify-search-discovery` | `form`, `select` | si rimuove | — | `label`, `custom-label`, `selected-value`, `allow-reset`, `show-count`, `hide-parenthesis` |
| `filter-swatches` | Facet as swatch buttons painted from the value's native swatch; a click toggles the value. | `smootify-search-discovery` | `form`, `button` | si rimuove | — | `label`, `custom-label`, `selected-value`, `allow-reset`, `show-count`, `hide-parenthesis`, `multiple` |
| `free-shipping-bar` | Shows the progress towards free shipping from the cart; 2.0: data-amount can give a threshold per currency (§2.11). | ovunque | — | resta inerte | — | `data-amount`, `data-quantity` |
| `gift-card-balance` | (HQ #73) A Webflow form where the visitor types a gift card code and reads its balance, without buying anything: Smootify asks Shopify with a throwaway cart that carries only that code, never the visitor's cart. On success [gift-card="balance"] and [gift-card="code"] are written (§2.11) and Webflow's success state shows; an unknown, disabled or expired code shows the form error, and so does a card used up: Shopify applies no card with a zero balance, the same answer as an unknown code (checked on the starter, 2026-10-16; beta.4's is-empty never showed and is gone). Every plan. Inside smootify-cart too (next to its gift card field): the cart never takes its form, field or form states as its own, as with a smootify-product. | ovunque | `form` | si rimuove | — | `data-error-not-found` |
| `judge-me-reviews` | Judge.me reviews widget for the product. | `smootify-product` | — | si rimuove | — | — |
| `judge-me-stars` | Judge.me stars badge for the product. | `smootify-product` | — | si rimuove | — | — |
| `klaviyo-back-in-stock` | Klaviyo back-in-stock form, in a dialog or popover, for the current variant. | `smootify-product` | `form`, `button[type="button"]`, uno fra `dialog`, `[popover]` | si rimuove | — | `data-company-id` |
| `location-switcher` | Lists the shop's pickup locations in a Webflow dropdown or a popover and changes location on a pick. | ovunque | uno fra `.w-dropdown .w-dropdown-link`, `[popover] :is(a, button:not([popovertarget]))` | si rimuove | — | — |
| `logout-form` | Clears the customer session and follows Shopify's logout url when there is one. | ovunque | `form` | si rimuove | — | — |
| `modal-backdrop` | Backdrop and animated panel of a <details> modal. | `details` | — | resta inerte | — | — |
| `order-edit-request` | 2.0: form where the customer asks to remove lines not yet shipped (Shopify's orderRequestEdit, removals only: the merchant resolves or declines it in the admin). Same rows and form as order-return, without reasons | `order-page` o `customer-order` | `form`, `request-line-item` | si rimuove | Customer Accounts | `is-requestable`, `has-request`, `loaded` |
| `order-page` | Renders the single order named in the page url. | ovunque | — | resta inerte | Customer Accounts | — |
| `order-return` | 2.0: form where the customer asks to return delivered lines of its order (Shopify's orderRequestReturn: the return reaches the admin as requested, the merchant approves it). Read once the order is painted: a request-line-item row per returnable line, with what can be returned; the form sends the rows asked for, then reads the order again. The form hides when nothing can be returned | `order-page` o `customer-order` | `form`, `request-line-item` | si rimuove | Customer Accounts | `is-requestable`, `has-request`, `loaded` |
| `passwordless-login` | Starts the Customer Accounts login when its form is submitted. | ovunque | `form` | si rimuove | Customer Accounts | — |
| `print-button` | Prints the printable-element its target names. | ovunque | — | si rimuove | — | `data-target` |
| `printable-element` | A region that a print-button prints alone. | ovunque | — | resta inerte | — | `id` |
| `product-slider` | At boot, each CMS item with a product card becomes a slide of a Webflow slider or Swiper. | ovunque | `.w-dyn-item smootify-product`, uno fra `.w-slider-mask .w-slide`, `swiper-container swiper-slide` | resta inerte | — | — |
| `quantity-input` | Number input with plus and minus buttons for a quantity. In a product, min, step and max come from the variant's quantity rules: Shopify's (B2B catalogs) together with the Smootify purchase rules (2.0, HQ #68), max from the stock without a rule maximum; a quantity the rules refuse moves to the nearest they take. | `smootify-product` o `cart-item` o `quick-order` | `input` | si rimuove | — | `data-disable-max` |
| `quick-order` | (HQ #59b) Every variant of a product in a table, with a quantity each (a quick order list). Its smootify-variant (without data-product-id) is the row: copied once per variant with the [variant="…"] values, data-id and the variant's state classes, is-active with a quantity. The row's quantity-input starts at 0 and takes 0 or what the Smootify purchase rules and Shopify's B2B quantity rule accept, up to the stock (a variant sold out takes none); its input keeps its own name, it is not the product form's quantity. [quick-order="add"] adds every row with a quantity in one addition, then empties the table; disabled while it is empty. data-sync ("false" turns it off): the rows show the cart's own lines of each variant (no properties, add-ons or box) and every change goes to the cart, 0 taking the line out; no add button then. A form inside takes pasted SKUs, one per line with its quantity ("TEE-S 4", any case): the rows of this product's SKUs take them; the others are the form error, data-error-not-found (default "SKU not found") followed by the SKUs. Asks Shopify for the volume pricing (§2.11). The [condition="…"] inside a row follow the row's variant (out-of-stock on a sold-out one), even inside a product page. Every plan. Keep it outside smootify-add-to-cart. | ovunque | `smootify-variant`, `quantity-input` | resta inerte | — | `data-product-id`, `data-sync`, `data-error-not-found` |
| `shipping-estimate` | (HQ #72) The delivery options of the cart before the checkout: a Webflow form with a country and a postal code. Smootify puts the address on the visitor's cart, and each [shipping-option="item"] copy shows one of Shopify's options with its price (§2.11); the one in the total takes is-selected, a click on another selects it. The total then holds that shipping (cart="shipping" shows it), and the checkout opens with that country, postal code and option (checked by Pietro on the E2E store, 2026-10-30). The options follow the cart: a line added, removed or changed asks again. An address already on the cart (typed before, a logged-in customer's) fills the form and shows its options at load. A country select the page leaves empty gets the countries of the shop's markets; without a country field the cart's country is used. The form stays visible (no success state). is-estimated on the host with options, no-options and the form error when Shopify has none for that address, is-loading while it asks. Shopify's rates need lines that ship: an empty cart asks nothing. Every plan. Inside smootify-cart too: the cart never takes its form, field or form states as its own. | ovunque | `form` | si rimuove | — | `data-error-no-options`, `data-free-text` |
| `smootify-account-component` | Embeds Shopify's account web component (login menu) while the visitor is logged out. | ovunque | — | si rimuove | Customer Accounts | — |
| `smootify-add-to-cart` | Product form that turns the selection into cart lines. | `smootify-product` | `form` | si rimuove | — | `use-magic-box`, `box-title`, `box-image`, `single-addon-swatch`, `allow-unavailable`, `avoid-option-update` |
| `smootify-cart` | Renders the cart and opens or closes it as a mini cart. | ovunque | — | resta inerte | — | `data-open`, `data-draft`, `data-free-gift`, `data-error-gift-card-not-found` |
| `smootify-collection` | One collection read from Shopify by data-id (numeric or gid; it wins over the handle) or data-handle, for what the Webflow CMS does not carry (its metafields, of any type) or a page without a CMS collection. Fields through [collection="…"] (§2.17), its metafields through [collection-metafield] / [if-collection-metafield] / [unless-collection-metafield] (§2.8, namespace default custom, asked for in the collection's own query); a field inside another smootify-collection belongs to that one. A smootify-metaobjects[data-type="metafield.<ns>.<key>"] inside lists that collection metafield's entries. Once drawn: data-collection-id (the gid), class loaded, event loaded (detail.collection), [skeleton] cleared. In the page's market and language. | ovunque | — | si rimuove | — | `data-id`, `data-handle` |
| `smootify-consent` | Cookie banner and preferences panel built in Webflow over Shopify's Customer Privacy API: shown while Shopify asks for consent and the visitor has not answered, the preferences while open. With button[data-is="preferences-button"] inside (one component, e.g. in the Footer, the banner in a [popover] or [consent-panel]) it stays for the button wherever the consent applies, the banner closed until asked; elsewhere it is hidden whole (2.0). | ovunque | — | resta inerte | — | — |
| `smootify-magic-box` | Build-a-box: the add-to-cart forms inside it add to the box instead of the cart. 2.0: its pieces stay through a reload or another page until the box goes to the cart (a week at most); the card (smootify-product) of a picked product takes is-in-box and data-in-box (how many of it); the total takes the box's discount only once the box can be bought. 2.0: data-unique, data-unique-per-category, data-all-categories and data-auto-remove-category are on with a value ("true") and off when empty (what a switched-off Webflow prop writes) or "false" in any case; 1.x took "false" as on. | ovunque | `smootify-magic-box-cart` | si rimuove | "Magic Box" | `data-handle`, `data-title`, `data-image`, `data-min`, `data-max`, `data-step`, `data-unique`, `data-unique-per-category`, `data-all-categories`, `data-auto-remove-category`, `data-only-one`, `data-only-one-per-category`, `data-full-error`, `data-too-many-error` |
| `smootify-magic-box-cart` | Box panel: picked items, counters, totals and the form that adds the whole box to the cart. | `smootify-magic-box` | `form`, `box-item` | si rimuove | "Magic Box" | `data-buy-now` |
| `smootify-metaobject` | One metaobject, written into its [metaobject] descendants. With data-handle-param the handle comes from that parameter of the page url (data-handle-param="l" on /list?l=giulia-birthday: a link to one entry, such as one a metaobject-creator form created), before data-id and data-handle, which stay the fallback; the handle only goes to the query, never into the page. Without the parameter (and no fallback) or with an unknown handle the element is removed like any not found: a message next to it can show with :has() (.list:not(:has(smootify-metaobject)) .not-found). | ovunque | — | si rimuove | — | `data-id`, `data-handle`, `data-handle-param`, `data-type` |
| `smootify-metaobjects` | Paged list of the metaobjects of a type, or of a product metafield, or (2.0) of a collection metafield: data-collection-id (numeric or gid; it wins over the handle) or data-collection-handle, else the data-id / data-handle of the smootify-collection around it. 2.0: data-type="metafield.<ns>.<key>" with data-parent-id="customer" lists the entries of the logged-in customer's metafield, such as metafield.smootify.gift_list, the entries a metaobject-creator[customer-field] made for them (newest first; logged out, or none yet: is-empty; an entry deleted in the admin is skipped). | ovunque | `smootify-metaobject` | si rimuove | — | `data-type`, `data-limit`, `data-product-id`, `data-parent-id`, `data-collection-id`, `data-collection-handle` |
| `smootify-price` | Writes the price, compare-at price and total of its scope into its children. Inside subscription-swatches it shows its own option's price whatever plan is chosen: in a plan's radio that plan, in the one-time tab or radio the price without a plan, and (2.0) in a group's tab link its first plan. | `smootify-product` o `smootify-variant` o `smootify-magic-box-cart` o `box-item` | — | resta inerte | — | `no-quantity`, `data-ignore`, `data-remove`, `data-replace`, `skeleton` |
| `smootify-product` | Loads a Shopify product into a scope and binds its descendants. | ovunque | — | si rimuove | — | `data-id`, `data-parent-id`, `limit`, `data-query`, `data-sort`, `data-collection-handle`, `data-repeat`, `hide-if-product-in-cart`, `data-new-days`, `skeleton` |
| `smootify-product[data-id="cart-complementary"]` | Card template repeated with the complementary products of the latest cart line. | ovunque | — | resta inerte | "Cart Upsell" | `data-id`, `limit` |
| `smootify-product[data-id="cart-related"]` | Card template repeated with the related products of the latest cart line. | ovunque | — | resta inerte | "Cart Upsell" | `data-id`, `limit` |
| `smootify-product[data-id="cart-upsell"]` | Alias of the cart-upsells card template (complementary and related). | ovunque | — | resta inerte | "Cart Upsell" | `data-id`, `limit` |
| `smootify-product[data-id="cart-upsells"]` | Card template repeated with the complementary and related products of the latest cart line. | ovunque | — | resta inerte | "Cart Upsell" | `data-id`, `limit` |
| `smootify-product[data-id="last-viewed"]` | Card template repeated once per recently viewed product (the first one in the page). | ovunque | — | resta inerte | "Last Viewed" | `data-id`, `limit` |
| `smootify-product[data-id="loader"]` | Design placeholder card (Webflow: CMS lists for SEO and no layout shift): a product source in the same slider fills the n-th one, which then loads that product; search & discovery and the search page replace the list's cards with their first results. Generic build (Astro): never needed. The card template of a list is the first smootify-product of the block, inside its .sm-dyn-item (any data-id, loader or not; findCardTemplate), cloned, and the other server-rendered cards of the list (with or without data-id="loader") stay until the first results replace them in one step (kept when they are the same products in the same order); a page the seed builder drew keeps the template in the list's comment (<!--Filtered Products…-->), and data-id="loader" is still ignored if the markup has it. There is no slider that a source expands into loader slides | `.w-slider` o `dynamic-swiper` o `smootify-search-discovery` o `smootify-search-page` | — | resta inerte | — | `data-id` |
| `smootify-product[data-id="wishlist"]` | Card template repeated once per saved product (the first one in the page); without a smootify-variant[data-product-id="wishlist"] also once per saved variant, as its product's card on that variant. A page opened from a wishlist-share link (?w=) shows that list instead of the visitor's, with body.is-shared-wishlist. | ovunque | — | resta inerte | "Wishlist" | `data-id` |
| `smootify-search` | Predictive search: products and query suggestions as the customer types, in a Webflow Dropdown or a popover. The search field is input[name="query"]; without one, the only text field (2.0), whatever its Webflow Name, is named query. A results popover (2.0) opens as the customer types, and also on a focus or click of the field, empty or not, so search-no-query shows its suggestions. | ovunque | uno fra `input[name="query"]`, `input[type="text"]`, `input[type="search"]`, `input:not([type])` | resta inerte | — | `limit` |
| `smootify-search-discovery` | Faceted product list: runs the search, renders the cards, active chips, count and pagination, and hosts the filter and sort widgets. auto-close-details here and allow-reset on a facet are on only with the value "true". | ovunque | `smootify-product` | si rimuove | — | `data-wait`, `limit`, `auto-close-details`, `disable-scroll`, `disable-scroll-on-load-more`, `avoid-webflow-restart`, `hide-empty`, `hide-if-single`, `sync-query-params`, `page-range`, `animation`, `easing`, `duration`, `stagger`, `data-expand`, `data-collection`, `data-vendor`, `data-tag`, `unavailable-products`, `body`, `menu` |
| `smootify-search-page` | Full search results page driven by the query in the url or its text inputs (2.0: type="search" too), filled with the query, with count and pagination. | ovunque | `smootify-product` | si rimuove | — | `data-wait`, `limit`, `disable-scroll`, `disable-scroll-on-load-more`, `auto-close-details`, `avoid-webflow-restart`, `page-range`, `animation`, `easing`, `duration`, `stagger`, `unavailable-products` |
| `smootify-shop-pay` | Shows Shopify's Shop Pay button for the current variant or the cart lines. The button fills the element whatever the display of its class (2.0): the element's width sizes the button. | `smootify-product` o `smootify-cart` | — | resta inerte | — | — |
| `smootify-toasts` | Short messages (toasts) when something happens on the page: an add to cart, a change the cart refused, a wishlist toggle, a Smootify form sent, a link copied; one clone of its [toast="…"] template per toast (no template, no toast; §2.14). Once per page, usually in a global component; shown in the top layer (a manual popover) above drawers and dialogs, placed by its class (bottom right until then) (2.0). | ovunque | `[toast]` | resta inerte | — | `data-duration`, `data-max` |
| `smootify-variant` | Repeats its block once per variant of a product. | ovunque | — | resta inerte | — | `data-product-id`, `unique-by` |
| `smootify-variant[data-product-id="wishlist"]` | Variant card template (its .w-dyn-item, else itself) repeated once per saved variant (the first one in the page), with the smootify-variant markup; without a smootify-product[data-id="wishlist"] also once per saved product, as the card of its first available variant. | ovunque | — | resta inerte | "Wishlist" | `data-product-id` |
| `sort-dropdown` | Sort options in a Webflow Dropdown; toggle text and data-selected show the current sort (2.0: the designer's text until the visitor sorts; 1.x emptied data-selected). | `smootify-search-discovery` | `form`, `.w-dropdown .w-dropdown-link` | si rimuove | — | `selected-value` |
| `sort-popover` | Sort options in a popover; the trigger shows the current sort (the designer's text until the visitor sorts), a pick closes it. | `smootify-search-discovery` | `form`, `[popover] :is(a, button:not([popovertarget]))` | si rimuove | — | `selected-value` |
| `sort-radio` | Sort options as one radio label each. | `smootify-search-discovery` | `form`, `label` | si rimuove | — | `selected-value` |
| `sort-select` | Sort options in a native select; the first option is the placeholder. | `smootify-search-discovery` | `form`, `select` | si rimuove | — | `selected-value` |
| `store-availability` | Shows pickup availability of the current variant, with an optional list of locations. | `smootify-product` | — | si rimuove | — | `disable-blur`, `animation-name`, `animation-duration` |
| `store-credit` | Shows the customer's store credit balance and transactions. | ovunque | — | si rimuove | Customer Accounts | — |
| `store-locator` | Shopify pickup locations on a Mapbox map, with a list filtered by a query field. | ovunque | `map` | si rimuove | "Store Locator" | `data-api-key`, `data-style`, `data-zoom`, `data-initial-zoom`, `data-fit-bounds`, `data-padding` |
| `subscription-activate` | Form that resumes the paused contract of its wrapper and reloads the page. | `customer-subscription` o `subscription-page` | `form` | si rimuove | Customer Accounts | — |
| `subscription-cancel` | Form that cancels the contract of its wrapper and reloads the page. | `customer-subscription` o `subscription-page` | `form` | si rimuove | Customer Accounts | — |
| `subscription-page` | Renders the single subscription contract named in the page url. | ovunque | — | resta inerte | Customer Accounts | — |
| `subscription-pause` | Form that pauses the active contract of its wrapper and reloads the page. | `customer-subscription` o `subscription-page` | `form` | si rimuove | Customer Accounts | — |
| `subscription-swatches` | Webflow tabs and radios that choose a selling plan. 2.0: hidden (display: none) while the variant has no plan, shown again for a variant with plans; a variant without the chosen plan drops it. | `smootify-product` | `.w-tabs`, `.w-tab-link`, `.w-tab-pane` | si rimuove | — | `auto-select-plan`, `auto-select-index`, `data-selected-group`, `data-selected-option-index` |
| `urgent-cart-countdown` | Counts down a cart reservation and empties the cart when it ends. | ovunque | — | resta inerte | — | `data-time`, `data-on-end`, `data-redirect-to` |
| `variant-dropdown` | Webflow dropdown whose links are the values of a product option. | `smootify-product`; non in `.w-condition-invisible` | `.w-dropdown`, `.w-dropdown-link` | si rimuove | — | `data-option`, `data-option-name`, `avoid-option-update` |
| `variant-popover` | Popover whose links or buttons are the values of a product option. | `smootify-product`; non in `.w-condition-invisible` | uno fra `[popover] a`, `[popover] button:not([popovertarget])` | si rimuove | — | `data-option`, `data-option-name`, `avoid-option-update` |
| `variant-selector` | Native select whose options are the values of a product option. | `smootify-product`; non in `.w-condition-invisible` | `select` | si rimuove | — | `data-option`, `data-option-name` |
| `variant-swatches` | One button per value of a product option. | `smootify-product`; non in `.w-condition-invisible` | `button:not([popovertarget])` | si rimuove | — | `data-option`, `data-option-name` |
| `webflow-form` | Generic Webflow form wrapper with success state and redirect, no request behind it. The tag is registered in the generic build too (no platform condition) and works the same there, with [form-done] / [form-fail] for the panels, but it only shows the success state and follows data-redirect: it sends nothing. For a form that goes somewhere on an Astro site, a plain <form> of the site's own (its endpoint or script, its [form-done] / [form-fail] panels shown by the site), or the server forms (metaobject-creator, newsletter-subscribe, field names in §2.13: their data lands in Shopify) | ovunque | `form` | si rimuove | — | — |
| `wishlist-share` | Shares a link to the wishlist page (data-page, else this page) that shows the visitor's saved products and variants to whoever opens it, no account needed (?w=: numbers for products, v + number for variants, at most 100, only ids read): the device's share sheet where there is one, else the link is copied (data-copy: always copied). On the shared page the toggles keep working on the visitor's own list. | ovunque | — | resta inerte | "Wishlist" | `data-page`, `data-copy`, `data-title` |
| `wishlist-toggle` | Adds or removes the product, or its current variant (data-use-variants), from the wishlist; inside a card of the wishlist page it works on the entry the card shows, product or variant. | `smootify-product` o `smootify-variant[data-product-id="wishlist"]` | — | si rimuove | "Wishlist" | `data-use-variants`, `data-animation-on`, `data-animation-off` |

## Elementi del piano `server` (18)

Presenti solo con il piano `server` (e l'estensione accesa); senza, vengono rimossi dalla pagina.

| Tag | Cosa fa | Dentro | Deve contenere | Fuori contesto | Richiede | Attributi host |
|---|---|---|---|---|---|---|
| `booking-calendar` | Shows the slots of a bookable product (its Booking schedule, set in the Shopify admin) for days days, the places left of each, the day in the site's language and the time in the place's time zone; picking a free slot books it as its container says. In a booking-form: the form books it. In a product's add to cart: adding the product holds the slot for the quantity and writes it on the product's lines (a paid appointment); no slot or a full one stops the addition with the message, and an addition that does not get in (Shopify refuses it) gives the slot back. In the cart: the picked slot is written on the cart (a pickup or delivery window) and held only when the visitor checks out, so picking holds no place; a slot taken by someone else meanwhile stops the checkout, with the message in [booking="error"], and with data-required the checkout stops until a slot is picked. The places are counted by Smootify: two visitors cannot book the last one. The availability is kept a minute, so pages opened again ask nothing. | `booking-form` o `smootify-add-to-cart` o `smootify-product` o `smootify-cart` | `[booking="day"] [booking="slot"]` | si rimuove | piano server + "Booking" | `data-product-id`, `days`, `property`, `data-required`, `data-error-required` |
| `booking-form` | Books the slot picked in its booking-calendar without a cart (an appointment): the booking, with the form's name, email, phone and note fields and the logged-in customer, is saved in the store's Bookings (Shopify admin → Content → Metaobjects) and shown in the Booking block of the product page in the Shopify admin. Webflow's success and error states show the answer; a slot that filled up meanwhile is the form error and the calendar shows its places again. | ovunque | `booking-calendar`, `form` | si rimuove | piano server + "Booking" | — |
| `configurator-checkbox` | Checkbox whose formula step is on while checked. | `smootify-add-to-cart` | `input[type="checkbox"]` | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-dimension` | Number inputs named after formula variables; the step is on when all hold valid numbers. | `smootify-add-to-cart` | `input[type="number"]` | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-dropdown` | Webflow dropdown over a hidden select whose chosen option carries the formula step. | `smootify-add-to-cart` | `select`, `.w-dropdown .w-dropdown-link` | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-field` | Groups configurator fields; has no effect of its own. Every configurator field counts the value it already has when it mounts (typed before the configurator loaded, restored by the browser on Back, a default value / checked / selected), as the add to cart sends it. | `smootify-add-to-cart` | — | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-file-input` | File uploader that is also a formula step, with the number of files as variable. | `smootify-add-to-cart` | — | si rimuove | piano server + "Product configurator" | `data-formula`, `name`, `data-multiple`, `data-required`, `data-preview`, `data-only-images`, `min-file-size`, `max-file-size`, `min-resolution`, `data-error-<code>` |
| `configurator-input` | Text input whose formula step is on while its value is valid, with its length as variable. 2.0: also letters, its characters without spaces ("Studio Rossi": length 12, letters 11). | `smootify-add-to-cart` | uno fra `input`, `textarea` | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-popover` | The configurator dropdown with its options in a popover. | `smootify-add-to-cart` | `select`, `[popover] :is(a, button:not([popovertarget]))` | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-radio` | Radios whose checked option carries the formula step. | `smootify-add-to-cart` | `input[type="radio"]` | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-select` | Select whose chosen option carries the formula step. | `smootify-add-to-cart` | `select` | si rimuove | piano server + "Product configurator" | `data-formula` |
| `configurator-share` | Shares a link to this page with the visitor's configuration: one url parameter per configurator field, named as its control (name: ?Engraving=abc&Finish=gloss&width=120), plus ?variant= when the product has more than one. A page opened from such a link starts every configurator field from its parameter, applied as a visitor would (the same input / change, so a value the field refuses stays off: below min, an option the select does not have; text cut at maxlength), and the price follows; names the page does not have are ignored, and a file stays out of the link (uploaded again). The device's share sheet where there is one, else the link is copied (data-copy: always copied). | `smootify-add-to-cart` | — | si rimuove | piano server + "Product configurator" | `data-copy`, `data-title` |
| `file-input` | Uploads files to Shopify and submits their gids as one form field. The saved files of its value show their file name, and their image when data-preview is set or (2.0) the designed item template has an [upload="preview"]. | `metaobject-creator` o `customer-metafields-editor` o `smootify-cart` | — | resta inerte | piano server | `name`, `value`, `data-multiple`, `data-required`, `data-preview`, `data-only-images`, `min-file-size`, `max-file-size`, `min-resolution`, `data-error-<code>` |
| `file-uploader` | Uploads files to Shopify and adds their names, gids and admin links to the cart line. | `smootify-add-to-cart` o `dynamic-property` | — | resta inerte | piano server + "Product File Upload" | `name`, `data-multiple`, `data-required`, `data-preview`, `data-only-images`, `min-file-size`, `max-file-size`, `min-resolution`, `data-error-<code>` |
| `metaobject-creator` | Creates a metaobject from a Webflow form: every filled field whose name does not start with _; a name the form repeats (a checkbox group with each checkbox's value, a multiple select) sends all its values; a lone checkbox sends true / false. The backend converts each value to its field type: rating from a number (the field's scale), list.* from repeated values, a comma separated text or a JSON array, boolean, number_decimal with a comma, url without https://, references from a numeric id, rich_text_field from lines (one paragraph each), money in the shop currency, date_time from datetime-local, dimension / volume / weight from "2.5 cm" (a select data-unit-for="<name>" gives the unit of that field, its own name is not sent); a value already in Shopify's format passes as it is. data-draft with a value ("true") saves a draft; empty (a switched-off Webflow prop) or "false" in any case saves it active (1.x: "false" made a draft). A definition without the publishable capability gets no status (data-draft is ignored there). The backend refuses Shopify's standard types (shopify--…), the app-reserved ones ($app:…) and Smootify's own (magic_box, combinations, dynamic_property, option), with the form error "This form cannot create entries of this metaobject type". customer-field="<key>": the entry belongs to the logged-in customer, written by the backend into that field (a customer reference) from the Customer Account token, never from the form; logged out the element is hidden and its form inert (is-customer while logged in), and a request without a valid token is refused ("Log in to send this form"). 2.0: with customer-field the backend also puts the entry, first, into the customer's metafield smootify.<type> (a list of references to that type, created the first time, at most 128: the oldest leave the list), which smootify-metaobjects[data-type="metafield.smootify.<type>"][data-parent-id="customer"] lists on the account pages. Once the entry is created: data-handle and is-created on the host, every a[data-handle-param="<param>"] inside (in the form's success state) links its page with ?<param>=<handle>, the page whose smootify-metaobject[data-handle-param] shows the entry (a gift list), and button[data-action="share"] shares that link: the device's share sheet where there is one, else it is copied (data-copy always copies, data-title titles the share), is-shared / is-copied on the button for two seconds. 2.0: input[type=number][data-quantity-for="<list key>"] beside each checkbox of that list (in the same product card) sends, under its own name, one JSON field {"<product id>": n} with the count of every checked product (at least 1; an unchecked one is left out), such as how many units a gift list asks for. | ovunque | `form` | si rimuove | piano server + "Metaobject creator" | `data-type`, `data-draft`, `customer-field`, `data-copy` |
| `metaobject-editor` | 2.0: the logged-in customer edits or deletes an entry they own, one a metaobject-creator[customer-field] made (a gift list, a warranty registration). The entry is the one smootify-metaobject would show: data-handle-param (the page url's parameter), else data-id, else data-handle, with data-type. Its form is filled with the entry (a text its value, a lone checkbox true, the checkboxes of a list the values in it, a radio or a select its value, a data-quantity-for input its product's count, a file-input its saved files) and sends its fields as metaobject-creator does, as an update. Only the customer whose id is in customer-field gets is-owner and a working form; anyone else, or logged out, gets neither (hidden by skeleton.css, form inert), and the backend checks the token's customer against the entry again ("This entry belongs to another customer"); the customer field itself never changes. button[data-action="delete"] deletes the entry, after data-confirm="<question>" when set, and takes it out of the customer's smootify.<type> list; then is-deleted on the host (form inert) and data-redirect="<url>" goes there; a refusal shows in the form's .w-form-fail. | ovunque | `form` | si rimuove | piano server + "Metaobject creator" | `data-type`, `customer-field`, `data-handle-param`, `data-id`, `data-handle`, `data-confirm` |
| `name-your-price` | Lets the customer type the unit price the product is added at. 2.0: not on a gift card product (Shopify issues the card for its variant's value whatever was paid): there it removes itself, and no price source (the configurator's either) changes a gift card's price. | `smootify-add-to-cart` | `input[type="number"]` | si rimuove | piano server + "Name your price" | `data-invalid-price` |
| `newsletter-subscribe` | Subscribes the email of a Webflow form to the newsletter. | ovunque | `form input[type="email"]` | si rimuove | piano server + "Newsletter Subscription" | `tags` |

## Tag marker (48)

Non sono custom element registrati: sono **template** che l'elemento che li legge clona o riempie. Si
annotano come gli altri, con il solo `@tag`.

- `[box-category]` — Attribute form of smootify-box-category. (dentro `smootify-magic-box`; letto da `smootify-magic-box`)
- `[consent-condition="sale-of-data"]` — Shown only in sale-of-data regions (CSS only). (dentro `smootify-consent`; letto da `smootify-consent`)
- `[consent-panel="banner"]` — Shown while the banner is required, hidden while the preferences panel is open (CSS only). (dentro `smootify-consent`; letto da `smootify-consent`)
- `[consent-panel="preferences"]` — Shown only while the preferences panel is open (CSS only). (dentro `smootify-consent`; letto da `smootify-consent`)
- `[popover][data-is="market-dialog"] button[data-action="continue"]` — Switches to the suggested market when it is not the current one, closes the suggestion and remembers it was seen; with a country-switcher inside the dialog it only closes (the visitor chooses there). Closing the dialog any other way stays on the market. (1.x: only closed) (dentro `[popover][data-is="market-dialog"]`; letto da `[popover][data-is="market-dialog"]`)
- `[upload="dropzone"]` — Drop and click area; defaults to the element itself. (dentro `file-uploader` o `file-input` o `configurator-file-input`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="error"]` — The item's error message, hidden without one. (dentro `[upload="item"]`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="errors"]` — Messages of the rejected files, hidden without any. (dentro `file-uploader` o `file-input` o `configurator-file-input`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="item"]` — Item template cloned per file; a minimal one is generated when missing. (dentro `file-uploader` o `file-input` o `configurator-file-input`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="list"]` — Holds one item per file; created when missing. (dentro `file-uploader` o `file-input` o `configurator-file-input`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="name"]` — File name. (dentro `[upload="item"]`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="preview"]` — Image preview of the file (img source or background image). (dentro `[upload="item"]`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="progress"]` — Upload progress (a progress element, or percentage text). (dentro `[upload="item"]`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="remove"]` — Removes the file. (dentro `[upload="item"]`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `[upload="size"]` — File size, hidden when unknown. (dentro `[upload="item"]`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `bundle-item` — Template of one item of a bundle line, cloned per item. (dentro `cart-item`; letto da `smootify-cart`)
- `cart-item` — Template of one cart line: the first is cloned per line, the others are removed. (dentro `smootify-cart`; letto da `smootify-cart`, `quantity-input`)
- `currency-code` — Text set to the current currency ISO code, anywhere in the document. With one country the switcher goes; a currency-code outside it still gets the currency (2.0). (dentro ovunque; letto da `country-switcher`)
- `customer-address` — Address row template, cloned once per address; 2.0: the customer's default address's row gets is-default (:60). (dentro `customer-addresses`; letto da `customer-addresses`, `delete-address`)
- `customer-draft-order` — 2.0: draft order row template, cloned once per draft order. (dentro `customer-draft-orders`; letto da `customer-draft-orders`)
- `customer-order` — Order row template, cloned once per order and painted like an order page. (dentro `customer-orders`; letto da `customer-orders`)
- `customer-subscription` — Subscription row template, cloned once per contract. (dentro `customer-subscriptions`; letto da `customer-subscriptions`, `subscription-activate`, `subscription-cancel`, `subscription-pause`)
- `empty-state` — Shown while the box, or the metaobject list, is empty (CSS). (dentro `smootify-magic-box-cart` o `smootify-metaobjects`; letto da `smootify-magic-box-cart`, `smootify-metaobjects`)
- `error-message` — Error text shown only while the field is invalid (CSS only): a value out of its limits, or (2.0) a required configurator-radio group with no choice, which marks its host is-invalid instead of the browser bubble until a radio is picked. The browser's own message never shows on these fields, so a design gives each one an error-message with its limits. (dentro `configurator-input` o `configurator-dimension` o `configurator-radio`; letto da `configurator-input`, `configurator-dimension`, `configurator-radio`)
- `input[type="file"]` — The file picker; created hidden when missing. (dentro `file-uploader` o `file-input` o `configurator-file-input`; letto da `file-uploader`, `file-input`, `configurator-file-input`)
- `items-list` — Shown while the box holds items (CSS on the box cart's is-empty). (dentro `smootify-magic-box-cart`; letto da `smootify-magic-box-cart`)
- `line-item` — Order line row template, cloned once per line of the order (2.0: or of the draft order). (dentro `customer-order` o `order-page` o `customer-draft-order`; letto da `order-page`, `customer-orders`, `customer-draft-orders`)
- `map` — Container the Mapbox map is drawn into. (dentro `store-locator`; letto da `store-locator`)
- `map-marker` — Marker template, one per location with coordinates. (dentro `store-locator`; letto da `store-locator`)
- `model-viewer` — 3D viewer Smootify creates for each 3D model of a product. (dentro `smootify-product`; letto da `smootify-product`)
- `order-fulfillment` — Fulfillment row template, cloned once per fulfillment of the order. (dentro `customer-order` o `order-page`; letto da `order-page`, `customer-orders`)
- `quantity-input script[type="application/json"]` — Quantity-break table applied to the configured price: each break's price applies from its min quantity (included) up to the next break. (dentro `smootify-add-to-cart`; letto da `configurator-input`, `configurator-checkbox`, `configurator-radio`, `configurator-select`, `configurator-dropdown`, `configurator-popover`, `configurator-dimension`, `configurator-file-input`)
- `request-line-item` — 2.0: row template of order-return / order-edit-request, cloned once per line that can be asked for, with [line-item="…"] (its quantity: how many can be asked for) and its fields (see the form fields). (dentro `order-return` o `order-edit-request`; letto da `order-return`, `order-edit-request`)
- `search-empty` — Shown only when a query returned no products. (dentro `smootify-search`; letto da `smootify-search`)
- `search-no-query` — Region shown only without a query; its suggested-query links set the query on click. (dentro `smootify-search`; letto da `smootify-search`)
- `search-result` — Result template, cloned per product and filled through its search bindings. (dentro `smootify-search`; letto da `smootify-search`)
- `search-suggestions` — Holds the suggested-query template, cloned per Shopify query suggestion; hidden when there are none. (dentro `smootify-search`; letto da `smootify-search`)
- `search-with-query` — Region shown only while there is a query; its first product card can be the result template. (dentro `smootify-search`; letto da `smootify-search`)
- `smootify-box-category` — A box category: its add-to-cart forms fill that category, the box moves to the next one. 2.0: is-complete while the box holds a piece of it, also on the .w-slide or the .w-tab-link that shows it (generic build: the [slider-track] > * slide or the [role="tab"]; when every category there has one). (dentro `smootify-magic-box`; letto da `smootify-magic-box`)
- `smootify-consent [data-action]` — Consent buttons (accept all, decline all, save choices, open preferences, close). (dentro `smootify-consent`; letto da `smootify-consent`)
- `smootify-consent [popover]` — Opened and closed with the banner; closed from outside it hides the banner for the page. (dentro `smootify-consent`; letto da `smootify-consent`)
- `smootify-consent input[type="checkbox"][name]` — Consent category checkboxes, mirrored from and saved to the current consent. (dentro `smootify-consent`; letto da `smootify-consent`)
- `store-credit-transaction` — Store credit transaction row template, cloned once per transaction. (dentro `store-credit`; letto da `store-credit`)
- `store-location` — Template of one pickup location row, cloned per location. (dentro `store-availability` o `store-locator`; letto da `store-availability`, `store-locator`)
- `store-popup` — Popup template bound to a location, opened on a marker click. (dentro `store-locator`; letto da `store-locator`)
- `subscription-line-item` — Contract line row template, cloned once per line of the contract. (dentro `customer-subscription` o `subscription-page`; letto da `subscription-page`, `customer-subscriptions`)
- `swiper-container` — Swiper Element container that receives the slides. (dentro `dynamic-swiper` o `product-slider`; letto da `dynamic-swiper`, `product-slider`, `smootify-product`)
- `swiper-slide` — Slide template, cloned once per CMS item or per extra product of a card. (dentro `swiper-container`; letto da `dynamic-swiper`, `product-slider`, `smootify-product`)

## Rimossi nella 2.0 (11)

Non annotarli mai: nella 2.0 non esistono più.

- `activate-form` → `passwordless-login`
- `add-to-wishlist` → `wishlist-toggle`
- `configurator-calculator` → nessun sostituto
- `copy-authorization` → nessun sostituto
- `dialog[is="market-dialog"]` → `[popover][data-is="market-dialog"]`
- `login-form` → `passwordless-login`
- `recover-form` → `passwordless-login`
- `register-form` → `passwordless-login`
- `reset-form` → `passwordless-login`
- `sm-debugger` → `smootify-debugger`
- `smootify-prop` → nessun sostituto

## Valori leciti per `@attr`

Dal glossario (`https://cdn.smootify.io/components-v2/glossary.json`), lo stesso che leggono la Designer App e le skill Figma. Qui solo i
nomi, attributo per attributo; dove va ogni valore (`inside`), su che elemento (`on`: `button` è solo un
elemento col tag button) e se ripete l'elemento lo dice il glossario, o `attributes` in `rules.json`.

### `address=…` (13)

`address1` · `address2` · `city` · `company` · `countryCode` · `firstName` · `formatted` · `id` · `lastName` · `name` · `phoneNumber` · `zip` · `zoneCode`

### `address-condition=…` (3)

`default` · `not-default` · `zone`

### `booking=…` (12)

`capacity` · `date` · `day` · `day-number` · `error` · `left` · `month` · `range` · `selection` · `slot` · `time` · `weekday`

### `box-condition=…` (4)

`can-purchase` · `cannot-purchase` · `category-complete` · `category-incomplete`

### `box-item=…` (6)

`category` · `image` · `price` · `quantity` · `title` · `total`

### `bundle=…` (2)

`images` · `total`

### `bundle-item=…` (7)

`image` · `price` · `quantity` · `subtotal` · `title` · `total` · `url`

### `bundle-limit=…` (3)

`above-units` · `current-total` · `missing-units`

### `cart=…` (11)

`compare-at-total` · `count` · `discount` · `duties` · `gift-card` · `pay-later` · `savings` · `shipping` · `subtotal` · `taxes` · `total`

### `cart-condition=…` (2)

`items-in-quote` · `no-items-in-quote`

### `cart-item=…` (19)

`compare-at-price` · `compare-at-total` · `discount` · `discount-percentage` · `image` · `options` · `price` · `product-image` · `quantity` · `savings` · `sku` · `subtotal` · `title` · `total` · `unit-price` · `url` · `variant-title` · `variant-url` · `vendor`

### `cart-item-condition=…` (2)

`free-gift` · `not-free-gift`

### `collection=…` (8)

`description` · `description-html` · `handle` · `image` · `seo-description` · `seo-title` · `title` · `url`

### `company=…` (1)

`name`

### `component=…` (5)

`image` · `quantity` · `title` · `url` · `variant`

### `condition=…` (39)

`above-bundle-limits` · `available-at-location` · `below-bundle-limits` · `disabled` · `fixed-price` · `has-cart-upsells` · `has-complementary` · `has-items-in-last-viewed` · `has-items-in-wishlist` · `has-price-breaks` · `has-related` · `in-backorder` · `in-stock` · `is-free` · `is-new` · `is-not-variable` · `is-paid` · `is-variable` · `last-in-stock` · `low-not-last-stock` · `low-stock` · `many-in-stock` · `no-items-in-last-viewed` · `no-items-in-wishlist` · `no-stores` · `no-subscription` · `not-available-as-local-pickup` · `not-available-at-location` · `not-in-backorder` · `not-new` · `not-on-sale` · `on-sale` · `out-of-stock` · `own-wishlist` · `product-available` · `product-unavailable` · `shared-wishlist` · `subscription` · `variable-price`

### `consent-condition=…` (1)

`sale-of-data`

### `consent-panel=…` (2)

`banner` · `preferences`

### `customer=…` (7)

`defaultAddress` · `display-name` · `email` · `first-name` · `last-name` · `phone` · `tags`

### `customer-condition=…` (16)

`email-not-subscribed` · `email-subscribed` · `has-addresses` · `has-draft-orders` · `has-names` · `has-orders` · `has-store-credit` · `has-subscriptions` · `logged-in` · `no-addresses` · `no-draft-orders` · `no-names` · `no-orders` · `no-store-credit` · `no-subscriptions` · `not-logged-in`

### `data-action=…` (24)

`accept` · `buy-again` · `close` · `close-cart` · `continue` · `coupon` · `decline` · `delete` · `gift-card` · `load` · `load-in-view` · `load-more` · `minus` · `next` · `open` · `open-cart` · `page` · `plus` · `preferences` · `prev` · `previous` · `remove` · `save` · `share`

### `data-format=…` (1)

`table`

### `data-prop=…` (23)

`compareAtPrice` · `compareAtTotal` · `currency-iso-code` · `currency-name` · `currency-symbol` · `currentQuantity` · `discount-amount` · `discount-percentage` · `flag` · `iso-code` · `left` · `leftQuantity` · `leftQuantityPercentage` · `leftQuantityWidth` · `maxQuantity` · `minQuantity` · `minutes` · `missingCategories` · `name` · `price` · `progress-width` · `seconds` · `total`

### `data-state=…` (2)

`default` · `loading`

### `discount=…` (2)

`amount` · `title`

### `draft-order=…` (17)

`billing-address` · `created-at` · `email` · `invoice-url` · `item-count` · `name` · `order-number` · `order-url` · `phone` · `shipping-address` · `status` · `subtotal-price` · `total-discounts` · `total-price` · `total-shipping` · `total-tax` · `updated-at`

### `draft-order-condition=…` (2)

`has-discounts` · `in-review`

### `filter=…` (9)

`active` · `active-count` · `active-label` · `count` · `empty-state` · `page-current` · `page-ellipsis` · `page-number` · `page-total`

### `filter-price=…` (3)

`from-label` · `progress` · `to-label`

### `free-shipping-condition=…` (2)

`free-shipping` · `needs-more`

### `fulfillment=…` (8)

`cancelledAt` · `estimatedDeliveryAt` · `latestShipmentStatus` · `status` · `trackingCompany` · `trackingNumber` · `trackingUrl` · `updatedAt`

### `gallery=…` (4)

`lightbox` · `lightboxes` · `slider` · `thumbnails`

### `gift-card=…` (3)

`amount` · `balance` · `code`

### `group-condition=…` (2)

`more-options` · `one-option`

### `if-credit=…` (1)

`expires`

### `if-credit-transaction=…` (1)

`expires`

### `include-media=…` (1)

``

### `line-item=…` (13)

`image` · `name` · `option` · `price` · `quantity` · `sku` · `title` · `totalDiscount` · `totalPrice` · `unitPrice` · `variant-title` · `variantTitle` · `vendor`

### `location=…` (8)

`address` · `country` · `directions-link` · `name` · `phone` · `pick-up-time` · `quantity` · `zip`

### `market-dialog=…` (6)

`country` · `currency` · `currency-name` · `currency-symbol` · `flag` · `language`

### `metaobject-quantity=…` (3)

`fulfilled` · `left` · `requested`

### `option=…` (11)

`bg-color` · `color` · `description` · `image` · `name` · `option1` · `option2` · `option3` · `price-difference` · `title` · `value`

### `option-variant=…` (1)

`image`

### `order=…` (25)

`billingAddress` · `cancelReason` · `canceledAt` · `createdAt` · `customerUrl` · `email` · `financialStatus` · `fulfillmentStatus` · `locationName` · `name` · `note` · `orderNumber` · `phone` · `poNumber` · `processedAt` · `shippingAddress` · `status` · `statusUrl` · `subtotalPrice` · `totalDiscounts` · `totalPrice` · `totalRefunded` · `totalShipping` · `totalTax` · `url`

### `order-condition=…` (1)

`has-fulfillments`

### `order-edit-request=…` (3)

`reason` · `request` · `status`

### `order-return=…` (5)

`created-at` · `name` · `reason` · `request` · `status`

### `policy=…` (8)

`contact-information` · `legal-notice` · `privacy` · `refund` · `shipping` · `subscription` · `terms` · `terms-of-sale`

### `price-break=…` (7)

`add` · `max` · `min` · `price` · `range` · `savings` · `total`

### `product=…` (26)

`category` · `collections` · `created-at` · `description` · `external-video` · `external-videos` · `first-collection` · `gallery` · `link` · `max-compare-at-price` · `max-price` · `min-available-price` · `min-compare-at-price` · `min-price` · `model` · `option-values` · `published-at` · `specific-image` · `stock` · `tags` · `title` · `type` · `url` · `vendor` · `video` · `videos`

### `quick-order=…` (6)

`add` · `error` · `line-total` · `pieces` · `price` · `total`

### `reference=…` (6)

`body` · `description` · `handle` · `image` · `title` · `url`

### `search=…` (15)

`collection` · `compare-at-price` · `count` · `empty-state` · `image` · `no-query` · `price` · `query` · `search-page` · `suggested-query` · `title` · `type` · `url` · `vendor` · `with-query`

### `selected-option=…` (5)

`bg-color` · `color` · `image` · `name` · `title`

### `shipping-option=…` (4)

`description` · `item` · `price` · `title`

### `skeleton=…` (5)

`block` · `button` · `hide` · `image` · `text`

### `store-credit=…` (2)

`balance` · `expirableBalance`

### `store-credit-transaction=…` (5)

`amount` · `balanceAfterTransaction` · `createdAt` · `event` · `expiresAt`

### `subscription=…` (17)

`billingAddress` · `billingInterval` · `cancelReason` · `createdAt` · `customerUrl` · `name` · `nextBillingDate` · `note` · `shippingAddress` · `shippingPrice` · `status` · `statusUrl` · `subtotalPrice` · `totalPrice` · `totalRefunded` · `totalTax` · `url`

### `subscription-group=…` (1)

`name`

### `swatch=…` (6)

`bg-color` · `color` · `description` · `image` · `name` · `title`

### `table=…` (3)

`cell` · `head` · `row`

### `toast=…` (7)

`added-to-cart` · `cart-error` · `error` · `form-sent` · `link-copied` · `wishlist-added` · `wishlist-removed`

### `toast-item=…` (7)

`count` · `image` · `message` · `price` · `quantity` · `title` · `variant-title`

### `upload=…` (10)

`dropzone` · `error` · `errors` · `item` · `list` · `name` · `preview` · `progress` · `remove` · `size`

### `variant=…` (28)

`barcode` · `components` · `discount-percentage` · `discounted-amount` · `id` · `image` · `number` · `option1-name` · `option1-value` · `option2-name` · `option2-value` · `option3-name` · `option3-value` · `pay-later` · `price-at-quantity` · `price-breaks` · `quantity-increment` · `quantity-max` · `quantity-min` · `sku` · `stock` · `swatch1` · `swatch2` · `swatch3` · `title` · `unit-price` · `url` · `weight`

### `variant-images=…` (2)

`` · `alt`

### `wishlist=…` (1)

`count`

### Solo build generica (17)

Non sono valori del glossario Webflow: li legge solo la build generica (sito Astro, sezione "Build generica (Astro)" qui sotto). Su un sito Webflow si ignorano.

`slider-track` · `slider-prev` · `slider-next` · `slider-dots` · `lightbox-item` · `form-done` · `form-fail` · `form-label` · `locales` · `data-tab` · `data-smootify-site` · `data-smootify-build` · `data-smootify-item-slug` · `data-smootify-products` · `data-smootify-collection` · `data-smootify-seed` · `data-smootify-hidden`

### Valori deprecati: non annotarli (3)

Venivano dalla 1.x o dalle prime 2.0: qualcuno funziona ancora, qualcuno non più. In un progetto si scrive sempre il sostituto.

- `product=images` → `[product="gallery"]`
- `product=media` → `[product="gallery"]`
- `address=territoryCode` → `[address="countryCode"]`

## Build generica (Astro)

Il runtime ha due build. Su un sito **Webflow** gli attributi di questa sezione vengono ignorati. Su un sito
**Astro** (build generica) non si usa nessuna classe `w-*`: dove Webflow ne legge una, la build generica legge
l'attributo qui sotto, o un elemento HTML nativo (`hidden`, `[popover]`, `<dialog>`, tab ARIA, controlli nativi).
Fonte: `v2/docs/markup-contract.md` §2.15 e §4.

### Attributi solo della build generica (15)

| Attributo | Dove va | Cosa fa | Sostituisce |
|---|---|---|---|
| `slider-track` | the scroll-snap container inside a slider (`[gallery="slider"]`, Magic Box navigation) | its children are the slides; Smootify clones the first one per media and goes to a slide by scrolling the track (the site's CSS gives it `overflow-x: auto` and `scroll-snap-type`) | `.w-slider-mask`, `.w-slide` |
| `slider-prev`, `slider-next` | buttons inside the slider | scroll the track by one slide; `disabled` + `aria-disabled="true"` at the ends | `.w-slider-arrow-left`, `.w-slider-arrow-right` |
| `slider-dots` | a container inside the slider, its first child the dot template | one dot per slide, with the slide's `data-id`; the current dot gets `aria-current="true"`; a click goes to its slide | `.w-slider-nav`, `.w-slider-dot`, `.w-active` |
| `lightbox-item` | a link (`<a>`) inside a slide, or the `[gallery="lightbox"]` / `[gallery="lightboxes"]` link itself (also the `[product="images"]` / `[product="media"]` element in lightbox mode) | Smootify writes, on that link: `href` = the full-size media (an image: its url, without the size of `max-width`; a video, an external video or a 3D model: its preview image), `data-media-type` = `image` / `video` / `external-video` / `model`, and `data-lightbox-group` = the gallery it pages through: one value per gallery (`smootify-gallery-N`, or `smootify-images-N` / `smootify-media-N`), the same on every slide link and every `[gallery="lightboxes"]` link of it. A `[gallery="lightbox"]` link (one link that opens every media) takes the first media and gets one hidden `<a lightbox-item data-smootify-lightbox-extra>` after it per other media, all in the group `<gallery group>-all`; they are rewritten on every render. With `variant-images` / `showOnlyActiveImages`, links of media that are not shown lose `data-lightbox-group`. No JSON, no viewer: the site's (a library or a `<dialog>`) reads `a[lightbox-item]` grouped by `data-lightbox-group`, and starts again on `smootify:render` (below) | `.w-lightbox` |
| `aria-current="true"` | the current option of a picker (`variant-popover`, `filter-popover`, `sort-popover`, country and location switchers…), and the current dot of a slider | the Webflow build marks it `w--current` (and `aria-current` / `aria-pressed`); the generic build only `aria-current="true"` (a button option too) | `.w--current` |
| `aria-expanded` | the `[popovertarget]` trigger of any popover | Smootify keeps it `true` / `false` with the popover's state (the HTML popover API does not) | Webflow's own |
| `form-done`, `form-fail` | elements next to the `<form>` in the form's host, `hidden` until shown | success / error panel: the error text in the last child, `role="alert"`; an empty cart shows `form-done` | `.w-form-done`, `.w-form-fail` |
| `form-label` | a `<span>` in the `<label>` of a native checkbox or radio that Smootify clones (facets, sort, add-ons, dynamic properties, plans, configurator) | receives the option's text (else the label's last text) | `.w-form-label` |
| `locales` | the site's language switcher | its `a[hreflang]` are the site's locales (else `link[rel="alternate"][hreflang]`) | `.w-locales-item` |
| `data-tab` | `[role="tab"]` and `[role="tabpanel"]` of WAI-ARIA tabs Smootify fills (`subscription-swatches`, Magic Box categories) | the key that pairs a tab with its panel (else `aria-controls`); Smootify runs the tabs: click, ArrowLeft/Right/Up/Down, Home, End (the tab with focus is shown), `aria-selected`, roving `tabindex`, `aria-controls` / `aria-labelledby` (ids written when missing or repeated), `hidden` on the panels not shown. Plans are native radios in a `<label>`, their text in `[form-label]` | `data-w-tab`, `.w-tabs` |
| `data-smootify-hidden` | written by Smootify only | marks the `hidden` Smootify set (empty binding, a condition, a product not found), so it removes only its own | `.w-dyn-bind-empty`, `.w-condition-invisible` |
| `data-smootify-site` | `<html>` (the loader writes it from its `data-site`) | the site id: licence `keys/<id>.json` | `data-wf-site` |
| `data-smootify-build` | `<html>` | the build date: licence cache-buster, persistent cache expiry | `Last Published:` |
| `data-smootify-item-slug` | `<html>` | the product page's handle | `data-wf-item-slug` |
| `data-smootify-products`, `data-smootify-collection`, `data-smootify-seed` | `<script type="application/json">` | the seed (§5.7); with `data-country` and `data-language` (no `data-country`: the shop's primary market, which a visitor with no country fits; `data-primary-market` is still read for pages built before 2.0's markets migration, the builder no longer writes it) | — |

La classe del confine di una card è `.sm-dyn-item` (anche in Webflow è già la classe degli
elementi non-CMS). L'evento del documento `smootify:render` parte dove la build Webflow riavvia
Webflow: uno script del sito rilegge quello che collega da sé (una lightbox, le sue animazioni).

### Altri attributi (entrambe le build) (4)

Non sono vocabolario di binding. La colonna "Build" dice chi li legge: `entrambe` o solo la `generica`.

| Attributo | Dove va | Cosa fa | Build |
|---|---|---|---|
| `data-fallback` | any element with a binding (`[product]`, `[variant]`, `[customer]`, `[metafield]`…) | text shown where the value is missing | entrambe |
| `hide-if-product-in-cart` | `smootify-product` | hides the card (its slide in a slider) while a cart line holds the product | entrambe |
| `limit` | `smootify-product` (`data-id="complementary"` / `"related"`), `smootify-search-discovery`, `smootify-search-page`, `smootify-search` | maximum number of products shown | entrambe |
| `tags` | `newsletter-subscribe` | comma list of tags the subscriber gets; removed after it is read | entrambe |

### Struttura Webflow → build generica (31)

"Cambia" dice cosa fa la build generica al posto della struttura Webflow: `invariata`, `sostituita` da un
attributo o da HTML nativo, `nessuna` (non serve più), `rimossa`.

| Struttura Webflow | Come la usa Smootify | Cambia | Build generica |
|---|---|---|---|
| `.w-dyn-item` | Card boundary: marked `w-dyn-bind-empty` when its product is not found, hidden (`display: none`) by `hide-if-product-in-cart`, repeat unit of `smootify-variant` and of the search & discovery results, moved into slides by `product-slider` / `dynamic-swiper`. A `smootify-product` inside one ignores `?variant=` | sostituita | `.sm-dyn-item` on the card (the class 2.0 already gives non-CMS items): same boundary; a product not found and `hide-if-product-in-cart` set `hidden` on it. Without one, the host itself |
| `.sm-dyn-item` | Non-CMS items that `dynamic-swiper` also turns into slides | sostituita | The card of a list (`cardSelector`); `dynamic-swiper` does not run in the generic build |
| `.w-dyn-list` | Removed after its `.w-dyn-item`s are moved into slider slides | nessuna | None: `dynamic-swiper` takes the `.sm-dyn-item`s and removes their parent only when it is left empty |
| `.w-dyn-bind-empty` | Webflow's "empty binding" class: added to the card of a product not found, cleared when content is bound and on every repeater template; the debugger reads it as "not found" | sostituita | The `hidden` attribute, set on the card of a product not found and on an element whose binding is empty, removed when content is bound. Smootify removes only the `hidden` it set (it marks it with `data-smootify-hidden`), never one the site wrote; the debugger reads the mark |
| `.w-condition-invisible` | Removed at boot inside every `smootify-product` (and inside `smootify-add-to-cart` before a submit); pickers and add-ons inside one do not mount; the option, metafield, reference, cart-item and facet bindings use it as their hide toggle. (1.x also had the typo `.w-condition-insibile`, gone) | sostituita | The `hidden` attribute (same mark), the hide toggle of the option, metafield, reference, cart-item and facet bindings. Nothing is removed at boot: Astro renders its conditions on the server. Pickers and add-ons inside an element with `hidden` at boot do not mount |
| `.w-dropdown`, `.w-dropdown-toggle`, `.w-dropdown-list`, `.w-dropdown-link`, `.w--open`, `.w--current` | Pickers (`variant-dropdown`, `addon-dropdown`, `filter-dropdown`, `sort-dropdown`, `country-switcher`, `location-switcher`, `configurator-dropdown`, `dynamic-property`) clone the first `.w-dropdown-link` per value, write the choice into the toggle's first text node, mark it `w--current` and close with a `w-close` event (1.x `w--close`). The cart (dropdown mode, detected by `.w-dropdown-toggle`) and the predictive search open it by poking the toggle (`mousedown`/`mouseup`/`tap`, plus jQuery `tap` when jQuery is there: no longer required) | sostituita | **Popover only** (next row): the `*-dropdown` pickers read the popover's parts like the `*-popover` ones; the current option gets `aria-current="true"` (not `w--current`), the trigger `aria-expanded`. The cart in dropdown mode is a `[popover]` cart, the predictive search calls `showPopover()`. No `.w-dropdown` code in the generic build: each `*-dropdown` tag (`variant-dropdown`, `addon-dropdown`, `sort-dropdown`, `filter-dropdown`, `configurator-dropdown`, and the `country-switcher`, `location-switcher` and `dynamic-property` Dropdown field) looks for a `.w-dropdown` first and, finding none, reads the `[popover]` it holds (for sort, filter and configurator); only a tag with neither removes itself (the `*-popover` twin needs the popover too) |
| `[popover]`, `div[popover].w-popover`, `[popovertarget]` | 2.0 alternative to `.w-dropdown`: the `*-popover` pickers and the cart overlay use the HTML popover API (native trigger, Escape, click outside); a popover keeps the transitions it was designed with (no gsap animation). CSS on every popover of the page, out of the design's way: no backdrop (`--smootify-backdrop-color` on the panel's class gives one, not to the popovers inside it; `store-availability` and the market dialog keep their light one); the browser's padding and border reset at zero specificity, so the panel's class wins; a closed panel stays hidden even with a display on its class, except where its class sets `--smootify-closed-display` (e.g. `flex` on desktop for filters that are a drawer on mobile; not inherited). `data-overflow-body` on a popover or a `dialog` stops the page scrolling under it while it is open, keeping the scrollbar's space (a cart drawer, a menu; an anchored popover leaves it off; `="false"` turns it off) | invariata | Unchanged (the generic build's only overlay besides `<dialog>`) |
| `.w-slider`, `.w-slider-mask`, `.w-slide`, `.w-slider-dot`, `.w-active`, `.w-slider-arrow-right` | `product-slider` slides, slides cloned by expanding sources, gallery slides; dots take the `data-id` of their slide to sync the variant image; Magic Box category navigation clicks dots and arrows. A redraw is Webflow `slider.destroy/redraw/ready` (debounced 15 ms) followed by the DOM event `wf.slider_restart`; 2.0: after it, the `.w-slider-arrow-left` / `-right` of a slider of one page (at most one `.w-slider-dot`: every card fits) get `is-disabled` and `aria-disabled="true"`, which a style can show | sostituita | Native scroll-snap slider (§2.15), inside the element that already says it is a slider (`[gallery="slider"]`, Magic Box navigation): slides = the children of its `[slider-track]` (the site's CSS gives it `overflow-x: auto; scroll-snap-type`), optional `[slider-prev]` / `[slider-next]` buttons and a `[slider-dots]` whose first child is the dot template. Smootify clones the slides and dots, goes to a slide by scrolling the track, marks the current dot `aria-current="true"` (dots keep their slide's `data-id`) and gives the arrows `disabled` + `aria-disabled` at the ends. Magic Box navigation uses the same parts. `product-slider` turns Webflow CMS lists into slides: it does nothing in the generic build (an Astro list is rendered into the track) |
| `dynamic-swiper swiper-container`, `swiper-slide`, `script[type="application/json"]` | `init="false"` first, Swiper's element bundle loaded in its own chunk, slides built from `.w-dyn-item` / `.sm-dyn-item`, params read from the JSON script (then removed), `initialize()`. A `dynamic-swiper` without `swiper-container` is removed | sostituita | Not run: the generic build replaces `product-slider` and `dynamic-swiper` with no-ops, so a list of cards in a slider takes the site's own slider; Smootify wires `[slider-track]` only in `[gallery="slider"]`, the media sliders and Magic Box |
| `.w-tabs`, `.w-tab-link`, `.w-tab-pane`, `.w--tab-active`, `.w--current`, `[data-w-tab]`, `.w-radio` | `subscription-swatches`: one tab and pane per selling-plan group keyed by `data-w-tab`, one `.w-radio` per plan (error without a link and a pane); Magic Box categories in tabs; redraw = Webflow `tabs.ready` (debounced 15 ms) | sostituita | WAI-ARIA tabs: `[role="tablist"]` of `[role="tab"]` (`aria-controls` → the pane's `id`, `aria-selected`) and `[role="tabpanel"]` (`hidden` when not selected), keyed by `data-tab` (not `data-w-tab`). The generic build runs the tabs itself (click, arrow keys): no other script needed. Plans are native `input[type="radio"]` |
| `.w-lightbox`, `script`, `.w-lightbox-embed` | The lightbox JSON is rewritten with the bound images and videos (a gallery links its lightboxes in one group), then Webflow `lightbox.ready()` (debounced 350 ms) | sostituita | No viewer in the generic build: the site brings its own (the Astro scaffold has a small `<dialog>` one). An `a[lightbox-item]` (§2.15; inside a slide, or the `[gallery="lightbox"]` / `[gallery="lightboxes"]` links themselves) gets `href` = the bound full-size media, `data-lightbox-group` for a gallery, and the DOM event `smootify:render` (row "Webflow modules restarted") tells the site's lightbox (a library or a `<dialog>`) to read them again |
| `.w-form-done`, `.w-form-fail` | Success / error panels: errors joined with `</br>` go into the last child's innerHTML and the panel gets `role="alert"`; an empty cart hides its form and shows `.w-form-done`; an empty quote hides it (CSS) | sostituita | `[form-done]` / `[form-fail]` next to the `<form>` in the form's host, with `hidden` until shown: the same error text in the last child and `role="alert"`; an empty cart hides its form and shows `[form-done]`; an empty quote hides it (CSS) |
| `.w-form-label`, `.w-form-formradioinput`, `.w-checkbox`, `.w-checkbox-input--inputType-custom`, `.w-radio`, `.w-form-formradioinput--inputType-custom`, `.w--redirected-checked` | Cloned form controls, their label text, and the custom checkbox / radio visual state | sostituita | Native controls: `<label><input type="checkbox\|radio"><span form-label>…</span></label>`. The cloned control's text goes into `[form-label]` (else the label's last text); its look comes from `:checked` / `:has(:checked)` in the site's CSS: Smootify only sets `checked` and dispatches `change`, no class to sync |
| `.w-locales-item a[hreflang]` | Webflow Localization switcher: a click changes the Shopify country and language, then navigates; on product / collection pages the hrefs get the translated handle and the missing `link[rel="alternate"]` are added; its presence makes the page language the market language | sostituita | `a[hreflang]` inside `[locales]` (the site's language switcher), otherwise `link[rel="alternate"][hreflang]` as today; same translated handles and missing alternates |
| `[policy]`, `.w-richtext[policy]` | Shop policy body written into any element, `.w-richtext` is no longer required; unknown or empty policies remove the element | invariata | Unchanged |
| `.w-file-upload-input[data-name]` | Cart attribute from a Webflow file upload: the uploaded file url in `data-value`, else the file name | sostituita | `input[type="file"][data-name]`: the uploaded file url in `data-value` (Server upload add-on), else the file name |
| `.w-nav[is-modal]`, `[data-nav-menu-open]`, `.w-nav-overlay` | Nav used as a modal (CSS: fixed overlay, page scroll locked); `smootify-search-discovery [data-nav-menu-open]` with `body="no-scroll"` / `menu="full-height"`; the restart readies Webflow `navbar` for the navs Smootify cloned | nessuna | None: a menu is a `[popover]` or a `<dialog>` with `data-overflow-body` (2.0); search & discovery's `body="no-scroll"` reads the open popover/dialog instead of `[data-nav-menu-open]` |
| `[data-ix-trigger="smootifyFirstWebflowRestart"]` | Elements `.click()`-ed once after the first Webflow restart; the IX3 event `firstWebflowReload` is emitted too, plus a DOM event `firstWebflowReload` on `document` | nessuna | None. The generic build dispatches the DOM event `smootify:render` on `document` where the Webflow build restarts Webflow (row "Webflow modules restarted") |
| `script[type="smootify-load"]` | Deferred script, run after `smootify:loaded`: a new `script` with the same attributes, `type` = its `data-type` (default `text/javascript`), `defer`/`async` removed, inserted after the original, which is removed | invariata | Unchanged |
| `data-wf-site`, `<html>` | Project id → `https://cdn.smootify.io/keys/<id>.json?v=<publish date>` | sostituita | `data-smootify-site` on `<html>` (the loader writes it from its `data-site` when missing): same 24-character id, same `keys/<id>.json` |
| `data-wf-domain`, `<html>` | Dev-mode detection on `localhost` (a `.webflow.io` domain) | nessuna | None: free domains with the badge = `localhost` and the Cloudflare preview domain (`*.workers.dev`; Astro sites are hosted on Cloudflare only, and `*.webflow.io` is not free in the generic build); a paid plan on the registered domain. `w` is the key of the licence (`cdn.smootify.io/keys/<id>.json`, set from the dashboard) that holds the site's production domain(s), `\|`-separated, whatever the platform, so the row reads the same for Astro. It is matched exactly, with `www.` normalised on both sides: the scheme and a trailing `/` are dropped, the apex and `www.` are the same host (`example.com` authorises `example.com` and `www.example.com`), and any other subdomain (`shop.example.com`, a language subdomain) needs its own entry; no wildcard. The server extensions compare `w` with the bare hostname |
| `data-wf-locale`, `<html>` | Initial language and country | sostituita | `html[lang]` (`fr-CA`: language and country) |
| `data-wf-item-slug`, `<html>` | The CMS item slug: the product whose handle it is gets every variant (product page), is recorded by Last Viewed, and its handle is translated for the locale links | sostituita | `data-smootify-item-slug` on `<html>` (the product page's handle) |
| `html[lang]` | Language base and market language; `zh-hans` / `zh-hant` special-cased; `Shopify.locale` / `Shopify.country` | invariata | Unchanged |
| `data-wg-translated`, `<html>` | Weglot: requests wait until Weglot has translated the page; relaxes the domain authorisation (language subdomains) | invariata | Unchanged (Weglot is not Webflow) |
| `#weglot-data` | `settings.language_from` → language base | invariata | Unchanged |
| `link[rel="alternate"][hreflang]`, `x-default` | Language base and initial locale; missing alternates are injected for translated product and collection pages | invariata | Unchanged |
| `data-add-taxes`, `data-tax-rate`, `<html>` | **2.0: removed** — ignored: prices are shown as Shopify sends them (tax-inclusive prices are a Shopify setting); the debugger flags the attributes | rimossa | Removed (as in the Webflow build) |
| `Last Published:` | Publish date: cache-busting key of the licence fetch, and entries of the persistent cache older than it expire (1.x `sm-v1` Cache Storage, deleted by 2.0) | sostituita | `data-smootify-build` on `<html>` (the build date the Astro integration writes) |
| `<html>`, `wf-restarted`, `--scrollbar-width` | `wf-restarted` after the first restart; the scrollbar width as a CSS variable at boot | sostituita | `--scrollbar-width` only |
| Webflow modules restarted | `lightbox`, `slider`, `dropdown`, `navbar` (2.0), `tabs`, `rive`, `ix2`, `ix3`, debounced 400 ms and one at a time, then `readystatechange` + `resize` and the DOM event `wf.restart`. IX2 waits up to 3 s for page-load and scroll-into-view animations still running and does not replay the ones that fired; IX3 registers again every interaction but `wf:load` and scroll ones already passed. Runs after renders that created nodes (gallery, cart, search results unless `avoid-webflow-restart`, addresses, metaobjects), after every product load only with `webflowRestartAlways`; `avoidWebflowIXRestart` skips IX2/IX3 | nessuna | None. The DOM event `smootify:render` on `document`, after the same renders (debounced 400 ms, `detail.nodes` is empty), so a site script can wire what it needs (lightbox, its own animations). `avoid-webflow-restart` keeps its meaning: the results render of that `smootify-search-discovery` / `smootify-search-page` does not call the restart, so it fires no `smootify:render`; the other renders (product, gallery, cart, metaobjects, addresses) still can, and the 400 ms debounce merges them. There is no generic-named twin |

## Classi di stato

Scritte da Smootify a runtime sull'host. Non vanno messe in `@style`: servono per disegnare gli stati.

- `smootify-product` → `loaded`, `w-dyn-bind-empty`, `price-varies`, `is-variable`, `has-subscription`, `is-on-sale`, `is-free`, `is-available`, `is-not-available`, `not-existing-variant`, `is-currently-out-of-stock`, `many-in-stock`, `last-in-stock`, `low-stock`, `low-not-last-stock`, `is-new`, `has-price-breaks`
- `smootify-variant` → `loaded`, `is-on-sale`, `is-available`, `is-not-available`, `last-in-stock`, `low-stock`, `not-existing-variant`
- `smootify-cart` → `loaded`, `is-rendered`, `is-empty-cart`, `has-taxes`, `has-empty-quote`
- `smootify-search-discovery` → `inited`, `empty`, `is-filtered`, `has-pagination`, `has-page-numbers`, `is-single-result`
- `smootify-search-page` → `inited`, `is-empty`, `is-filtered`, `has-pagination`, `has-page-numbers`, `has-query`, `is-single-result`

## Campi dei form (46)

Il **Name** di ogni campo (impostazione del campo in Webflow, non un attributo custom) dice a Smootify cosa
contiene. Si annota con `@attr: name=<Name>` sul campo, scritto esattamente come qui: maiuscole comprese.
"—" vuol dire che l'elemento non legge campi; "any other name" dice cosa succede ai nomi non elencati.

### `booking-form`

- `name`, `email`, `phone`, `note` (any case: Webflow's `Name`, `Email` work) — text, email, tel, textarea — written on the Booking entry the submit creates in the store, trimmed; an empty value is not sent
- any other name — not sent: only these four reach the store

### `configurator-checkbox`

- the `data-name`, else the `name`, of the first named element — any — the step name the formulas use

### `configurator-dimension`

- each `input[type="number"]` (its `name`) — number — **obbligatorio** (removed without one) — the formula variable of that value; the other inputs are removed

### `configurator-dropdown`

- the `data-name`, else the `name`, of the first named element — any — the step name the formulas use

### `configurator-file-input`

- the element's `name`, else its `input[type="file"]`'s — file — the field the uploaded files are sent under; the file input itself loses its name

### `configurator-input`

- the `data-name`, else the `name`, of the first named element — any — the step name the formulas use

### `configurator-popover`

- the `data-name`, else the `name`, of the first named element — any — the step name the formulas use

### `configurator-radio`

- the `data-name`, else the `name`, of the first named element — any — the step name the formulas use

### `configurator-select`

- the `data-name`, else the `name`, of the first named element — any — the step name the formulas use

### `create-address`

- `countryCode` — select — **obbligatorio** (removed without it) — the country, made required (1.x and the first 2.0 builds: `territoryCode`, which Shopify deprecated; the debugger flags it); Smootify fills the options with the countries the shop ships to, keeping an option without a value as the placeholder
- `zoneCode` — select — **obbligatorio** (removed without it) — the province or state; Smootify replaces every option with the zones of the chosen country, the select is required only when the country has zones, and the host has `no-zone` until it does
- `firstName`, `lastName`, `company`, `address1`, `address2`, `city`, `zip` — text — the address lines; in `edit-address` every field named like a key of the address is prefilled
- `phoneNumber` — text — the phone, sent without spaces
- `defaultAddress` — checkbox — checked: the address becomes the default; unchecked: the default stays
- any other name — sent to Shopify, which refuses the address: leave it out

### `customer-metafields-editor`

- any name: the metafield key — text, textarea, select, radio, checkbox, `file-input` — saves the customer metafield `custom.<key>`, the key being the snake_case of `data-name` (the `name` as written without it), and is prefilled from it, select and textarea included; a lone checkbox saves `true` checked and `false` unchecked; names starting with `_` are not saved, and a repeated name keeps its last value. 2.0: a field sent empty (a text cleared, the last file removed from a `file-input`) empties its metafield (deleted: Shopify takes no empty value); a field a condition hides is left alone

### `customer-subscribe-email`

Non legge campi: the submit subscribes or unsubscribes the logged-in customer.

### `customer-unsubscribe-email`

Non legge campi: the submit subscribes or unsubscribes the logged-in customer.

### `customer-user-update`

- `firstName`, `lastName` — text input — **obbligatorio** (removed without either) — the customer's first and last name, prefilled when the customer has one and the field is not focused
- any other name — not sent: only the first and last name go to Shopify

### `delete-address`

- `id` — hidden — the address deleted; the form of the default address is removed

### `edit-address`

- `countryCode` — select — **obbligatorio** (removed without it) — the country, made required (1.x and the first 2.0 builds: `territoryCode`, which Shopify deprecated; the debugger flags it); Smootify fills the options with the countries the shop ships to, keeping an option without a value as the placeholder
- `zoneCode` — select — **obbligatorio** (removed without it) — the province or state; Smootify replaces every option with the zones of the chosen country, the select is required only when the country has zones, and the host has `no-zone` until it does
- `firstName`, `lastName`, `company`, `address1`, `address2`, `city`, `zip` — text — the address lines; in `edit-address` every field named like a key of the address is prefilled
- `phoneNumber` — text — the phone, sent without spaces
- `defaultAddress` — checkbox — checked: the address becomes the default; unchecked: the default stays
- any other name — sent to Shopify, which refuses the address: leave it out
- `id` — hidden — the address updated

### `file-input`

- the element's `name`, else its `input[type="file"]`'s — file — the field the uploaded files are sent under; the file input itself loses its name

### `file-uploader`

- the element's `name`, else its `input[type="file"]`'s — file — the field the uploaded files are sent under; the file input itself loses its name

### `filter-price`

Non legge campi: reads no name: the inputs by type and order.

### `filter-search`

- every input but the submit (any name) — text — renamed `query`; the first one sets the search & discovery query

### `gift-card-balance`

- a field named `code`, `gift card`, `gift-card`, `gift_card`, `giftcard`, `giftcardcode` or `gift card code` (any case), else the first one filled — text — **obbligatorio** (the not-found error without it) — the gift card code, trimmed, in any case (Shopify ignores case); every other field is ignored

### `klaviyo-back-in-stock`

- `email` (any case), else the first `input[type="email"]` — text or email — **obbligatorio** ("Invalid Email" without it) — the address Klaviyo alerts (Webflow's default Email field works: `data-name="Email"`); every other field is ignored

### `logout-form`

Non legge campi: the submit logs out and follows Shopify's logout url.

### `metaobject-creator`

- any name: the field key — any — the metaobject field whose key is the snake_case of `data-name` ("Serial number" → `serial_number`, as `customer-metafields-editor`), else the `name`; names starting with `_` and empty values are not sent; a repeated name sends a list, a lone checkbox `true` / `false`, a `[data-unit-for]` field adds its unit to that field and is not sent itself, a `file-input[data-multiple]` a list of file gids; 2.0: the `data-quantity-for="<list key>"` number inputs of one name send one JSON field `{"<product id>": n}` for the checked products of that list

### `metaobject-editor`

- as `metaobject-creator` — any — as `metaobject-creator`, filled with the entry first; the `customer-field` key is ignored

### `name-your-price`

- the first `input[type="number"]` (any name) — number — **obbligatorio** (removed without it) — the unit price, bounded by its `min` / `max`; never a line property

### `newsletter-subscribe`

- the first `input[type="email"]` (any name) — email — **obbligatorio** (removed without it) — renamed `email`: the address subscribed; every other field is ignored

### `order-edit-request`

- `quantity` (in each `request-line-item`) — number input or select — how many of the line are asked for, kept between 0 and what the line allows (`max` written; a select gets its options, from 1 with a checkbox, else 0)
- a checkbox (in each `request-line-item`, any name) — checkbox — the row is asked for only while ticked: its `quantity` field, else all of the line

### `order-return`

- `quantity` (in each `request-line-item`) — number input or select — how many of the line are asked for, kept between 0 and what the line allows (`max` written; a select gets its options, from 1 with a checkbox, else 0)
- a checkbox (in each `request-line-item`, any name) — checkbox — the row is asked for only while ticked: its `quantity` field, else all of the line
- `reason` (in each `request-line-item`) — select — **obbligatorio** (, when it offers reasons: Shopify refuses a return line without one, so a row asked for without it shows "Choose a reason for <title>" in `.w-form-fail` and nothing is sent) — filled with the return reasons Shopify suggests for the line's product category, after the designer's first option when its value is empty (`Choose a reason`), the visitor's choice kept when the order is read again; hidden and disabled when Shopify suggests none
- `note` (in each `request-line-item`) — textarea or text input — the customer's note on the line, up to 300 characters

### `passwordless-login`

Non legge campi: the submit starts the Customer Accounts login.

### `quick-order`

- the first field filled (a textarea) — textarea or text — the pasted SKUs: one per line, the quantity after a space, tab, comma or semicolon (`x` before it works: "TEE-S x 4"), 1 without one; the same SKU twice adds up

### `shipping-estimate`

- a field named `country`, `country code`, `paese` or `nazione`; `zip`, `zip code`, `postal code`, `postcode` or `cap`; `province`, `state`, `region` or `provincia` (any case, a space or `_` in the two-word names) — select or text; text — the country as its two-letter ISO code (the value of a select option: Smootify fills an empty select with the market countries), the postal code and the province code, trimmed; every other field is ignored

### `smootify-add-to-cart`

- `quantity` — number (`quantity-input`) — the quantity of the line
- `sellingPlanId` — radio or select (written by `subscription-swatches`) — the selling plan of the line
- `option1`, `option2`, `option3` — select — a bare `select[name="optionN"]` picks that option; never a line property
- `Recipient email` — email — gift card: Shopify sends the card to this address
- `Recipient name` — text — gift card: the recipient's name, in the email Shopify sends with the card (with a filled `Recipient email`)
- `Message` — text or textarea — gift card: the message in that email
- `Send on` — date — gift card: the day the card is sent (Smootify sets today as the minimum)
- `buy-now` (submit button) — button — the line goes straight to checkout
- any Name on a field of an add-on widget (`addon-checkbox`, `addon-select`, `addon-dropdown`, `addon-popover`, `addon-swatches`, the add-on's `quantity-input`) — any — never a property of the main line, whatever the Name (Webflow needs one). From mount the widget names its fields `##ignore-addon`, left out of the line; once the add-on's product loads they get the names of the add-on line (2.0). The add-on's `quantity-input`: the quantity per unit of the main product, so the add-on's line and the form's total take it times the main quantity and follow it (2.0); with `quantity="total"` on the picker the add-on's total, not multiplied (2.0). Without one the add-on follows the main quantity. 1.x's `addon-type` is ignored (the debugger points it out). Any add-on widget puts the form in box mode (`use-magic-box`, as 1.x): main line and add-ons go in as one box, and the box's quantity is not changed in the cart; separate add-on lines (a `default` line of its own, a `bundle` grouped and scaled by `_bundledQuantity`) come only from `#addon|…` fields written by hand, without widgets
- any other name, or `properties[Name]` — any — a line item property named as the field's `data-name`; a checkbox with `data-name` sends its `data-value`, else `✓`; a file is sent as JSON; empty values are not sent; a name starting with `_` is hidden at checkout and in the cart

### `smootify-cart`

- `note` — textarea or input — the order note, saved before checkout and prefilled; a field whose name is `Note` becomes `note` (1.x read only a textarea)
- `coupon` — text — a discount code, applied by `button[data-action="coupon"]` or Enter, cleared after; a field whose name is `Coupon` becomes `coupon`
- `gift-card` (or `Gift Card`) — text — a gift card code, applied by `button[data-action="gift-card"]` (Enter only with `gift-card`)
- `email` — email — with a quote (`draft-order`): the email of the draft order (the logged-in customer otherwise); without a quote a cart attribute
- `quantity` — number — inside a cart line: that line's quantity
- `draft-order` (submit button) — button — sends the cart as a quote (draft order) instead of the checkout
- any other name — any — a cart attribute named as the field's `data-name`, saved before checkout; refilled for text, textarea, select, radio and checkbox; a multiple select is joined with `,`

### `smootify-consent`

- `analytics`, `marketing`, `preferences`, `sale_of_data` (or `saleOfData`) — checkbox (`name` exactly) — checked: that kind of tracking is allowed, saved by `[data-action="save"]`; the boxes follow the stored consent, Webflow's custom checkbox included

### `smootify-magic-box-cart`

- `buy-now` (submit button) — button — the box goes straight to checkout (or `data-buy-now="true"` on `smootify-magic-box-cart` itself: every submit goes to checkout; an empty value does nothing)
- any name — any — a property of the box's first line, named as the field's `data-name`; empty values are not sent

### `smootify-search`

- `query` — text input — the search text

### `smootify-search-page`

- every `input[type="text"]` (any name) — text — renamed `q`, prefilled from `?q=`; the first filled one is the query

### `sort-dropdown`

Non legge campi: reads no name of yours: Smootify names the field `sort`.

### `sort-radio`

Non legge campi: reads no name of yours: Smootify names the field `sort`.

### `sort-select`

Non legge campi: reads no name of yours: Smootify names the field `sort`.

### `store-locator`

- `query` — text — the place to search for

### `subscription-activate`

Non legge campi: the contract comes from the wrapper's `data-contract-id`.

### `subscription-cancel`

Non legge campi: the contract comes from the wrapper's `data-contract-id`.

### `subscription-pause`

Non legge campi: the contract comes from the wrapper's `data-contract-id`.

### `webflow-form`

Non legge campi: the submit shows the success state and follows `data-redirect`.
