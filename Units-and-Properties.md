# Units and Properties

Robot Landlord is designed to be compatible with many types of business that all fit into the same pattern.

| Property Type               | PropertyTable | UnitTable       |
|----------------------------|---------------|------------------|
| Residential / Duplex / 4Plex | Property      | Unit             |
| Commercial                 | Property      | Space            |
| Campground                 | Property      | Site             |
| Marina                     | Property      | Slip             |
| Parking Facility           | Property      | Parking Spot     |
| Storage Facility           | Property      | Storage Unit     |

However, consider a storage facility.  Imagine there is a large fenced in areas that contains 6 buildings and each building has 10 units.  Each storage unit is a unit.  This is unchanged.  However, a question arises regarding what a property is.  Is each individual building a property, or are all 6 buildings together a property?  It can further be complicated by the possibility of another set of buildings across town.  The truth is, there is no right answer but there are pros and cons to each.  If you want to track your expenses on an individual building level, then each building should be a property.  If you think that is overkill, then perhaps the idea that units exist in physical buildings isn't really that important and property just means this place on the East side of town.

The concept of Portfolio and Holding play a major role here as well but that is on the reporting side.  If each individual property in the storage unit complex has the potential for different ownership, you would want to put the building at the Property level, then group them together into portfolios.

This same concept would exist for docks in a marina or floors in a parking garage, or campgrounds in a park.