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
- 
- 