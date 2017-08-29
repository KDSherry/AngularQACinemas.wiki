		//The below code is the function from the API you'll be using to update the DB using mongoose,
		//You don't need to add this to the component, just here for reference purposes:


		//update a item:: UPDATE
		router.put('/showings/:id', function(req,res,next){
			Showing.findByIdAndUpdate({_id: req.params.id}, req.body).then(function(){
				Showing.findOne({_id: req.params.id}).then(function(post){
					res.send(post);
				});	
			});
			/*res.send({type: 'PUT'});*/
		});


		//Not tested the code below, more of a guide to point you the right way than just work.
		//If you have any questions please ask




		// The next line will show imports you will need to import the HTTP access stuff:
		import { HttpClient, HttpErrorResponse } from '@angular/common/http';


		//you will need to include this within the constructor private _http: HttpClient  something like the next line:
		constructor(private _http: HttpClient)


		//The code below here is half-adapted from my react assessment, so it may have some react bits left in it to fix up:
		//I'm not sure if I'm using the any datatype right, that may need to be checked.
		//Haven't added arguments to pass showingID, showing details, or seats available value to the method, may need to do this

		editShowingToDB(): Observable<Any[]>{
				/*
				//create an object with all the details of the one you wish to update
				let testInsertBug = {id: 7, issueId: "TEST-00001", dateCreated:"03/07/2017 11:38", 
									summary: "Issues can be duplicated", description: "Some of the issues created are being duplicated", highPriority : "FAlSE", severity: "MEDIUM", 
									reporter : "GarethF", assignedUser: "Un-assigned", actions: [], status: "TO DO"};
				*/


				private _showingsEditURL = 'http://localhost:3010/api/showings/' + /*SHOWING ID VARIABLE HERE*/;
				
				
				//you'll need to get the details from the showing, and create a copy of it, and change the values you want updated.
				
				showingToUpdate = new IShowing([{
				"id" : "",
				"movieID" : "",
				"cinemaID" : "",
				"showingTime" : "",
				"showingDate" : "",
				"screenType" : "",
				"seatsRemaining" : /*updated remaining seats value here*/
					}]);
					
					
					
				//stringify it to send it over http	
				showingBody = JSON.stringify(showingToUpdate);
				
				return this._http.put<Any[]>(this._showingsEditURL, showingBody)
				.catch(this.handleError);
				
			}
			
			
			