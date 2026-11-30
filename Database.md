# Supabase Access Credentials

<strong>API URL:</strong> https://zhdnxnlgwpfrtlzqqaqv.supabase.co

<strong>Publishable key:</strong> sb_publishable_Nl-WQpVBjoceCloNdl2VAg_gIAaxbjB

Only the publishable key should be in any user side code the other key is basically only for server from what I understand. The docs recomended storing these in a .env

# Schema Diagram
<img width="1396" height="1135" alt="image" src="https://github.com/user-attachments/assets/8d078417-9036-48eb-ae0e-10d84e2e18fa" />
*<em>last updated 11/18/26 </em>

# Linking with Supabase

First this library will need to be installed. 

    npm install @supabase/supabase-js

The code to contact the DB 

    import { createClient } from '@supabase/supabase-js'

    const supabaseUrl = "url"
    const supabaseKey = "public key" // DO NOT USE THE OTHER KEY

    export const supabase = createClient(
      supabaseUrl,
      supabaseKey
    )
### example query 
    async function fetchAnimals() {
        setLoading(true)
        setError(null)

        const { data, error } = await supabase
          .from('animal')
          .select('*')

        if (error) {
          console.error('Supabase error:', error)
          setError(error.message)
          setAnimals([])
        } else {
          console.log('Animals retrieved:', data)
          setAnimals(data)
        }

        setLoading(false)
      }


### Using queried data

Using the data can be a bit tricky since the sources are async we need to use useState and useEffect to build the variables. 

    const [animal, setAnimal] = useState<Animal | null>(null);

    useEffect(() => {
        async function loadAnimal() {
            try {
                const result = await AnimalService.getById(animalId);
                setAnimal(result);
            } catch (error) {
                console.error('Error loading animal: ', error);
            }
        }

        if (Number.isFinite(animalId)) {
            loadAnimal();
        }      
    }, [animalId]);

# Data Limits

Supabase's free plan has an egress limit of 5gb. I'm a little worried that images will eat through that quickly once I have that part going may be worth using a place holder image from local files while building components and testing other aspects of the site. 

# API Docs

[Starter Docs](https://supabase.com/docs/guides/getting-started/quickstarts/reactjs)

## Authentication and Registration.

[authentication description] (https://supabase.com/docs/guides/auth) unfortunately this doesn't give code examples, but explains the process.  

Supabase has a built in authentication table where accounts ID, email, and password are automatically stored. 

# Animal Planned Views

There are two views for animals. 

<strong> animal_card </strong>

this will be the small summary view that shows up in the list of search results

* id (probably not presented to the user, but for query purposes needed)
* name string
* sex string
* species string
* breed string
* biography (probably should be removed, but the website was expecting it so I included it)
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
* images[] // list of urls 

# Test Accounts

email: manager@shelter.com
password: Manager

email staff@shelter.com
password: shelterstaff (staff didn't meet a length requirement)

email volunteer@shelter.com
password: volunteer

email: adopter@service.com
password: adopter

# <Strong> In Progress Tasks </strong>
* animal images
* schema design for the various forms/application
* hoping to make some views that drop the exact data that is needed for things like the preview cards instead of needing draw unecessary data or have more complex queries. 