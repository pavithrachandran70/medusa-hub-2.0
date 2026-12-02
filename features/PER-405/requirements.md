# Requirements: Product Comparison (PER-405)

## Scope

Customers can select multiple products in the storefront and compare them side by side on a dedicated comparison page. This document covers only the 8 acceptance criteria in the ticket. Its edge-case scenarios are marked as clarifications of those criteria and add no new criteria.

**Out of scope:** anything not in the ticket, such as sharing a comparison, comparing across devices or accounts, and server-side storage of selections.

## Terms

- **Comparison list:** the set of products a customer has currently selected for comparison.
- **Comparison page:** the dedicated storefront page that shows the comparison list.
- **Compare button:** the control on a product card, and on a product detail page, that adds a product to the comparison list.

## Acceptance criteria

### AC1. Compare button on each product card
*Source: ticket AC 1. The description also asks for the button on product detail pages.*

- **Given** a customer is viewing any list of product cards in the storefront,
  **When** the cards render,
  **Then** every product card shows a Compare button.
- **Given** a customer is viewing a product detail page,
  **When** the page renders,
  **Then** the page shows a Compare button for that product. *(Clarification from the ticket description.)*

### AC2. Up to 4 products
*Source: ticket AC 2.*

- **Given** the comparison list holds fewer than 4 products,
  **When** the customer clicks Compare on a product not yet in the list,
  **Then** the product is added and the list grows by one.
- **Given** the comparison list holds exactly 4 products,
  **When** the customer clicks Compare on a fifth, different product,
  **Then** the product is not added, the list still holds the original 4 products, and the customer sees a message that the limit of 4 has been reached. *(Clarification: the ticket sets the limit but not how it is communicated.)*

### AC3. No duplicates
*Source: ticket AC 3.*

- **Given** a product is already in the comparison list,
  **When** the customer clicks Compare on that same product again, from a product card or the detail page,
  **Then** the list is unchanged and the product appears only once.
- **Given** the comparison list holds 4 products and the customer clicks Compare on one of them,
  **When** the click is handled,
  **Then** the list is unchanged and the product is not treated as a fifth product. *(Clarification: the duplicate rule applies even at the limit.)*

### AC4. Dedicated comparison page
*Source: ticket AC 4.*

- **Given** the comparison list holds one or more products,
  **When** the customer opens the comparison page,
  **Then** every product in the list appears side by side on that page.
- **Given** the comparison list is empty,
  **When** the customer opens the comparison page,
  **Then** the page shows an empty-state message and no product columns. *(Clarification: the ticket does not say what an empty page shows.)*

### AC5. Product details shown
*Source: ticket AC 5.*

- **Given** the comparison page shows a product,
  **When** the page renders,
  **Then** it shows that product's image, title, price, variants and availability.
- **Given** a product on the comparison page is unavailable,
  **When** the page renders,
  **Then** the product still appears, and its availability is shown as unavailable. *(Clarification.)*
- **Given** a product on the comparison page has no variants,
  **When** the page renders,
  **Then** the product still appears, and its variants area shows a "no variants" message instead of being blank. *(Clarification.)*
- **Given** a product in the stored comparison list no longer exists in the store,
  **When** the comparison page loads,
  **Then** the product is left out of the page and no error is shown for the rest of the list. *(Clarification.)*

### AC6. Remove an individual product
*Source: ticket AC 6.*

- **Given** the comparison page shows two or more products,
  **When** the customer removes one product,
  **Then** that product disappears from the page and from the comparison list, and the other products remain.
- **Given** a product was removed from the comparison list,
  **When** the customer clicks Compare on it again,
  **Then** it can be added again, subject to the limit of 4. *(Clarification.)*

### AC7. Clear All
*Source: ticket AC 7.*

- **Given** the comparison list holds one or more products,
  **When** the customer chooses Clear All,
  **Then** the comparison list becomes empty and the comparison page shows its empty state.

### AC8. Persistence in browser storage
*Source: ticket AC 8.*

- **Given** a customer has products in the comparison list,
  **When** the customer reloads the page, or closes and later reopens the storefront in the same browser,
  **Then** the comparison list contains the same products.
- **Given** a customer removed a product or used Clear All,
  **When** the customer returns later in the same browser,
  **Then** the list reflects that removal or clearing and does not bring the products back.
- **Given** a customer has a comparison list in one browser,
  **When** the customer visits from a different browser or device,
  **Then** that browser starts with its own, initially empty, comparison list. *(Clarification: persistence is per browser, as the ticket states.)*

## Open points for design

These are not new criteria. They are details the HLD must settle without changing the criteria above.

- The repository is the Medusa monorepo, and no storefront application is evident in the repo map. The HLD must find where the storefront code lives, or flag that it is missing. This document uses no code names for that reason; the HLD must name the existing product fields for image, title, price, variants and availability from the real code.
- The exact wording of the limit message and the empty-state message is left to design.
