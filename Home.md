# RI MicroSimulation how does it work?
## Important Links
[Simulation Dictionary](https://github.com/Shai2u/RI_Microsimulator_July2021/wiki/Dictionary)

[Simulation Running in Colab](https://colab.research.google.com/drive/1YWgPleRSFMU0Jw2GtSkOPF7IKgyK9G4O?usp=sharing)
## Simulation Inputs
1. [Apartment Distribution](https://github.com/Shai2u/RI_Microsimulator_July2021/blob/main/Simulation/wire_apt_rooms_dist_28_9.xlsx?raw=true) - This file holds the WIRE buildings income group/rooms distributions
2. [Building Events](https://github.com/Shai2u/RI_Microsimulator_July2021/blob/main/Simulation/building_event_dec_21.xlsx?raw=true) - This file holds the WIRE Time occurrences in our case the beginning of the privatisation
3. [Wire Buildings (Geographic file)](https://github.com/Shai2u/RI_Microsimulator_July2021/blob/main/Simulation/json/bldgs_nov_16_2050.geojson) - a GIS file that contains the polygons of the buildings as well as physical information (floors, heights) as well as Year built and number of apartments as well as the group complex

## Step 1 - Generating Apartment Listing
Once the simulation receives The inputs the simulation then generates individual apartment listings.
The simulation listing includes the following information:
* 'ap_index' - Number of the door
* 'bld_key' - Building Key Identifier
* 'address_door'  - Building Identifier and door number
* 'Building Name' - Name of the building 
* 'built_year' - The year which the building was built
* 'affordable_living' - True or False if the apartment is considered affordable
* 'elderly_lving' - True or False if the apartment is designated for elderly
* 'Group' - Building group see explanation in [Simulation Dictionary](https://github.com/Shai2u/RI_Microsimulator_July2021/wiki/Dictionary)
* 'Rental_Units' - True or False if the apartment is rental building
* 'rentalType' - Rental Type if it's Type A, B, or C, this helps to define what kind of tenants the rental can host
* 'ApartmentType' -  Rental, Co-Op, or Condos
* 'annual_utilities' - Cost of Utilities (Const 3000$)
* 'Ap_sq_feet_size' - Apartment Size in Sq Feet
* 'Ap_number_of_rooms' - Number of rooms in the apartment
* 'protected' - True or False if the apartment is protected or not
* 'annual_rent' - Cost of Annual Rent per year (in $)
* 'annual_return_mortgage' - Cost of Annual Mortgage Return (in $)
* 'annual_common_charges' - Cost of Annual common charges (in $)
[Example file of the generated apartment Listing](https://github.com/Shai2u/RI_Microsimulator_July2021/blob/main/Data/wiki/apartment_listings_simulation_generated.xlsx?raw=true)
![Apartment Listing generated in Using Pandas functions](https://github.com/Shai2u/RI_Microsimulator_July2021/blob/main/Data/wiki/apartment_listing.png?raw=true)

## Step 2 - Generating Individual Listing
Once the simulation has created apartment listing generate initial agents to habitat the apartments, at this state the microsimulation is static. each agent will receive the following attributes:
![Initial Agent Dataset](https://github.com/Shai2u/RI_Microsimulator_July2021/blob/main/Data/wiki/initalAgentsSample.png?raw=true)
[Example of Initial Agent Listing](https://github.com/Shai2u/RI_Microsimulator_July2021/blob/main/Data/wiki/apartment_listings_simulation_generated.xlsx)
The Agent listing includes the following attributes:
* 'agentID' - Unique Identification number of the agent
* 'previous_agentID' - Previous Agent who lived in the apartment (for back-tracking purposes)
* 'tenant_cycle' -  Number of Agents who lived in this specific apartment
* 'comment 1' - Individual Comment 1
* 'comment 2' - Individual Comment 2
* 'current_year' - represents a specific year analysis
* 'current_age' -  the age of the specific selected year
* 'income' -  Agents income for a specific year
* 'move_in' -  the date which the agent moved in
* 'move_out' - the date which the agent boded out
* 'birth_date' - agent birth date
* 'death_date' - agent death date
* 'death_age' -  agent dead age
* 'entrance_age' - Entrance age

## Step 3 - Background Simulation for Non Wire Buildings - Agents creation and running time-series simulation from 1976-2070 updating market rate every year and agent listings every Year (this does not include WIRE)
### Step 3.1 Run from 1976 Till 2070 in All the buildings that are NOT Wire
####    Step 3.1.1 Select All the agents for specific year for Non WIRE Buildings
####    Step 3.1.2 Update Rental Prices for current Year
####    Step 3.1.3 Remove agents who died
####    Step 3.1.4 If Rental burden is beyond 30% of Annual income Mark agent as rental burden and remove him
####    Step 3.1.4 If Overall Burden is beyond 43% of annual income  Mark agent as overall burden and remove him
####    Step 3.1.5 Get listing of available apartments
####    Step 3.1.6 Generate Agents based on the attributes available apartments.
####    Step 3.1.7 If the agent moves into a Condo set his minimum based on his Mortgage return 
