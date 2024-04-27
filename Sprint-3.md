# Connectivity scenarios

_Jesús Dávila:_

| **ID** |   01         |
|--------|--------------|
| **Event Description** | The user are saving his preferences of tastes or diet restrictions and the connection is lost before push the accept button |
|  **System response**  | The system should detect that the connection was lost and allow the user to continue, save the preferences selected locally and wait for connection to upload the preferences to Firebase |
| **Possible Antipatterns** | Non-existent result notification |
| **Caching + Retrieving strategy** | Online first - Network Falling Back to Cache |
| **Storage Type** | Preferences |
| **Stored DataType** | String, Boolean |

| **ID** |   02         |
|--------|--------------|
| **Event Description** | The user are trying to modify its preferences but there is not connection |
|  **System response**  | If it never have been used the system should detect that there is not connection and block the option of modify the diet restrictions and tastes modify option, also displays a text that says to the user that the option will be available when the app recovers connection, if the system already has loaded a past preferences it should be showed |
| **Possible Antipatterns** | Blocked App, Lost content, Non-existent result notification, Unavailable functionality after connection recovery |
| **Caching + Retrieving strategy** | Online first - Network Falling Back to Cache |
| **Storage Type** | Preferences |
| **Stored DataType** | String, Boolean |

_Daniel Garcia:_

| **ID** |   03         |
|--------|--------------|
| **Event Description** | The user is trying to make Sign Up on Unifood but the connection is lost when pushing the Sign Up button |
|  **System response**  | The system should detect that the connection was lost and does not allow the user to continue to the next view, the app keeps waiting for the connection to be restored and sends a message to the user that the connection was lost |
| **Possible Antipatterns** | 2, 4 |
| **Caching + Retrieving strategy** | 2, 4 |
| **Storage Type** | 2.c - 2.b |
| **Stored DataType** | Dic, <key, value> |

| **ID** |   04         |
|--------|--------------|
| **Event Description** | The user is trying to login in Unifood app but the connection is lost when pushing the login button |
|  **System response**  | The system should show a message that the connection was lost and do not allows the user to see the restaurant view, the system waits till there is connection |
| **Possible Antipatterns** | 2, 4 |
| **Caching + Retrieving strategy** | 1, 2 |
| **Storage Type** | 2.c - 2.b |
| **Stored DataType** | Dic, <key, value> |

Carlos Pinto 
| **ID** |   05         |
|--------|--------------|
| **Event Description** | The user is viewing a list of recommended restaurants, and the connection is lost during the retrieval of restaurant data. |
|  **System response**  | The system should present cached data (if available) to the user and notify them of the lost connection. Once the connection is restored, the system should refresh the list of recommended restaurants. |
| **Possible Antipatterns** | 3, 4, 7|
| **Caching + Retrieving strategy** | 2. Network falling back to cache |
| **Storage Type** | 1a. Shared Preferences |
| **Stored DataType** | List recommended restaurant |

| **ID** |   06         |
|--------|--------------|
| **Event Description** | The user requests a list of nearby restaurants, and the connection is lost during the data retrieval process. |
|  **System response**  | TThe system should detect the connection loss and present the user with a message indicating the lack of connectivity. It should allow the user to access cached data, if available, or prompt the user to try again later. Once the connection is restored, the system should refresh the list of nearby restaurants and update the UI accordingly. |
| **Possible Antipatterns** | 3, 4, 6 , maybe 5|
| **Caching + Retrieving strategy** | 2. Network falling back to cache  or 5. Cache then network|
| **Storage Type** | 1a. Shared Preferences |
| **Stored DataType** | List<RestaurantData> |

# Business Questions

* Which dishes on the menu don't seem to be popular with customers or don't sell well? WHY: This question aims to identify potential pain points or inefficiencies within the restaurant's menu that could be negatively impacting customer satisfaction and sales performance. (Daniel Garcia)
*Which are the less use time views of the app? WHY: This questions will help to identify possible unused or deprecated features or views in the app that could be improved or removed (Jesús Dávila)

# Implemented Features

**1. Set the preferences of the app (_Jesús Dávila_)

