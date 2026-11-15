# Animal Packages

I'm thinking of having two views that can be queried to set up the two ways I think animals are likely to be represented on the site. 

<strong> animal_card </strong>

this will be the small summary view that shows up in the list of search results

* id (probably not presented to the user, but for query purposes needed)
* name string
* gender string
* species string
* breed string
* age int (calculated from a date of birth on the backend)
* img thumbnail url

<strong> animal_profile </strong>

This is the more detailed view when you click on one of the search result cards

* everything from card
* biography (short description of the animal's personality
* care_level (low, medium, high)
* care_needs (short description of support needs)
* size (small, medium, large)
* vaccinated bool
* spay/neuter bool
* img sequence url

# Test Accounts

email: manager@shelter.com
password: manager

email staff@shelter.com
password: shelterstaff (staff didn't meet a length requirement)

email volunteer@shelter.com
password: volunteer

email: adopter@service.com
password: adopter