Welcome to the dronuts-2019-group-4 wiki! <br/><br/>

**REACT FRONTEND**<br/>
We addressed Story [Menu and Cart](https://github.com/CMU-17-356/dronuts-2019-group-4/issues/2)<br/>

**PAPER PROTOTYPES** <br/>
[Michael Paper Prototypes](Michael-Paper-Prototypes.pdf "Michael Paper Prototype PDF")<br/>
[Saransh's Paper Prototypes](Saransh_paper_prototypes.pdf "Saransh's Paper Prototypes PDF")<br/>
[Benji's Paper Prototypes](https://github.com/CMU-17-356/dronuts-2019-group-4/tree/master/paper_designs/benji)
<br/><br/>
<br/>**Data Model Examples**
<br/><br/>
user example <br/>
{ email: "ma@andrew.cmu.edu", <br/>
username: "machang", <br/>
isCustomer: 1, <br/>
password: "asdaFDFD", <br/>
birthdate: "07-01-2000", <br/>
addresses: [{ number: "5000", <br/>
streetname: "Forbes Ave", <br/>
city: "Pittsburgh", <br/>
state: "PA",<br/>			
zipcode: "19063"}]}<br/><br/>

order example <br/>{address: {<br/>
			number: "5000",<br/>
			streetname: "Forbes Ave",<br/>
			city: "Pittsburgh",<br/>
			state: "PA",<br/>
			zipcode: "19063"},<br/>
	donuts: ["glazed", "glazed", "chocolate"],<br/>
    price_dollars: 23,<br/>
    price_cents: 45,<br/>
	user: "sdsdsdsf",<br/>
	timeOrdered: 234423124}<br/>
<br/>
drone example { id: "abcada", dateAdded: "07-01-2018", deliveries:123}
<br/><br/>**schema **
userSchema = {email: String, //contains @ <br/>
	    username: String,<br/>
	    isCustomer: boolean,<br/>
	    password:  String, // salted, hashed password <br/>
	    birthdate: String //format('MM-DD-YYYY') <br/>
	   addresses: [{ 
			number: Int,<br/>
			streetname: String,<br/>
			city: String,<br/>
			state: String,<br/>
			zipcode: String, //Format 12345, 12345-6789 or 12345 6789}] <br/>//user can have multiple addresses saved <br/>
}<br/>
<br/>
droneSchema = {<br/>
	id: String,<br/>
	dateAdded: String, // format('MM-DD-YYYY')<br/>
	deliveries: Int //positive <br/>
}<br/>
<br/>
orderSchema = {<br/>
	address: {
			number: Int,<br/>
			streetname: String,<br/>
			city: String,<br/>
			state: String,<br/>
			zipcode: String, //Format 12345, 12345-6789 or 12345 6789 
		},<br/>
	donuts: [String], <br/>
    price_dollars:Int, //positive <br/> 
    price_cents: Int, //0 -99 <br/>
	user: String, // username of the user ordering <br/>
	timeOrdered: Int // time in milliseconds <br/>
} <br/>