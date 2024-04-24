# Corrections/Improvements from Sprint 2

# Connectivity scenarios

_Jesús Dávila:_

| **ID** |   01         |
|--------|--------------|
| **Event Description** | The user are saving his preferences of tastes and the connection is lost before push the accept button |
|  **System response**  | The system should detect that the connection was lost and allow the user to continue, save the preferences selected locally and wait for connection to upload the preferences to Firebase |
| **Possible Antipatterns** | Non-existent result notification |
| **Caching + Retrieving strategy** | Online first - Network Falling Back to Cache |
| **Storage Type** | Preferences |
| **Stored DataType** | String, Boolean |

_Daniel Garcia:_

| **ID** |   02         |
|--------|--------------|
| **Event Description** | The user is trying to see the details of a restaurant and the connection is lost when trying to enter the view of RestaurantDetail |
|  **System response**  | The system should detect that the connection was lost and does not allow the user to continue to the next view, the app keeps waiting for the connection to be restored |
| **Possible Antipatterns** | 2, 4 |
| **Caching + Retrieving strategy** | 2, 4 |
| **Storage Type** | 2.c - 2.b |
| **Stored DataType** | Dic, <key, value> |

| **ID** |   03         |
|--------|--------------|
| **Event Description** | The user is trying to see the payment methods, the petition is sent but there is no answer of the server because of the lost of connectivity |
|  **System response**  | The system should cancel the process and do not enters the profile view, the system waits till there is connection |
| **Possible Antipatterns** | 2, 4 |
| **Caching + Retrieving strategy** | 1, 2 |
| **Storage Type** | 2.c - 2.b |
| **Stored DataType** | Dic, <key, value> |


# Business Questions

* Which dishes on the menu don't seem to be popular with customers or don't sell well? WHY: This question aims to identify potential pain points or inefficiencies within the restaurant's menu that could be negatively impacting customer satisfaction and sales performance. (Daniel Garcia)

# Implemented Features

**1. Functionalities using phone´s sensors:** The restaurants shown have the distance between them and the user. 

* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**

* **Caching Strategy(ies):**

**2. Functionalities answering type 2 questions:** Show the distance between the campus and the user in his profile.
* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**

* **Caching Strategy(ies):**

**3. Context Aware Functionality:** Filter just for nearby restaurants according to user´s location.
* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**

* **Caching Strategy(ies):**

**4. Smart Feature:** Show recommended restaurants for the user based on his preferences.
* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**

* **Caching Strategy(ies):**

**5. User Authentication functionality:** Authentication using email and password. (Sign up request name, email, password and password confirmation)
* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**

* **Caching Strategy(ies):**

**6. Functionalities using external services:** Show the restaurant´s detail with all the information provided by the backend.
* **Eventual connectivity Strategy(ies):** 

* **Local Storage Strategy(ies):** 

* **Multi-Threading Strategy(ies):**

* **Caching Strategy(ies):**

# Ethics Video

# Application Release





# Tools Evidence
## Kotlin Project
https://github.com/orgs/ISIS3510-202401-Team31/projects/3

https://github.com/ISIS3510-202401-Team31/Android-Kotlin/milestone/2

## Backend Project

https://github.com/orgs/ISIS3510-202401-Team31/projects/4



https://github.com/ISIS3510-202401-Team31/Backend/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Backend/milestones

## Analytics Project

https://github.com/orgs/ISIS3510-202401-Team31/projects/5


https://github.com/ISIS3510-202401-Team31/Analytics/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Analytics/milestones