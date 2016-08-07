# How to use


**First add XConomy to your dependencies:**


Eclipse: Right-click on your project > Properties > Java Build Path > Libraries > Add external jar


NetBeans: Right-click on your project > Properties > Libraries > Add JAR/Folder


**Second:**

Create a new API-Object with:


`XConomyAPI XConomy = new XConomyAPI( <Your Plugin> )`


**Last but not least:**

Use XConomyAPI !

# IMPORTANT:
**To prevent XConomy from doing weird things like transform 1.45 to 1.450000000 use the DoubleFormatter-Class if a double has more than 2 numbers behind the comma.**

# Methods

**GetPlayerAccount()**

Return type: [Account]
(https://github.com/Th3Shadowbroker/XConomy/blob/master/src/net/th3shadowbroker/XConomy/Objects/Account.java)

Usage: `XConomy.GetPlayerAccount( Player/OfflinePlayer/UUID );`


**GetCurrencyName()**

Return type: String

Usage: `XConomy.GetCurrencyName( SHORTNAME/FULLNAME );`


**GetCache()**

Return type: [PlayerCache]
(https://github.com/Th3Shadowbroker/XConomy/blob/master/src/net/th3shadowbroker/XConomy/Cache/PlayerCache.java)

Usage: `XConomy.GetCache();`


**GetOverrides()**

IMPORTANT: WORKING IN LATER VERSIONS

Return type: [OverrideManager]
(https://github.com/Th3Shadowbroker/XConomy/blob/master/src/net/th3shadowbroker/XConomy/Addons/OverrideManager.java)

Usage: ` XConomy.GetOverrides(); `


**Write()**

Return type: Is void

Usage: `XConomy.Write( "Your message!" );`


**GetPermission()**

Return type: Permission

Usage: `XConomy.GetPermission( USER, ADMIN, ATM );`


**GetXConomy()**

Return type: [XConomy: Main-Class]
(https://github.com/Th3Shadowbroker/XConomy/blob/master/src/net/th3shadowbroker/XConomy/main.java)

Usage: `XConomy.GetXConomy();`

