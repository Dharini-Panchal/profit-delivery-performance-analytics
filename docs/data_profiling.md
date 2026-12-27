# Data Profiling — DataCo Supply Chain
Date: December 26, 2026 Saturday
File: DataCoSupplyChainDataset.csv 
Rows: 180,519
Columns: 53

## Grain
One row = one order line (one item inside an order)
Unique orders: 65752
Average items per order: 180,519 ÷ 65,752 = 2.75

## Columns and types
Type                              object
Days for shipping (real)           int64
Days for shipment (scheduled)      int64
Benefit per order                float64
Sales per customer               float64
Delivery Status                   object
Late_delivery_risk                 int64
Category Id                        int64
Category Name                     object
Customer City                     object
Customer Country                  object
Customer Email                    object
Customer Fname                    object
Customer Id                        int64
Customer Lname                    object
Customer Password                 object
Customer Segment                  object
Customer State                    object
Customer Street                   object
Customer Zipcode                 float64
Department Id                      int64
Department Name                   object
Latitude                         float64
Longitude                        float64
Market                            object
Order City                        object
Order Country                     object
Order Customer Id                  int64
order date (DateOrders)           object
Order Id                           int64
Order Item Cardprod Id             int64
Order Item Discount              float64
Order Item Discount Rate         float64
Order Item Id                      int64
Order Item Product Price         float64
Order Item Profit Ratio          float64
Order Item Quantity                int64
Sales                            float64
Order Item Total                 float64
Order Profit Per Order           float64
Order Region                      object
Order State                       object
Order Status                      object
Order Zipcode                    float64
Product Card Id                    int64
Product Category Id                int64
Product Description              float64
Product Image                     object
Product Name                      object
Product Price                    float64
Product Status                     int64
shipping date (DateOrders)        object
Shipping Mode                     object
dtype: object

## Missing values
Product Description: 180,519 missing = 100% empty
Order Zipcode: ~155,679 missing = 86.24%
Customer Lname: 8 missing
Customer Zipcode: 3 missing

## Duplicates
rows: 180519
full duplicate rows: 0
unique Order Item Id: 180,519
unique Order Id: 65,752

## Key distributions

Order Status
COMPLETE           59,491
PENDING_PAYMENT    39,832
PROCESSING         21,902
PENDING            20,227
CLOSED             19,616
ON_HOLD             9,804
SUSPECTED_FRAUD     4,062
CANCELED            3,692
PAYMENT_REVIEW      1,893
Name: count, dtype: int64

Delivery Status
Late delivery        98,977
Advance shipping     41,592
Shipping on time     32,196
Shipping canceled     7,754
Name: count, dtype: int64

Type
DEBIT       69,295
TRANSFER    49,883
PAYMENT     41,725
CASH        19,616
Name: count, dtype: int64

Customer Segment
Consumer       93,504
Corporate      54,789
Home Office    32,226
Name: count, dtype: int64

Market
LATAM           51,594
Europe          50,252
Pacific Asia    41,260
USCA            25,799
Africa          11,614
Name: count, dtype: int64

Shipping Mode
Standard Class    107,752
Second Class       35,216
First Class        27,814
Same Day            9,737
Name: count, dtype: int64

Department Name
Fan Shop      66,861
Apparel       48,998
Golf          33,220
Footwear      14,525
Outdoors       9,686
Fitness        2,479
Discs Shop     2,026
Technology     1,465
Pet Shop        492
Book Shop       405
Name: count, dtype: int64

Categories: 50

## Surprises and questions for Day 2 cleaning decisions
1. Late delivery is 98,977 lines = 54.83% — more than half
2. Only 32.96% of lines are COMPLETE, while 22.07% are PENDING_PAYMENT — so “which statuses count as revenue?” is a big Day 2 decision
3. Shipping canceled = 7,754 lines, but CANCELED order status = only 3,692 — they don't match, why?
4. CASH payment type and CLOSED status both equal exactly 19,616 — coincidence or linked?
5. Product Description is completely empty