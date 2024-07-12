# Products 

- defined as goods or services that were, are, or will be sold by the enterprise.
Goods are products that are more tangible in nature and generally created in
advance for sale. Services are products that involve the use of parties' time and
expertise are less tangible in nature

# Product Category

- product can,t be classified as separate entity because it will create problem in market intreast and product pricing may be based on and related to
many product categories.

- PRODUCT CATEGORYs may be made up of other PRODUCT CATEGORYs
and hence the recursive entity PRODUCT CATEGORY ROLLUP that allows
each product category to be made up of many other categories as well as a sub-
category

- f products were grouped into multiple categories
and there was a sales analysis report by category, the total sales amount for the f products were grouped into multiple categories
and there was a sales analysis report by category, the total sales amount for the Products
report would be overstated because some product sales would be counted
numerous times for each of their categories. The model has a primary flag to
indicate which is the primary category for the product to avoid this situation.
Notice that in Table 3.2 the diskettes are classified in two categories; how-
ever, one category is flagged as the primary category to avoid duplication of
results when analyzing sales.

- If the category that is primary varies depending on the application, then
instead of the primary flag attribute, another entity would need to be added
such as PRODUCT CLASSIFICATION TYPE which would be related to the
PRODUCT CATEGORY CLASSIFICATION, example within this entity could be "primary category for catalogues," "primary
category for sales analysis" and so on.

# Product Identification Codes

-The
GOOD IDENTIFICATION entity has an attribute of ID value to store the vari-
ous identification codes that the good may have. The subtypes of GOOD IDEN-
TIFICATION designate the types of ids that may be given to a good. The
MANUFACTURER'S ID NO is a good id designated by the manufacturer. The
SKU (stock-keeping unit) is a standard product id that distinctly identities var-
ious products. The subtype UPCA stands for Universal Product Code—Ameri-
can and is a mechanism for identifying products within America UPCE (Universal Product Code—European) is a mechanism for identifying products
in Europe. ISBN (International Standard Book Number) is a mechanism to
identify specific books throughout the world.

# Product Features

- Products may have features that could also be called characteristics, options,
variations, or modifiers, allowing either customization of a product or describ-
ing the characteristics of-a product. One may think that these should be two
separate entities, one to describe the features included in the product and
another to record the available options. The issue with having two separate
entities is that the same feature may be part of one product and be an option in
another product For example, a "copier paper" product offering may be
defined using white paper as a part of the product definition, while another
product, "colored stationery," may have the color "white" as an option. Addi-
tionally, the same product variation may be part of the product and later in time
be considered an optional feature.

- the PRODUCT FEATURE APPLICABILITY maintains which PRODUCTS
may be available with which PRODUCT FEATURES. The subtypes, STAN-
DARD FEATURE, REQUIRED FEATURE, SELECTABLE FEATURE, and
OPTIONAL FEATURE allow the capability to specify if the features come as
part of the standard configuration of the product, if the feature is mandatory as
part of the product, if the feature needs to be selected (e.g., color), or if the fea-
ture is an optional component.

- The UNIT OF MEASURE entity helps define the product in terms of the type
of measurement for the product. It also helps further define the DIMENSION
subtype of PRODUCT FEATURE. The UNIT OF MEASURE CONVERSION
allows different units of measures to be converted to a common unit in order to
assess inventory levels of a type of good.

# Product Feature Interaction

- The applicability of certain product features may depend on other features that
have been selected. For example, if one is buying a laptop computer, the
optional feature of selecting an internal DVD may be possible if and only if an
internal rewritable CD-ROM has not been selected. The PRODUCT FEATURE
INTERACTION entity provides the capability to store which features are incom-
patible with other features

#  UNIT OF MEASURE

- The UNIT OF MEASURE entity is therefore not a subtype of PRODUCT FEA-
TURE in this model. This entity allows products to be further defined in terms
of the product measurement.

-  UNIT OF MEASURE CONVERSION provides the capa-
bility to use a common unit of measure to calculate how much inventory the
enterprise has of a product.

