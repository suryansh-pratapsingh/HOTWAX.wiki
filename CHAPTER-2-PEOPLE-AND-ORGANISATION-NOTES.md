# Organization
- A group of people who have an informal and formal association.
- An entity named Property Management Division can be a supplier to the Product Sales Division, and the Property Management Division can be a customer to the Product Sales Division. This can lead to data redundancy and cause inconsistency.
- It has legal (Federal Tax ID, Corporation, Government Agency) and informal (Team, Family, Other Informal Org) associations.
- A legal organization is the only type of organization that may be a party to a contract.
- This model reduces redundancy because the organization's information is stored only once, as opposed to storing this information redundantly in a customer entity, a supplier entity, a department entity, or any other entity storing organization information. We can define its role and change it over time using an associative entity.

# Person
- People can also have different roles which may change over time, and creating the same entity for them will lead to the same problem of data redundancy and inconsistency.
  - For example, John was a contract laborer and then became an employee.
  - Also, one person may have two different roles at the same time.
  - For example, Shirley Jones is an employee and manager of the transportation division. She is also considered a customer of the supplies division.
- The party role will help solve this problem.

# Person—Alternate Model
- In this model, we gather all the common attributes in one entity and keep the attribute which is changing in another entity with the range of date to have history and another entity to have the exact description.
  - A tilde ("~") across the relationship line indicates that the inherited foreign key is part of the primary key of the child entity. For instance, the tildes ("~") across the relationship lines in the top left corner of Figure 2.2b indicate that the party ID and marital status type ID are part of the MARITAL STATUS entity primary key.
  - The PERSON NAME entity stores the name and the time period during which it is valid, and the PERSON NAME TYPE entity maintains the type of name it is. The PERSON NAME TYPE Description may be "first" or "last."
  - One single place to store data can lead to a consistent database.

# Party
- If a person and organization who serve similar roles were modeled as completely separate entities, the data model would be more complex. So we group them in a single entity called PARTY.
  - A transaction that involves either a person or an organization would need two relationships: one to the person entity and one to the organization entity. Furthermore, these relationships are mutually exclusive and thus would require an exclusive arc.
  - A sales order could be placed by a person or an organization, but a single sales order cannot be placed by both a person and an organization at the same time.
- The PARTY entity will enable storage of some of the common characteristics and relationships that people and organizations share.
  - Minority Classification includes "minority-owned business," "8A."
  - These categorizations of parties can be used to determine if there are any special business considerations for parties, special pricing arrangements, or special terms based on the type of party. It is also a mechanism for classifying businesses into types of industries for market segmentation and targeting marketing efforts. A from date and thru date are included so history can be tracked because it is possible for the definition to change over time (e.g., businesses may "graduate" from the 8A (minority startup) program).
- A many-to-many relationship can exist between PARTY and PARTY TYPE, so there can be people who have various categories they fall into.

# Party Roles
- PARTY may play many roles over time or at the same time, creating the need to define the information about each role.
  - The PARTY entity defines the nature of the party, which will not change over time. The PARTY TYPE classifies the party into certain categories. The PARTY ROLE entity defines how a party acts or, in other words, what roles the party plays in the context of the enterprise's environment.
  - There may be certain information related to a party that applies only to a specific role. For example, EMPLOYMENT with a "from date" and "start date" is specifically related to the role of an employee.
- party that has purchased (BILL TO CUSTOMER), beenPeople and Organizations
shipped (SHIP TO CUSTOMER, or used (END USER CUSTOMER) products
(either goods or services) from the enterprise
- shareholder and prospect can be both organisations and people so they are outside 
# organization role
- just read the para
# common party role subtypes
- provide a list of common subtypes used
in most enterprises, and it should be understood that each enterprise may mod-
ify this list of subtypes to suit its own specific needs.
# Should Roles Be Defined at the Time of the Transaction?
- there are some relationship-independent roles like doctor and notary and prospect which do not depend on the existence of any other party or occurrence of any transaction whereas there are some roles that are dependent on the existence of any other party or occurrence of any transaction like parent organization who need a subsidiary party and customer who need a transaction like shipment to occur 
# Party Role Example

# Role Types Throughout This Book

# Party Relationship
- a person or organization may play any number of roles
such as a customer, supplier, employer, or subsidiary. Many roles that a party
plays make sense only in relation to another party. If ACME Company is a cus-
tomer, is it a customer of ABC
- Customer relationship management systems fail cause they associate information like statuses, priorities,
notes, and certain dates directly to contact entity (table) which are not related to a "contact"; they are related to a rela-
tionship between two parties
- customer can be of multiple internal organisation and vice vera for that many to many we have customer relationships and same for employee and internal organisation we have employment
- The ORGANIZATION ROLLUP associative entity shows that each ORGANI-
ZATION UNIT may be within one or more ORGANIZATION UNITs same condition will arise for department and division and if we don't have party relationship entity it will leads to many to many entity relationship
# Party Relationship Information
- PARTY RELATIONSHIPS have other information associated with them, as
- priority Type prioratise the relationships example 1st 2nd 3rd
- PARTY RELATIONSHIP STATUS TYPE - active inactive
- " Each COMMUNICATION EVENT records any type of
contact between parties within a relationship—for example, phone calls, meet-
ings, e-mails,
# Status Types
- there will be many statuses for many entities through-
out the data models—for example, ORDER STATUS, SHIPMENT STATUS,
WORK EFFORT STATUS, and so on. The PARTY RELATIONSHIP STATUS
TYPE is shown as a subtype of STATUS TYPE
# Party Contact Information
- there can be some extra information associated with the contact info to tackle it we need this
# Postal Address Information
# graphical boundary
# Party Contact Mechanism- Telecommunications Numbers and Electronic Addresses
- Each CONTACT MECHANISM may be the way to contact a particular
PARTY. The intersection entity PARTY CONTACT MECHANISM shows which
contact mechanisms are related to which parties. The CONTACT MECHANISM
TYPE entity maintains allowable values for different types of contact mecha-
nisms, for example, "phone," "mobile phone," "fax number," "e-mail address,"
and so on.
_ ELECOMMUNICATIONS NUMBER
includes any access via telecommunications lines such as phones, faxes,
modems, pagers, and cellular numbers. ELECTRONIC ADDRESS includes any
access via services like the Internet or other electronic mail services.
The CONTACT MECHANISM TYPE entity shows all the possible values for
types of contact mechanism. Examples include "phone," "fax," "modem,"
# Contact Mechanism Purpose


























