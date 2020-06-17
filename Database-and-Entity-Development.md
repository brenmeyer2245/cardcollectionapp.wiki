We're going to use a document based database for this project. 
The main entities are 
- Card: A data item with content and a thumbnail image. 
       Cards have templates that align with the type of collection the card belongs to and define specific sets of data unique to the template. 
       Example: In a DnD collection, the "Character" template with have data like 'alignment' and 'stats'

- Collection: A group of cards that relate to each other and de
             Collections have Owners and Contributers. Owners crud cards in the collections. Contributers add or update cards pending Owner review. 

-Tags: Tags are string identifiers that group cards together. 
       Example: A group of Character cards could have the tag 'NPCs'


