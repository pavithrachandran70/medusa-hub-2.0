# Requirements — Product Comparison (PER-404)

## Scope

Customers can select multiple products in the storefront and compare them side by side on a dedicated comparison page. A Compare button appears on product cards and product detail pages. The selection persists in browser storage for returning visitors on the same browser.

This document covers only the eight acceptance criteria in the ticket. Items marked "Clarification" explain an existing AC. They are not new ACs.

## Acceptance Criteria

### AC1 — Compare button on each product card

- **Given** a customer is viewing any product card in the storefront
- **When** the card is displayed
- **Then** the card shows a Compare button.

*Clarification:* The ticket's description also names product detail pages as a place for the Compare button. The same add/duplicate/limit rules (AC2, AC3) apply there.

### AC2 — Up to 4 products can be compared

- **Given** the comparison holds fewer than 4 products
- **When** the customer clicks Compare on a product that is not already selected
- **Then** the product is added to the comparison.

- **Given** the comparison already holds 4 products
- **When** the customer clicks Compare on a fifth product
- **Then** the product is not added
- **And** the comparison still holds the original 4 products.

*Clarification:* The customer is told the limit has been reached, so the refusal is not silent. The ticket does not specify the message wording.

### AC3 — No duplicate products

- **Given** a product is already in the comparison
- **When** the customer tries to add that same product again, from a product card or a product detail page
- **Then** the comparison does not change
- **And** the product appears only once.

*Clarification:* A duplicate attempt does not count toward the 4-product limit.

### AC4 — Dedicated comparison page

- **Given** the customer has selected one or more products
- **When** the customer opens the comparison page
- **Then** the selected products are displayed side by side on that page.

- **Given** the comparison is empty
- **When** the customer opens the comparison page
- **Then** the page shows an empty state that tells the customer no products are selected
- **And** no product columns are shown.

### AC5 — Product details shown

- **Given** the comparison page shows selected products
- **When** the page is displayed
- **Then** each product shows its image, title, price, variants, and availability.

*Clarification:* If a field has no value for a product (for example, a product with no image), the page still shows the other fields. The comparison layout stays aligned for the other products.

### AC6 — Remove individual products

- **Given** the comparison page shows selected products
- **When** the customer removes one product
- **Then** that product disappears from the comparison
- **And** the remaining products stay selected
- **And** the removed product can be added again.

*Clarification:* Removing a product from a full comparison of 4 frees a slot for another product.

### AC7 — Clear All

- **Given** the comparison holds one or more products
- **When** the customer uses Clear All
- **Then** all products are removed from the comparison
- **And** the page shows the empty state described in AC4.

### AC8 — Persistence in browser storage

- **Given** the customer has products in the comparison
- **When** the customer leaves and later returns on the same browser, or reloads the page
- **Then** the same selection is still in the comparison.

- **Given** the customer removed products or used Clear All
- **When** the customer returns on the same browser
- **Then** the comparison reflects those changes and does not bring back removed products.

*Clarification:* The selection is tied to the browser. It is not shared with other browsers or devices.

*Clarification (persisted product no longer available):* If a persisted product can no longer be shown when the customer returns (for example, it was unpublished or deleted), it does not break the comparison page. The remaining products are still shown. The customer can still remove or clear the unavailable entry. Whether such a product is dropped automatically or shown as unavailable is an open question (see below).

## Open Questions

1. **Where does the storefront live?** The ticket says "storefront", but the repo map for `medusa-appli` lists no storefront package. The packages are the core, admin dashboard, modules and plugins, and the `www` documentation site. The location of the storefront (another repo, a starter template, or a new package) must be confirmed before design.
2. **Persisted product no longer available:** Should such a product be silently removed from the comparison, or shown as unavailable until the customer removes it? Does it count toward the 4-product limit? The ticket is silent on this.
3. **Variants display:** The ticket asks to show "variants". Should the page list all variants for a product, or only the option values (for example, size and colour)? Needs product confirmation.
4. **Availability meaning:** Should "availability" show only in stock / out of stock, or also stock levels? The ticket does not say.
5. **Compare control state:** When a product is already selected, should its Compare button show a selected state or be disabled? The ticket requires only that duplicates are prevented (AC3).

## Out of Scope

- Sharing the comparison between devices or browsers, or tying it to a customer account (AC8 limits persistence to the same browser).
- Comparison data beyond image, title, price, variants and availability.
- Any change to the existing Store API or admin dashboard beyond what AC1–AC8 require. Whether such changes are needed is for the HLD to decide.
