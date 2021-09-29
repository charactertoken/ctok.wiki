# Character Token

## High-Level Details

This is a work in progress but lets share some technical details here so that we keep a running log of what we're actually trying to accomplish.

Character Token is first and foremost a backend application to enable store and transfer of assets. It aims to be limited in scope but wide in function. So the core concepts are built as a base layer with limited functionality, which makes the development a bit easier, as there are fewer moving parts to understand.

This also enables us to be agile in how we go about building this out.

[[/images/The Character Token Primary Use Case - Page 2.svg]]

## A General Object Model

To support the overall goal of Character Token, we have a lightweight diagram of the object model below. Initially, we started with just the Character and Type, but we expanded to include the Offering model.

[[/images/Class Diagram CTOK.svg]]

### Character

(Costs 10ctok)

This is the primary store of information most commonly visited by a general user of the database. The Character is essentially the NFT portion as detailed by the marketing. The core of every Character is the "value" which is essentially an array of bytes. This array is defined by the Type file that is assigned to the Character through the "ctype" field, which is a document index. The "messageName" field (not pictured in diagram) is a metadata that indicates which message in the Type document to use as a basis for this Character's binary representation, so that users of the type can reconstruct the object in their application.

### Type

(Costs 1ctok)

This is the essential transformer that is used to facilitate the creation of Characters. The Type is a representation of the protocol buffer in the database. It goes by the name "ctype" when referred to in code. The bytes of a ctype are stored in the "schemaFile" field as-is, and may be used as a point of reference. The guarantee that we make with Character Token, is that this file will exist and be searchable as long as the database exists and is validated. The "group" field allows teams to loosely associate their ctype with other ctypes and search them together when implementing a suite of related NFTs. We know this isn't 100% reliable but there are other uses for this field, such as a way to store additional metadata etc.

### Offering

(Costs 1ctok)

When developing the two core concepts, we realized that there wasn't a way to directly and securely transfer ownership from one trusted party to another. So we came up with the offering as a sort of ticketing system that allowed the owner of a Character to choose who to transfer ownership to. Before the offering, the only way to transfer ownership, was to list the Character for sale and hope that the correct person came along to trade at the right time. By incorporating this lightweight contract, we can ensure that only the individual that is expected to receive the item may do so. An important note about the offering, is that once accepted, the Character owner transfers the rights to the Offerer, then all other offers are destroyed. While transaction records exist, there will be no recovery of offering after destroyed so users will lose their offer purchase.

#### Additional details on Objects

All the objects cost $CTOK to create. The tokens used to create these objects are given to the respective module and burned currently. Governance in the future may want to switch to a fee-based system or some other hybrid fee/stake system.