- onversion factor in UNIT OF MEA-
SURE CONVERSION is provided for this purpose. For example, there may be
several products for Henry #2 pencils that have different units of measure such
as "each," "small box," and "large box." In many cases, organizations need to
show total inventories, costs, and sales for all of a product regardless of its unit
of measure. By defining a common unit of measure, such as "each," and includ-
ing a conversion factor (e.g., 12 for "small box" and 24 for "large box"), it is pos-
sible to determine the total amount of Henry #2 pencils there are in inventory
and how many have been sold

# Suppliers and Manufacturers of Products

- Figure 3.5 shows which suppliers and manufacturers are associated with each
product. Because products may be sold by more than one organization and
organizations sell more than one product, the entity SUPPLIER PRODUCT
shows which products are offered by which organizations.

- lead time, which indicates the average
amount of time it takes for a supplier to deliver the product to the customer
location from the time of order. While the actual average lead time can be
derived from information stored in orders and shipments ,the standard lead time is provided because some suppliers
quote a standard amount for delivery of each product.

- here may be many suppliers from which the enterprise can order
products, the PREFERENCE TYPE entity provides information to track the pri-
ority of whom to order from first, second, third, and so on. This priority is the
information that would be stored in the description attribute and related back
to the SUPPLIER PRODUCT entity.

- RATING TYPE that is used to rate overall performance for each product.

- The REORDER GUIDELINE entity provides information on how to best
reorder products. The REORDER GUIDELINE for a product is defined for each
GOOD because services do not generally get reordered based on this type of
guideline. The attribute of reorder level states the quantity at which the good
needs to be reordered or reproduced. The attribute reorder quantity states
the recommended amount of the good to order

- The reorder guidelines may vary
based on whether the product need is for a particular GEOGRAPHIC BOUND-
ARY, such as for a certain state, FACILITY, such as for a specific plant, and/or
for a particular INTERNAL ORGANIZATION, such as a division.

# Inventory Item Storage

- The INVENTORY ITEM may be either a SERIALIZED INVENTORY ITEM,
which means each item's serial num(ber) is tracked, or a NON-SERIALIZED
INVENTORY ITEM, which means a group of items is tracked together and the
quantity on hand for these is maintained by their location. The quantity on
hand attribute is updated based on incoming and outgoing shipments of this
good

- Lot identification numbers, lot ids, are
tracked so that if there is a customer complaint at a later time, it will be possi-
ble to identify where the items came from

- The INVENTORY ITEM STATUS TYPE maintains the current condition of
the items, for example, "good," "being repaired," "slightly damaged," "defec-
tive," or "scrap." If a history of the status of inventory items is needed for seri-
alized items, then the enterprise may need an additional intersection entity of
INVENTORY ITEM STATUS with a status date

- The ITEM VARIANCE entity keeps a history of inventory item shrinkage or
overages that were noticed during physical inventories or inspections of the
item. The physical inventory date specifies the date that the item variance
was discovered.

# Product Pricing

- here are several aspects to pricing a product: the base
price for which the organization sells the product, various discounts applied
against the base price such as quantity breaks, surcharges such as freight and
handling charges, and the manufacturer's suggested price. The PRICE COMPO-
NENT stores these aspects of prices for each supplier's products.
Notice the entity is named PRICE COMPONENT to allow the entity to be
reused in other circumstances such as in agreement pricing, which will be cov-
ered in Chapter 4

# Pricing Subtypes

# Price Component Attributes anD Relationship to Product or Product Feature

- percent attribute that
can be used to record discounts or quantity breaks. Each PRICE COMPONENT
stores a value in either the price attribute or the percent attribute but not both.

- The comment allows each price component to be annotated, for example,
"special discount provided to increase sales."

# pricing factor

-The PARTY TYPE
relationship allows pricing to be dependent on the classifications of the party
buying the goods such as special pricing for minority parties or governmental
organizations.

- , the BASE PRICE may be dependent on the
type of enterprise that purchases the product, which is why there is an optional
relationship to the PARTY TYPE entit

- 