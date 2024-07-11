WHY WE NEED OEGANISATION ?? FOR MANAGEMENT 

a legal organization is the only type of organization that may be a party to a contract.??

Another point about the argument of these roles being defined when the
transactions occur is that, in some circumstances, the enterprise could instan-
tiate these roles at the time of the transactions. The roles do not necessarily
have to be instantiated before any transactions occur. For instance, when a
party places an order, the party could then be set up as an instance of a PARTY
ROLE of a CUSTOMER (and the enterprise may specifically have them in sev-
eral customer roles such as BILL TO CUSTOMER, SHIP TO CUSTOMER, END
USER CUSTOMER) and then the ORDER could be related to these instances.

Party Role Example

party relationship
CUSTOMER RELATIONSHIP subtype could be related to the CUSTOMER and
SUPPLIER role subtypes instead of the CUSTOMER and INTERNAL ORGANI-
ZATION roles. This would enable relating customers to any organization and
showing who are the customers and suppliers of any organization.

graphical boundary

An alternate way this could be modeled is to relate the CONTACT MECHA-
NISM PURPOSE TYPE directly to the PARTY CONTACT MECHANISM and
include the contact mechanism purpose type id as part of the key to the
PARTY CONTACT MECHANISM entity. This would be a simpler design, but it
would lead to redundancy in many cases. For example, if the same party's
address served as a mailing, headquarters, and service address, it would be
stored as three instances in the PARTY CONTACT MECHANISM entity.




