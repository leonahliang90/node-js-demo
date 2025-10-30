# Grocery E-Commerce Database Design

## Overview
This database design supports a full-featured grocery e-commerce platform with customer management, product catalog, inventory, orders, payments, delivery, and promotions.

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ ADDRESSES : "has"
    USERS ||--o{ ORDERS : "places"
    USERS ||--o{ CART_ITEMS : "has"
    USERS ||--o{ REVIEWS : "writes"
    USERS ||--o{ WISHLIST : "has"
    USERS ||--o{ PAYMENT_METHODS : "saves"

    CATEGORIES ||--o{ CATEGORIES : "has subcategories"
    CATEGORIES ||--o{ PRODUCTS : "contains"

    PRODUCTS ||--o{ PRODUCT_IMAGES : "has"
    PRODUCTS ||--o{ PRODUCT_VARIANTS : "has"
    PRODUCTS ||--o{ REVIEWS : "receives"
    PRODUCTS ||--o{ CART_ITEMS : "added to"
    PRODUCTS ||--o{ WISHLIST : "added to"
    PRODUCTS ||--o{ INVENTORY : "tracked in"
    PRODUCTS }o--o{ PROMOTIONS : "included in"

    PRODUCT_VARIANTS ||--o{ ORDER_ITEMS : "ordered as"
    PRODUCT_VARIANTS ||--o{ CART_ITEMS : "selected as"
    PRODUCT_VARIANTS ||--o{ INVENTORY : "tracked in"

    ORDERS ||--o{ ORDER_ITEMS : "contains"
    ORDERS ||--|| ADDRESSES : "shipped to"
    ORDERS ||--|| PAYMENTS : "paid via"
    ORDERS ||--o{ ORDER_STATUS_HISTORY : "tracks"
    ORDERS ||--o| DELIVERIES : "fulfilled by"
    ORDERS }o--o{ PROMOTIONS : "applies"

    DELIVERIES ||--|| DELIVERY_PERSONNEL : "assigned to"

    SUPPLIERS ||--o{ PRODUCTS : "supplies"
    SUPPLIERS ||--o{ INVENTORY : "stocks"

    WAREHOUSES ||--o{ INVENTORY : "stores"

    USERS {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        string phone
        datetime created_at
        datetime updated_at
        datetime last_login
        boolean is_active
        enum role "customer, admin, vendor"
    }

    ADDRESSES {
        uuid id PK
        uuid user_id FK
        string address_line1
        string address_line2
        string city
        string state
        string postal_code
        string country
        string address_type "home, work, other"
        boolean is_default
        float latitude
        float longitude
        datetime created_at
    }

    CATEGORIES {
        uuid id PK
        uuid parent_id FK
        string name
        string slug UK
        text description
        string image_url
        int display_order
        boolean is_active
        datetime created_at
    }

    PRODUCTS {
        uuid id PK
        uuid category_id FK
        uuid supplier_id FK
        string name
        string slug UK
        text description
        text short_description
        string brand
        string sku UK
        decimal base_price
        string unit "kg, lbs, piece, bunch"
        decimal unit_value
        boolean is_organic
        boolean is_perishable
        int shelf_life_days
        string storage_instructions
        json nutritional_info
        json allergen_info
        float average_rating
        int review_count
        boolean is_active
        datetime created_at
        datetime updated_at
    }

    PRODUCT_VARIANTS {
        uuid id PK
        uuid product_id FK
        string variant_name "1kg, 500g, pack of 6"
        string sku UK
        decimal price
        decimal weight
        string weight_unit
        int stock_quantity
        string barcode
        datetime created_at
        datetime updated_at
    }

    PRODUCT_IMAGES {
        uuid id PK
        uuid product_id FK
        string image_url
        string alt_text
        int display_order
        boolean is_primary
        datetime created_at
    }

    INVENTORY {
        uuid id PK
        uuid product_id FK
        uuid variant_id FK
        uuid warehouse_id FK
        uuid supplier_id FK
        int quantity_available
        int quantity_reserved
        int reorder_level
        int reorder_quantity
        datetime last_restocked
        datetime expiry_date
        string batch_number
        datetime created_at
        datetime updated_at
    }

    CART_ITEMS {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        uuid variant_id FK
        int quantity
        decimal price_at_add
        datetime added_at
        datetime updated_at
    }

    WISHLIST {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        datetime added_at
    }

    ORDERS {
        uuid id PK
        string order_number UK
        uuid user_id FK
        uuid shipping_address_id FK
        decimal subtotal
        decimal tax_amount
        decimal shipping_fee
        decimal discount_amount
        decimal total_amount
        enum status "pending, confirmed, processing, shipped, delivered, cancelled, refunded"
        text notes
        datetime order_date
        datetime confirmed_at
        datetime shipped_at
        datetime delivered_at
        datetime cancelled_at
        datetime created_at
        datetime updated_at
    }

    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        uuid variant_id FK
        string product_name
        string variant_name
        int quantity
        decimal unit_price
        decimal subtotal
        decimal tax_amount
        decimal discount_amount
        decimal total_amount
        datetime created_at
    }

    ORDER_STATUS_HISTORY {
        uuid id PK
        uuid order_id FK
        enum status "pending, confirmed, processing, shipped, delivered, cancelled, refunded"
        text notes
        string changed_by
        datetime created_at
    }

    PAYMENTS {
        uuid id PK
        uuid order_id FK
        uuid user_id FK
        string transaction_id UK
        decimal amount
        enum payment_method "credit_card, debit_card, paypal, stripe, cash_on_delivery"
        enum status "pending, completed, failed, refunded"
        json payment_details
        datetime payment_date
        datetime created_at
        datetime updated_at
    }

    PAYMENT_METHODS {
        uuid id PK
        uuid user_id FK
        enum type "credit_card, debit_card, paypal"
        string card_last_four
        string card_brand
        string card_exp_month
        string card_exp_year
        string payment_token
        boolean is_default
        datetime created_at
        datetime updated_at
    }

    DELIVERIES {
        uuid id PK
        uuid order_id FK
        uuid delivery_personnel_id FK
        enum status "assigned, picked_up, in_transit, delivered, failed"
        datetime assigned_at
        datetime picked_up_at
        datetime estimated_delivery
        datetime actual_delivery
        text delivery_notes
        string signature_url
        string photo_proof_url
        datetime created_at
        datetime updated_at
    }

    DELIVERY_PERSONNEL {
        uuid id PK
        string first_name
        string last_name
        string phone
        string email
        string vehicle_type
        string vehicle_number
        string license_number
        boolean is_available
        float current_latitude
        float current_longitude
        datetime created_at
        datetime updated_at
    }

    REVIEWS {
        uuid id PK
        uuid product_id FK
        uuid user_id FK
        uuid order_id FK
        int rating "1-5"
        string title
        text comment
        boolean is_verified_purchase
        int helpful_count
        boolean is_approved
        datetime created_at
        datetime updated_at
    }

    PROMOTIONS {
        uuid id PK
        string code UK
        string name
        text description
        enum type "percentage, fixed_amount, free_shipping, buy_x_get_y"
        decimal discount_value
        decimal min_order_value
        int max_uses
        int used_count
        datetime start_date
        datetime end_date
        boolean is_active
        datetime created_at
        datetime updated_at
    }

    PROMOTION_PRODUCTS {
        uuid id PK
        uuid promotion_id FK
        uuid product_id FK
        datetime created_at
    }

    ORDER_PROMOTIONS {
        uuid id PK
        uuid order_id FK
        uuid promotion_id FK
        string promo_code
        decimal discount_amount
        datetime applied_at
    }

    SUPPLIERS {
        uuid id PK
        string name
        string company_name
        string email
        string phone
        string address
        string city
        string state
        string country
        text notes
        boolean is_active
        datetime created_at
        datetime updated_at
    }

    WAREHOUSES {
        uuid id PK
        string name
        string code UK
        string address
        string city
        string state
        string postal_code
        string country
        float latitude
        float longitude
        string manager_name
        string manager_phone
        boolean is_active
        datetime created_at
        datetime updated_at
    }
```

## Table Descriptions

### Core User Management

#### USERS
Primary user table storing customer, admin, and vendor accounts.
- **Key Fields**: email (unique identifier), role (user type)
- **Security**: password_hash for authentication
- **Tracking**: last_login, is_active for account management

#### ADDRESSES
Multiple addresses per user for shipping and billing.
- **Features**: Address type classification, default address flag
- **Geolocation**: latitude/longitude for delivery route optimization

### Product Catalog

#### CATEGORIES
Hierarchical category structure with self-referencing relationship.
- **Features**: parent_id enables unlimited nesting levels
- **SEO**: slug for URL-friendly category pages
- **Display**: display_order for custom sorting

#### PRODUCTS
Core product information with basic details.
- **Grocery-Specific**: is_organic, is_perishable, shelf_life_days
- **Information**: nutritional_info, allergen_info (JSON for flexibility)
- **Performance**: average_rating and review_count for quick display

#### PRODUCT_VARIANTS
Size/packaging variations of products (e.g., 1kg, 500g, 6-pack).
- **Pricing**: Each variant has independent price
- **Inventory**: Separate stock tracking per variant
- **Identification**: Unique SKU and barcode per variant

#### PRODUCT_IMAGES
Multiple images per product.
- **Features**: Primary image flag, display order
- **Accessibility**: alt_text for SEO and accessibility

### Inventory Management

#### INVENTORY
Stock tracking across warehouses and suppliers.
- **Stock Levels**: available, reserved quantities
- **Reordering**: reorder_level and reorder_quantity for automation
- **Perishables**: expiry_date and batch_number for grocery items
- **Location**: Tracks stock by warehouse and supplier

#### SUPPLIERS
Vendor/supplier information.
- **Contact**: Business contact details
- **Management**: is_active flag for enabling/disabling suppliers

#### WAREHOUSES
Physical storage locations.
- **Location**: Full address with geolocation
- **Management**: Manager contact information
- **Unique Code**: Warehouse identification code

### Shopping Cart & Wishlist

#### CART_ITEMS
Temporary shopping cart before checkout.
- **Features**: Stores price at time of adding (for price change detection)
- **Tracking**: added_at and updated_at for cart abandonment analysis

#### WISHLIST
Saved items for future purchase.
- **Simple**: User + Product relationship with timestamp

### Order Management

#### ORDERS
Main order record.
- **Order Number**: Human-readable unique identifier
- **Pricing Breakdown**: subtotal, tax, shipping, discount, total
- **Status Tracking**: Multiple timestamp fields for lifecycle events
- **Notes**: Customer or admin notes

#### ORDER_ITEMS
Line items within an order.
- **Snapshot**: Stores product_name and variant_name (prevents issues if product is deleted)
- **Pricing**: Individual item pricing with tax and discount breakdown

#### ORDER_STATUS_HISTORY
Audit trail of order status changes.
- **Tracking**: Who changed status and when
- **Notes**: Optional context for status changes

### Payment Processing

#### PAYMENTS
Payment transactions.
- **Gateway**: Supports multiple payment methods
- **Security**: payment_token for secure storage
- **Reconciliation**: transaction_id from payment gateway

#### PAYMENT_METHODS
Saved payment methods for repeat customers.
- **Security**: Only stores tokenized card data (last 4 digits)
- **Convenience**: Default payment method flag

### Delivery Management

#### DELIVERIES
Delivery tracking and fulfillment.
- **Assignment**: Links to delivery personnel
- **Tracking**: Multiple timestamps for delivery lifecycle
- **Proof**: Signature and photo proof of delivery

#### DELIVERY_PERSONNEL
Delivery driver/personnel information.
- **Availability**: is_available flag for assignment logic
- **Location**: Real-time GPS coordinates for tracking
- **Vehicle**: Vehicle information for logistics

### Reviews & Ratings

#### REVIEWS
Product reviews and ratings.
- **Verification**: is_verified_purchase flag (only actual buyers)
- **Moderation**: is_approved flag for content approval
- **Engagement**: helpful_count for community voting

### Promotions & Discounts

#### PROMOTIONS
Discount codes and promotional campaigns.
- **Types**: Multiple discount types (percentage, fixed, free shipping, BOGO)
- **Limits**: Usage limits and minimum order value
- **Duration**: Start and end dates for campaigns

#### PROMOTION_PRODUCTS
Links promotions to specific products.
- **Flexibility**: Apply promotions to selected products only

#### ORDER_PROMOTIONS
Tracks which promotions were applied to orders.
- **History**: Preserves promo code and discount amount

## Key Features of This Design

### 1. Grocery-Specific Features
- Perishable item tracking with expiry dates
- Organic product flagging
- Nutritional and allergen information
- Shelf life tracking
- Product variants for different sizes/packages

### 2. Inventory Management
- Multi-warehouse support
- Batch and expiry tracking
- Automatic reorder level tracking
- Reserved quantity (items in carts but not purchased)

### 3. Scalability
- UUID primary keys for distributed systems
- JSON fields for flexible data (nutritional info, allergens)
- Separate variant tracking for complex inventory

### 4. Order Lifecycle
- Complete status tracking with history
- Price snapshot at order time
- Delivery assignment and tracking
- Proof of delivery

### 5. Customer Experience
- Multiple addresses
- Wishlist functionality
- Saved payment methods
- Product reviews with verification

### 6. Business Operations
- Supplier management
- Warehouse operations
- Promotion campaigns
- Sales analytics via order data

## Indexes Recommended

```sql
-- Performance indexes
CREATE INDEX idx_products_category ON PRODUCTS(category_id);
CREATE INDEX idx_products_active ON PRODUCTS(is_active);
CREATE INDEX idx_orders_user ON ORDERS(user_id);
CREATE INDEX idx_orders_status ON ORDERS(status);
CREATE INDEX idx_orders_date ON ORDERS(order_date);
CREATE INDEX idx_inventory_product ON INVENTORY(product_id, variant_id);
CREATE INDEX idx_inventory_warehouse ON INVENTORY(warehouse_id);
CREATE INDEX idx_reviews_product ON REVIEWS(product_id);
CREATE INDEX idx_cart_user ON CART_ITEMS(user_id);
```

## Sample Queries

### Get Product Details with Variants
```sql
SELECT
    p.*,
    c.name as category_name,
    pv.variant_name,
    pv.price,
    pv.stock_quantity
FROM PRODUCTS p
JOIN CATEGORIES c ON p.category_id = c.id
LEFT JOIN PRODUCT_VARIANTS pv ON p.id = pv.product_id
WHERE p.slug = 'organic-bananas'
AND p.is_active = true;
```

### Get Order Details with Items
```sql
SELECT
    o.order_number,
    o.total_amount,
    o.status,
    oi.product_name,
    oi.quantity,
    oi.total_amount as item_total
FROM ORDERS o
JOIN ORDER_ITEMS oi ON o.id = oi.order_id
WHERE o.user_id = 'user-uuid'
ORDER BY o.order_date DESC;
```

### Check Low Stock Items
```sql
SELECT
    p.name,
    pv.variant_name,
    i.quantity_available,
    i.reorder_level
FROM INVENTORY i
JOIN PRODUCTS p ON i.product_id = p.id
JOIN PRODUCT_VARIANTS pv ON i.variant_id = pv.id
WHERE i.quantity_available <= i.reorder_level
ORDER BY i.quantity_available ASC;
```

### Calculate Revenue by Category
```sql
SELECT
    c.name as category,
    COUNT(DISTINCT o.id) as order_count,
    SUM(oi.total_amount) as revenue
FROM CATEGORIES c
JOIN PRODUCTS p ON c.id = p.category_id
JOIN ORDER_ITEMS oi ON p.id = oi.product_id
JOIN ORDERS o ON oi.order_id = o.id
WHERE o.status = 'delivered'
AND o.order_date >= '2025-01-01'
GROUP BY c.id, c.name
ORDER BY revenue DESC;
```

## Future Enhancements

1. **Subscription Orders**: Recurring orders for regular grocery delivery
2. **Recipe Integration**: Link products to recipes
3. **Bundle Products**: Pre-packaged grocery bundles
4. **Time Slot Booking**: Delivery time slot selection
5. **Loyalty Program**: Points and rewards system
6. **Product Substitutions**: Alternative products when out of stock
7. **Flash Sales**: Time-limited special offers
8. **Referral System**: Customer referral tracking
9. **Analytics Tables**: Pre-aggregated data for reporting
10. **Multi-vendor**: Marketplace with multiple suppliers

---

*Database Design Version*: 1.0
*Last Updated*: 2025-10-30
*Database Type*: PostgreSQL (recommended) or MySQL
