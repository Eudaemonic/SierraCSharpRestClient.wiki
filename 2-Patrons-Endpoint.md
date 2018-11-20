## Patron Endpoint

Once you have created an instance of IPatron interface using the following:

There are two interfaces. 

* IStronglyTypePatronApi
* PatronApi

The strongly typed API will return an instance of a concrete class - Patron, Patrons, Checkout, Checkouts. This class, is an abstraction of the PatronApi which does all the requesting - we just use NewtonSoft to deserialize the JSON response. 

Here is an example:

Create an instance of the class:

`var _patron = new PatronsApi(new SierraRestClient(baseUrl, clientKey, clientSecret)));`

You can call something like:

	var patron = new StronglyTypedPatronApi(new SierraRestClient(BaseUrl, ClientKey, ClientSecret));

	var x = _patron.Get({Id});

	Assert.AreEqual(x.barcodes.FirstOrDefault(),"{barcode}");

T