* **Eventual connectivity Strategy(ies):** The application verify if there is connection available to take the information of the dietary restrictions and tastes available to use from Firebase, if not a text will shown that is not possible to modify the dietary restrictions and the tastes. Also in the view to modify the restrictions if there is not connection to get the images from internet a generic image and a text will be shown to identify which dietary restriction or taste are the user selecting.

* **Local Storage Strategy(ies):** For this feature Local Preferences are used to save the user preferences and to make it available to other views that could need it, additionaly the Local Preferences are used to set the preferences view when the user will modify the preferences again.

* **Multi-Threading Strategy(ies):** Two coroutines are used, one with the IO Dispatcher to get the information from Firebase and the other one with the Main Dispatcher to set the whole preferences view adapting it to the phone dimensions.

* **Caching Strategy(ies):** Two caching structures to store the name of the diet restrictions and the tastes (ArrayMap<String, String>) also image caching in memory are used with the library Picasso to place the images of the restrictions and the tastes into the views and buttons.


**2. Context Aware Functionality:** Filter just for nearby restaurants according to user´s location.
* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**
In this feature, since we are talking about nearby restaurants using the user's location, it is important to use multithreading since it is necessary for the application to remain responsive and not blocked while loading the nearby restaurants while doing the operation and so on. Therefore, we apply multithreading, where the RestaurantViewModel coroutines are used to request data from the restaurant asynchronously in a secondary thread: Dispatcher.IO. Therefore, the restaurantActivity uses lifecycleScope to run showNearbyRestaurants asynchronously and protect the activity from lifecycle cancellation.

* **Caching Strategy(ies):**

**3. Smart Feature:** Show recommended restaurants for the user based on his preferences.

* **Multi-Threading Strategy(ies):**
In this strategy, we use Kotlin coroutines to handle fetching data asynchronously and efficiently. CoroutineScope is used with cache and disk memory management with Dispatchers.IO.

* **Caching Strategy(ies):**
In this strategy, the cache memory is used for the recommended restaurant data, in general, it is intended to use android.util.LruCache<K, V>, which is a cache implementation with replacement by the LRU (Least Recently Used) algorithm. This algorithm has the advantage of automatically removing the least used entries when the cache reaches its maximum capacity, allowing for efficient use of memory. Since the data of recommended restaurants may change over time, which might be suitable for handling recommended restaurants.

**4. User Authentication functionality:** Authentication using email and password. (Sign up request name, email, password and password confirmation)
* **Eventual connectivity Strategy(ies):** 
When the user is trying to make sign up or login and the mobile is without connection, there will be an advert that there is no internet and the fields of input and buttons will be blocked. When there is connection the app will show a message that there is connection and the fields will be unlocked.

* **Local Storage Strategy(ies):** 
We use shared preferencees for saving the user and email on the device, this will allow to see the profile without looking up for extra information. The values of this file will update each time a user starts the session on the app or that the user creates a new profile on the Sign Up. The shared preferences is called UserData, that allows to save the email, name and uid for using it on the app.

* **Multi-Threading Strategy(ies):**
Use of tasks and listeners. We use tasks and listeners at the moment of creating users on the data base. We create a task when a document is uploaded on firebase and then we use the listener for making actions depending on the result of the asynchronus task. We also use coroutines for making petitions to the data base. We use coroutines for the business question of Sprint 2: showMostVisitedRestaurants, this coroutines are managed by the function launch of the lifecycle scope.

* **Caching Strategy(ies):**
The user will have the chance to upload a profile picture in the profile View. This picture will be cached with picasso by this the user will have the possibility to look to the picture if there is any chance that the last version of internet is not available for downloading 

**5. Functionalities using external services:** Show the restaurant´s detail with all the information provided by the backend.
* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**

* **Caching Strategy(ies):**

**Warning:** To see the Preferences View you go Profile/View and Manage your account Preferences

# Ethics Video

https://uniandes-my.sharepoint.com/:v:/g/personal/j_davilap_uniandes_edu_co/ER_B9TRiFddHuIkzzLkT7a0BhhjwujQswZC_WRS06U6pkA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=SAGWUv

# Tools Evidence
## Kotlin Project
https://github.com/orgs/ISIS3510-202401-Team31/projects/3

https://github.com/ISIS3510-202401-Team31/Android-Kotlin/milestone/2
