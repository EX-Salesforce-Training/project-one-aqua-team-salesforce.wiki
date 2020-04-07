March 20, 2020

AquaTeamSalesforce members all created a new playground in Salesforce so we could pull data cleanly to Visual Studio to post on Git. We discussed uniformity and naming-best practices for objects.

I Fields and Objects Needed
	
        1. What objects do we want to have? 
	    * A mail item is called a ‘Package’
        2. Give a tracking number to each package and have the customer be able to track it.
	    * Use an autonumber field with 6 digits 
            * The record name will be ‘Package Number’
	3. Enable Track field history
        4. Do we want to add a Description? 
        5. What additional fields do we want to have with the package and with what field types?
            * Weight? Height? Width? Flammable? Fragile? Status?
            * Picklist values and/or checkboxes
	6. Where the package is going is going to be called: ‘Recipient Location’
	7. Person sending it is called: ‘ Account’  using the standard object provided-master/detail
           relationship          
	8. Picklist values for the package: 
	    * Delivered 
	    * In Transit
	    * Missing


II Accountability- Phase 1
        
        1. Breanna/Jeffrey- will work on getting the Contacts to show on the Account
           * fields needed: email(through contact), mailing address, phone, first/last name
        2. Sergio-  allow users to track their package and see package details.
        3. Cedric- See a list of past deliveries, see a list of packages in shipping.
