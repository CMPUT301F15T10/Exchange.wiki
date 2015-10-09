import junit.framework.*;

	// UserAccess class contains information regarding what services should be available to user once user is logged in based on whether there is internet connectivity or not
	// UserAccess should have a field called Mode. If Mode=1 then it suggests that there is internet connectivity. If it is 2 then no internet connectivity.
	
	// WebDataIO class contains methods for uploading local data to web server and for downloading back server data. Data can be trades, inventory information like item listings, etc. 
	// CacheData class is responsible for any kind of cache management required for the App including caching visited friends' inventories.

	// I havent written any of these above classes yet so I dont have any concrete details about their methods yet.

public class OffineBehaviourTest{

	public static void testOfflineMode(UserAccess MyUserAccess){

		//Description: It basically checks what mode should the App have based on internet connectivity/non connectivity.It takes in UserAccess object and then checks whether it equals to a local variable testMode which is set to the value with which MyUserAccess.Mode will be compared.
		//When to be called: For two cases. 1) When purposely the internet connection is set off, then testMode=2. 2) When we have internet connection, then testMode=1.
		//From where it will be called: It will be called from inside UserAccess class once UserAccess.Mode is set.

		int testMode=1; //Suppose it will be used to check whether MyUserAccess.Mode is 1 when it should be 1 as this is "with internet connectivity" scenario
		
		assertEquals(testMode,MyUserAccess.getMode()); //getMode returns Mode field 
	}

	public static void testItemUpload(WebDataIO MyWebDataIO){

		//Description: Tests whether once the app got the internet connection, it was able to succesfully upload the items or not. 
		//When to be called: User updated his inventory being offline and then got online
		//From where it will be called: It will be called from inside WebDataIO class right after the code for uploading Items has been executed.

		assertTrue(MyWebDataIO.getUploadAddItemFlag()); //getUploadAddItemFlag returns UploadAddItemFlag which contains the return value from the method that codes the functionality for uploading Items. If successfull, then UploadAddItemFlag is true otherwise false.
	}

	public static void testItemUpload(WebDataIO MyWebDataIO){

		//Description: Tests whether once the app got the internet connection, it was able to succesfully upload the items or not. 
		//When to be called: User updated his inventory being offline and then got online
		//From where it will be called: It will be called from inside WebDataIO class right after the code for uploading Items has been executed.

		assertTrue(MyWebDataIO.getUploadDeleteItemFlag()); //getUploadDeleteItemFlag returns UploadDeleteItemFlag which contains the return value from the method that codes the functionality for deleting Items on the data server. If successfull, then UploadDeleteItemFlag is true otherwise false.
	}

	public static void testTradeUpload(WebDataIO MyWebDataIO){
		//Description: Similar method for testing as testItemUpload. This method tests for trades.
		//When to be called: User created a trade request offline and then got online.
		//From where it will be called: It will be called from inside WebDataIO class right after the code for uploading trade has been executed.

		assertTrue(MyWebDataIO.getUploadTradeFlag()); //getUploadTradeFlag returns UploadTradeFlag which contains the return value from the method that codes the functionality for uploading Trade. If successfull, then UploadTradeFlag is true otherwise false.
	}

	public static void testFriendInventoryCache(CacheData CacheDataObj, String friend){
		// String friend is the name of the friend against whom the inventory is cached.
		//Description: Tests whether visited friend's inventory has been cached or not.
		//When to be called: After User visits a friend's inventory
		//From where it will be called: As of now I havent planned the inner system of friends and inventories so I will leave it a bit abstract but as soon as the user leaves the friend's inventory, this test method should be invoked. 
		
		assertTrue(CacheDataObj.checkInventoryCacheEntry(friend)); //this method takes friend string as an input and searches the local cache file for any entry which matches the friend string. If found, then it returns true.
	}


}
