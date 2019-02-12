Welcome to the dronuts-2019-group-4 wiki!
**Data Model Examples**
user example { email: "ma@andrew.cmu.edu",
		username: "machang",
		isCustomer: 1,
		password: "asdaFDFD",
		birthdate: "07-01-2000",
		addresses: [{ number: "5000",
			streetname: "Forbes Ave",
			city: "Pittsburgh",
			state: "PA",
			zipcode: "19063"
		}]}

order example {address: {
			number: "5000",
			streetname: "Forbes Ave",
			city: "Pittsburgh",
			state: "PA",
			zipcode: "19063"},
	donuts: ["glazed", "glazed", "chocolate"],
    price_dollars: 23,
    price_cents: 45,
	user: "sdsdsdsf",
	timeOrdered: 234423124}

drone example { id: "abcada", dateAdded: "07-01-2018", deliveries:123}
**schema **
userSchema = {email: String, //contains @
	    username: String,
	    isCustomer: boolean,
	    password:  String, // salted, hashed password
	    birthdate: String //format('MM-DD-YYYY')
	   addresses: [{
			number: Int,
			streetname: String,
			city: String,
			state: String,
			zipcode: String, //Format 12345, 12345-6789 or 12345 6789
		}]//user can have multiple addresses saved 
}

droneSchema = {
	id: String,
	dateAdded: String, // format('MM-DD-YYYY')
	deliveries: Int //positive 
}

orderSchema = {
	address: {
			number: Int,
			streetname: String,
			city: String,
			state: String,
			zipcode: String, //Format 12345, 12345-6789 or 12345 6789
		},
	donuts: [String],
    price_dollars:Int, //positive 
    price_cents: Int, //0 -99
	user: String, // username of the user ordering
	timeOrdered: Int // time in milliseconds
}
