```js
{
    entities: {
        users: {
            1: {
                id: 1, 
                email: "user1@findmi.com"
            },

	    2: {
		d: 2,
		email: "user2@findmi.com"
            }
	},

	listings: {
		   1: {
		       id: 1, 
		       price: 100000,
		       bedrooms: 2,
		       bathrooms: 2,
		       sqft: 800,
		       address: '123 Main Street New York, NY 10001',
		       listingType: 'sale',
		       yearBuilt: '2000',
		       description: "2 bed, 2 bath in the middle of the city",
		       condo: false,
		       airCond: 'window',
		       parking: '1 garage',
		       monthlyHoaFee: 0,
		       pricePerSqft: 125,
		       overview: "Very nice home, don't miss this great home near the train station",
		       views: 1,
		       saves: 1,
		       ownerId: 1 
                   },
                   2: {
		       id: 2, 
		       price: 500000,
		       bedrooms: 3,
		       bathrooms: 2,
		       sqft: 1000,
		       address: '321 Main Street New York, NY 10001',
		       listingType: 'sale',
		       yearBuilt: '2007',
		       description: "3 bed, 2 bath with great view of the city",
		       condo: false,
		       airCond: 'window',
		       parking: 'none',
		       monthlyHoaFee: 500,
		       pricePerSqft: 500,
		       overview: "Make this yours, situated in a lovely neighborhood and nearby all transportation",
		       views: 10,
		       saves: 5,
		       ownerId: 2 
		   }
	},
	favorites: {
		    1: {
			id: 1,
			ownerId: 1,
			listingId: 1
		    },

		    2: {
			id: 2, 
			ownerId: 2, 
			listingId: 2
	            }
	}
    },

    ui: {
        loading: true/false,
        modal: true/false
    },

    errors: {
        login: ["Incorrect username/password combination"],
        listingForm: ["Description can't be blank"],
    },

    session: {
        currentUserId: 213,
        sessionToken: "BCrypt_session_token"
    }
}
