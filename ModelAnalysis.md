# ACME e-shop

## Model Analysis

#### User

|Name|Type|Info|
|----|----|----|
|user_id|Integer||
|email|String||
|password|String||
|first_name|String||
|last_name|String||
|street|String||
|street_number|String||
|postal_code|String||
|city|String||
|country|String||
|role|Enum|ADMIN, CUSTOMER|

#### Access Tokens

|Name|Type|Info|
|----|----|----|
|user_id|Integer||
|access_token|UDID||
|created_on|Instant||
|expires_in|Instant||

#### Product Categories

|Name|Type|Info|
|----|----|----|
|category_id|Integer||
|category_desc|String||
|other_category_info|String||

#### Products

|Name|Type|Info|
|----|----|----|
|category_id|Integer||
|product_id|Integer||
|product_desc|String||
|other_product_info|String||
|keywords|String||
|price|BigDecimal||
|metric_unit|Enum|KG,PIECE|
|stock|BigDecimal||
|stock_level|BigDecimal||
|tax|BigDecimal||

#### Cart

|Name|Type|Info|
|----|----|----|
|user_id|Integer||
|product_id|Integer||
|price|BigDecimal||
|tax|BigDecimal||
|quantity|BigDecimal||
|date_added|Date||

#### Order

|Name|Type|Info|
|----|----|----|
|user_id|Integer||
|order_id|Integer||
|order_date|Integer||
|amount|BigDecimal||
|tax|BigDecimal||
|order_status|Enum|CANCELED, ORDERED, PREPARED, ONWAY, COMPLETED|

#### Order Items

|Name|Type|Info|
|----|----|----|
|order_id|Integer||
|product_id|Integer||
|price|BigDecimal||
|tax|BigDecimal||
|quantity|BigDecimal||
|date_added|Date||