# Entities:

- **Vehicle**(long id, Type type, LocalDateTime entryTime, LocalDateTime exitTime, double cost); <br />
_Type_ is an Enum that describes the type of vehicle: Car, Bus or Motorbike.

- **ParkingSpace**(long id, Status status); <br />
_Status_ is an Enum that describes the status of the parking space: Free, Occupied or PartlyOccupied.




# API Documentation:
## Vehicle API

- @GetMapping("/vehicles")
Get a list of all the vehicles that have entered the parking lot (also the ones that already left).

- @GetMapping("/vehicles/{id}")
Get Vehicle object by its id

- @GetMapping("/vehicles/cost/{id}")
 Get cost of parking by vehicle id (assuming the vehicle has already exited)
 
- @PostMapping("/vehicles/parking/{id_list}")
  Add a new vehicle to the parking lot in parking space(s) id_list. 
   - Example 1: if a car just parked in parking space 10, we create a post request on http://localhost:8080/vehicles/parking/10, and we sent as an input body the Vehicle object:
`  {"type": "Car"}`
    
    - Example 2: if a bus just parked in parking spaces 10-13, we create a post request on http://localhost:8080/vehicles/parking/10,11,12,13, and we sent as an input body the Vehicle object:
 ` {"type": "Bus"}`
    
- @PutMapping("/vehicles/{id}")
  Update vehicle information by vehicle id, giving the updated Vehicle object in the input body.
  
- @PutMapping("/vehicles/exit/{id}")
  When a vehicle leaves the parking lot and the parking space(s) it occupies are now free (id = vehicle id). In the output we can see the exit time and the cost of the parking.

## Parking lot API
  
-  @GetMapping("/parkinglot")
  Get all parking spaces
  
- @GetMapping("/parkinglot/{id}")
  Get parking space by id

- @GetMapping("/parkinglot/occupied")
Get a list of all the occupied parking spaces

- @GetMapping("/parkinglot/free")
Get a list of all the free parking spaces

- @GetMapping("/parkinglot/partly-occupied")
Get a list of all the partly occupied parking spaces (that are occupied by one motorbike)