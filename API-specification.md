>   title: Smart Tourist API
>   version: v1
>   
>   /users
> 	/current
> 		get:
> 			description: gets information about the current user
> 			queryParameters:
> 				access_token:
> 					displayName: Access Token
> 					type: string
> 					description: Token giving you permission to make call
> 					required: true
> 			responses:
> 				201:
> 		put:
> 			description: modifies information about the current user
> 			queryParameters:
> 				access_token:
> 		post:
> 			description: Adds information to the current user
> 			queryParameters:
> 				access_token:
> 			responses:
> 				201:				
> 	/create
> 		post:
> 			description: creates a new User
> 			body: UserDTO
> 			responses:
> 				201:
> 	/share
> 		post:
> 			description: share message on a social media platform
> 			queryParameters:
> 				access_token:
> 			body:
> 				message: string
> 				picture: file
>   /trip
> 	/active
> 		get:
> 			description: gets the active trip
> 			queryParameters:
> 				access_token:
> 			responses:
> 				200:
> 					body: TripDTO					
> 		put:
> 			description: modifies the active trip
> 			queryParameters:
> 				access_token:
> 				TripDTO: TripDTO
> 			responses:
> 				200:
> 	/create
> 		post:
> 			description: creates a new trip
> 			queryParameters:
> 				access_token:
> 			body: TripDTO
> 			responses:
> 				201:
> 				
> 	/allTrips
> 		get:
> 			description: gets all the trips for the current user
> 			queryParameters:
> 				access_token:
> 			responses:
> 				200:
> 					body: List<TripDTO>					
> 	/{tripId}
> 		get:
> 			description: gets information about a certain trip
> 			queryParameters:
> 				access_token:
> 			responses:
> 				200:
> 					body: TripDTO
> 	/removePointOfInterest
> 		delete:
> 			description: removes a point of interest from the current trip
> 			queryParameters:
> 				access_token:
> 				pointOfInterestId: number
> 			responses:
> 				200:
> 				
> 	/changeStatus
> 		put:
> 			description: changes the status of a point of interest for the active trip 
> 			queryParameters:
> 				access_token:
> 				pointOfInterestId: number
> 				pointOfInterestStatus : pointOfInterestStatus
> 				comment: string
> 			responses:
> 					200:					
>   /pointOfInterest
> 	/{pointOfInterestId}
> 		get:
> 			description: gets the information regarding a point of interest
> 			responses:
> 				200:
> 					body: PointOfInterestDto		