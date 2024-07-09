# ORGANISATION - GROUP OF PEOPLE WHO HAVE AN INFORMAL AND FORMAL ASSOCIATION 
- AN ENTITY NAMED PROPERTY MANAGEMENT DIVISION CAN BE A SUPPLIER TO THE PRODUCT SALES DIVISION AND THE PROPERTY MANAGEMENT DIVISION CAN BE A CUSTOMER TO THE PRODUCT SALES DIVISION SO THIS CAN LEAD TO DATA REDUNDANCY AND CAUSE INCONSISTENCY 
- IT HAS LEGAL(FEDERAL TAX ID, CORPORATION, GOVERNMENT AGENCY) AND INFORMAL (TEAM, FAMILY, OTHER INFORMAL ORG) 
- A legal organization is the only type of organization that may be a party to a contract.
- This model reduces redundancy because the organization's information is
stored only once, as opposed to storing this information redundantly in a cus--
tomer entity, a supplier entity, a department entity, or any other entity storing
organization information. AND WE CAN DEFINE ITS ROLE AND CHANGE IT WITH TIME USING ASSOCIATIVE ENTITY

# person
- people can also have different roles which may change over time and creating the same entity  for them will lead to the same problem of data redundancy and inconsistency 
- for eg, John was contract labor and then became an employee 
- also one person may have two different roles at the same time 
- eg Shirley Jones is an employee and manager of the transportation divi-
sion.She is also considered a customer of the supplies division
- party role will take care to solve this problem 
# Person—Alternate Model
- in this model, we gather all the common attributes in one entity and keep that attribute which is changing in other entity with the range of date to have history and other entity to have the exact description                                                                                                                                                                                              
-a tilde ("~")
across the relationship line indicates that the inherited foreign key is part of
the primary key of the child entity. For instance, the tildes ("~") across the
relationship lines in the top left corner of Figure 2.2b indicate that the party ID and marital status type ID are part of the MARITAL STATUS entity primary key
- The PERSON NAME entity stores the name and the time period during which it
is valid, and the PERSON NAME TYPE entity maintains the type of name it is, the PERSON NAME TYPE Description
maybe "first" or "last."
- one single place to store data can lead to a consistent database
# party
-If a person and organization who serve similar role were modeled  as completely separate entities, the data model would be more complex. so we group them in on single entity and called party
-transaction that involved either a person or an organization would need two
relationships: one to the person entity and one to the organization entity. Fur-
thermore, these relationships are mutually exclusive and thus would require an
exclusive arc
- a sales order could be placed by a person or an organization, but a single salesorder cannot be placed by both a person and an organization at the same time.
- PARTY entity will enable storage of some of the common characteristics and relationships that people and anizations share.
- MINORITY CLASSIFICATION include "minority-owned busi-
ness," "8A
- These categorizations of parties can be used to determine if there are any
special business considerations for parties, special pricing arrangements, or
special terms based on the type of party. It is also a mechanism for classifying
businesses into types of industries for market segmentation and to target
marketing efforts. A from date and thru date are included so history can be
tracked because it is possible for the definition to change over time [e.g., busi-nesses may "graduate" from the 8A (minority startup) program].
- MANY TO MANY RELATIONSHIP CAN EXIST BETWEEN PARTY AND PARTY TYPE so there can be people who have various categories they fall in
# Party roles
- PARTY may play many roles over time or at the same time, the need to
define the information about each role.
- The PARTY entity defines the nature of the party, which will not change over time. The PARTY TYPE classifies the party into certain categories. The PARTY ROLE entity defines how party acts or, in other words, what roles the part plays in the context of the enterprise's environment.
- There may be certain information related to a party that applies only to a specific role FOR EXAMPLE EMPLOYMENT with a "from date" and "start date" is specifically related to the role of an employee.

DO NOT CHANGE ANY THING JUST CORRECT THE SPELLING AND DO FORMATING