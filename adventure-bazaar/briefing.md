# AdventureBazaar — Product Briefing

An online store specialized in action sports and adventure gadgets, comprising a **backend API** and a **static frontend client**.

## Domain briefing

- Products are gadgets and gear for action sports and outdoor adventures (e.g. climbing, diving, cycling, camping, drone flying).
- Each product belongs to a single category (e.g. climbing, water sports, cycling, camping, aerial) and lists a name, description, price, and available stock.
- Products can be marked as featured to highlight them on the storefront.
- Customers register using their email address and name.
- Customers browse and search the catalog by category, and add products to a shopping cart.
- A cart holds multiple product lines, each with a quantity, and is bound to a single customer until checked out.
- Checking out a cart converts it into an order, capturing the products, quantities, and prices at that moment.
- Placing an order requires sufficient stock for every product line; stock is decremented upon successful checkout.
- The lifecycle of an order contemplates the sequential states: `placed` → `paid` → `shipped` → `delivered`.
- An order can transition to `canceled` before it ships, which restores the reserved stock.
- Payments and refunds (resulting from a cancellation) are processed through a mock transactional gateway.
- Customers can rate and review products they have purchased, contributing to a product's average rating.

## Out of scope

- Multi-currency and international tax/shipping calculations.
- Discounts, coupons, and promotional pricing.
- Multi-warehouse or multi-vendor inventory management.
- Wishlists, loyalty programs, and personalized recommendations.

> [!WARNING]
> AdventureBazaar is a fictional online store.
> This system is designed for demonstration and training purposes.
> Not for production use; no security is required at this stage.
