# Value Proposition


The value proposition of the app is to provide users with a seamless and comprehensive platform for discovering, reviewing, and sharing dining experiences at local restaurants. By offering a user-friendly interface, the app allows food enthusiasts to easily find and rate restaurants, helping others make informed dining decisions based on authentic customer feedback. For restaurant owners, the app serves as a valuable tool to engage with customers, gather actionable insights from reviews, and enhance their online presence. Additionally, users benefit from exclusive discounts and deals, making dining out more affordable and enjoyable. This holistic approach ensures that both diners and restaurant owners find significant value in the app, fostering a thriving community of food lovers.


# Micro-optimization Strategies

### 1. Restaurant Activity: 
(Carlos Pinto)
Before implementing the micro-optimization, both the level of GPU and memory consumption is evaluated when starting the view or some action within the RestaurantActivity using the tool that can observe the performance in Profiling Tools.

When you start the restaurant view, you get the following results:
<img width="1232" alt="Profiling2" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/300c43c0-a98f-4f2d-b604-654a491b8efe">

As can be seen, there is a large CPU consumption exceeding 50% and the memory used within the application is constantly increasing, reaching almost 512 MB. However, after a while when all the images have been loaded, we may notice a difference in GPU and Memory usage when a different preference such as "Dairy Free" is selected to list the restaurants according to that preference. Preferably, you get less memory consumption, which could be the proper use of memory by implementing caching and local memory strategies:

<img width="1226" alt="Profilin3" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/edf38183-4e30-4bd7-ad38-beeccc61f86a">

Now, we analyze a little more detail of CPU consumption thanks to the profiling tool, the majority of the consumption of said CPU and memory is due to the need to paint the views, along with the restaurants that are listed as closest restaurants, Recommended restaurants, most visited restaurants and so on, all of this requires computing power to be able to display them:

<img width="875" alt="profiling4" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/3efcd79f-2499-4f28-8f3b-4e6cdae67c95">
<img width="1223" alt="profiling5" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/3ac08646-ad9f-4e27-95f4-45bdf630ba6d">

Based on these analyses, we could identify some possible improvements or apply micro-optimization in which we could reduce the level of CPU consumption for good practices. Below are some proposals in which we could implement: 

How to list the recommended restaurants requires using the recycler view several times, in the current code we see that I am using viewHolder but with the LayourInflater command, in which we could improve the following in that class:
 
- Use View Binding or Kotlin Synthetics to improve readability and reduce boilerplate in the RestaurantViewHolder class. On the other hand, if the methods Picasso uses are loading images from URLs that do not change frequently, as the images do not change frequently perhaps you could consider using an image cache to reduce loading time. And also within the code we are using methods that can update the data efficiently as I am already using DiffUtil, which is excellent for efficient updates. However, the implementation of areContentsTheSame should be reviewed for accuracy and efficiency.

- Avoid creating new repetitive objects in onBindViewHolder. For example, using String.format or context.getString in every onBindViewHolder call can be expensive. We could try moving these operations out of onBindViewHolder if possible, or use preformatted values. We use Picasso and it may be efficient, but Glide is known for being faster and having better memory management in some situations. Let's consider whether switching to Glide improves performance with Picasso since yellow colors are found within the profiling analysis. Furthermore, as seen in class, the attempt is to reduce the amount of findViewById as much as possible, so we will continue using View Binding. 

- Another proposal that we could apply is to improve the view of the elements of the views that use the restaurant view, which like Reduce the use of LinearLayout, try to change and use ConstraintLayout to reduce the depth of the view hierarchy, which can improve performance. And the other thing would be to optimize the use of CardView, at this moment I am using CardView either for its shadow effect, let's consider or implement if necessary or implement to obtain the same effect with ConstraintLayout.

Below, the RestaurantListAdapter code will be shown before implementing micro-optimization in which the performance analysis results obtained previously were given:

<img width="656" alt="beforeMicro1" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/4f1ff929-5be0-45d6-a23e-1206cf46d617">

#### Implement micro-optimization

The micro-optimization that was previously proposed is implemented, the use of binding, the possibility of changing with Glide with Picasso whether it can be improved or not, also the use of intent and other elements that have been proposed.

<img width="715" alt="AfterOp1" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/90d144e4-9e2c-4bdc-a8e8-7c9ba9123315">
<img width="602" alt="AfterOP2" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/5ccaf1cd-5d26-48db-8a8c-2b17dbf3f335">

After implementing some micro-optimization and performing a performance capture using the Porfiling Tools tool, the following results were obtained:

<img width="1226" alt="ProfilinOpt1" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/30e23622-2e9a-4c6b-b4b5-b982131666c4">
<img width="1231" alt="ProfilinOp3" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/2c3aedc4-bd7a-49d0-88c2-3f317fe2a816">
<img width="1219" alt="ProfilingOp2" src="https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/98607003/69f761f0-cfc8-482c-9e23-8897434c505d">

Based on this result with the analyzes that were previously obtained in the previous graphs, we can see that the level of CPU consumption has actually decreased and not only that, but also the memory consumption has decreased, since the memory used by the application does not reach up to more than 500MB, and as can be seen in the graph, the peak of CPU consumption is almost 60% and does not reach almost 80%, which is the CPU level consumed in the previous analysis before applying the micro-optimization. 

Effectively reducing repetitive calls on view elements, switching from Piccasso to Glide and others like binding. All of this effectively improved performance in both CPU and memory.


### 2. Login Activity:

(Daniel Garcia) It's important to mention in this view that the usage of CPU and memory in this view is pretty low comparing it with other views of the app. So there is no need of using a micro-optimization strategy for making the view more efficient. The CPU usage is minimal at the point shown in the screenshot, indicating no significant processing is occurring during this period. The memory usage remains steady at around 70.2 MB, reflecting stable memory consumption without significant spikes or drops. This suggests efficient memory management and no memory leaks. Overall, the profiler data indicates that the LoginActivity performs efficiently in terms of memory usage and CPU activity, with a smooth transition to the subsequent activity without any apparent resource issues.

![image](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69726976/35574b0a-4039-463d-850e-aa6e61bb9ca8)

### 3. Preferences Activity:

(Jesús Dávila) When I use the profiler to evaluate the performance of the app in this view we can see that the view does not consume so much CPU, the high levels of consumption are the moments when a view is released and this levels does not exceed 37% of CPU, in terms of memory it appears to be like constant, the graphic does not give us clue of memory leaks at the beginning, the high levels of memory are around 111MB which is not a lot.

![First Profiling](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/7e616305-5264-478b-a0a2-e5faf9c9b8fb)

In order to apply micro-optimizations to the code I use Lint to see improvement opportunities by modify the code

![Lint suggestions](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/6cdbc7e0-ff93-42ae-9332-1b56fbd92f53)

The most high problem identified by Lint is the fact that the LayoutInflater does not have a root, in this case is because we are inflating the whole view, also Lint identify a possible memory leak due to the Singleton class that saves an instance of FireStore in order that many Repositories can access to the same instance of the database, however, Lint says thath have a long time instance this could be a memory leak.

![Lint analysis](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/172a80cd-ec6b-45f4-8842-85483e3c6ea0)

Because the app works with this FireStore instance I omitted this for a while because this Singleton class is needed to support many functions of the app.

Sreaching for more oportunities of micro-optimization I try to analize the overdrawing of the view and I can see that the main images showed by Picasso have a 4x overdraw level, this is expected because the images are taken from the internet and most of it does not have transparent background.

![Overdrawing 1](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/95ef9e79-c8b9-4965-90d2-144d2460d405)
![Overdrawing 2](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/cce128d2-acca-4f5d-984a-c57c7493b0d1)


I consider that I exceeded the use of findViewById and this could influence in the drawing time of the view

![findViewById](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/924ef25b-8415-4cda-a59c-563b5aee1bd8)

So, I change it to the use of Binding in terms to spend a little less in the render time

![image](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/cbe3b800-5239-4209-ae36-2af03035257c)


With this I run the profiler again and it seems to be almost the same behavior, it is true that the amount of maximum memory on the view is a little bit less than before with a maximum of 106 MB, but in terms of CPU it had a significant reduce on the maximum levels of consumption to only 10% of the CPU

![Second Profiling](https://github.com/ISIS3510-202401-Team31/Android-Kotlin/assets/69691593/61b144d2-bb0e-4a94-a2b8-8ac462bac1ff)


# Implementation of Sprint 4 elements.


### a. Features  

* (Daniel Garcia) New view of reviews, it shows all the reviews users have give to several restaurants on the app, also it allows the user to make a new review on the app and it's saved on the reviews view of each user and in the reviews page in general. The button of reviews is on the profile view, to add a new review is on the reviews view.

* (Carlos Pinto) For the Sprint 2, the feature of listing recommended restaurants in the restaurant view was implemented, for the Sprint 3, the feature of listing the closest restaurants according to the cell phone's GPS was implemented, showing the restaurants close to the user.   For Sprint 4, the features of listing the details of the selected restaurant and listing the dishes or menu offered by said restaurant are implemented. The features of displaying the offers will also be implemented.

* (Jesús Dávila) The user can see the amount of points that he/she has earned and redeemed, also the amount of available points. These points allows the user to redeem offers from the restaurant where he/she has earned the points. The button to access this view and information is on the profile view by clicking on the text "View and manage your loyalty points"

### b. Business Question: 

* Which dishes on the menu don't seem to be popular with customers or don't sell well? WHY: This question aims to identify potential pain points or inefficiencies within the restaurant's menu that could be negatively impacting customer satisfaction and sales performance. (Daniel Garcia)

* Which plates have a good rating (>3) and also a comment that shows a good detail of the user experience? WHY: This question could help us to know if the feature of giving comments to the plates really is used or only the users prefer to give a numeric rating, also this could be used in order to know which plates are the most well rated ones. (Jesús Dávila)

### c. Eventual connectivity strategy(ies).

* (Daniel Garcia) In profile view, if there is no connection on the device. There will be a message shown in the view that requests the user to reconnect the mobile to internet. Because of the connectivity problem, the reviews button will not be available until the mobile has connectivity again.

* I used NetworkObservable to detect changes in network connectivity. This component observes the connection status and notifies observers when the connection is lost or reestablished. Following this, when the connection is lost, a notification will be shown indicating to the user that the connection was lost, some functionalities will be blocked, but the images will not be blurred but rather they will try to show the images saved in the cache and continue showing the data on the cell phone. When the connection is recovered, you will be notified that the connection has been reestablished and is updated.(Carlos Pinto)

* (Jesús Dávila) In the points view, first the system should verify that there is connection, if not, the information showed to the user will be the information saved on disk or cache which will be an old version of the summary of points that the user have. When the system detects that there is connectivity available again, it should update the information from the database.

### d. Local storage strategy(ies).

* (Daniel Garcia) In the reviews view, there will be a button that allows the user to look up for all the reviews the user has make during his history on the app. This is shown thanks to a share preferences, that saves all the reviews on the mobile and the user could look them up on this view.

* Caching is used to save temporary data such as recommended restaurants or nearby restaurants. Following this, SharedPreferences is used for the data as user preferences for persistence. On the other hand, local storage will be created with Room for restaurant data if it exceeds requests to FireStore Firebase.(Carlos Pinto)

* (Jesús Dávila) For the points view app-specific files (a json file) will be used to save at least the 5 main restaurants where the user have points, this in order to accomplish the eventual connectivity scenario

### e. Multi-threading strategy(ies).

* (Daniel Garcia) In the reviews view, we use a coroutine for looking up to all the reviews users have made of every restaurant on the app. This will allow us to look up for reviews in a more fastful way and the response on the view is a table of all the reviews, whit the name of the restaurant, the name of the user, the comment of the review and the calification the user gives the restaurant.

* In multithreading, coroutines are also used such as DIspatcher.IO in the features in the new views that were created for Sprint 4. (Carlos Pinto)

* (Jesús Dávila) For the points view when the user have connection a Coroutine with a IO dispatcher will be in charge of get the information from Firestore. When the user have the information of the points of each restaurants another Coroutine with a Default dispatcher will be in charge of sort the restaurants by the amount of available points to show the first 5 to the user.

### f. Caching strategy(ies).
* In the caching structure, Picasso is used for the images that will be loaded more efficiently in the business question, we have Glide for the images as well but for the restaurants, to reduce CPU and memory consumption. We have LruCache that will save restaurants and is updated after a period of time, in order to reduce repetitive calls to firestore. (Carlos Pinto)

* (Jesús Dávila) An ArrayMap caching structure will be used to allocate all of the restaurants user points information from FireStore to be processed later by the system. Also, Picasso image cache will be used to have the restaurant's images available in order to show it to the user even if there is not connection avilable.

## Ethics Video

https://uniandes-my.sharepoint.com/:v:/g/personal/j_davilap_uniandes_edu_co/EZOx8hHd3AhIqfKsR0UZVhABE7ac1fx7Y0ZBqKK--JAnGg?e=l2Z8Yz

# Evidence Repository Tools 

## Kotlin Project
https://github.com/orgs/ISIS3510-202401-Team31/projects/3

https://github.com/ISIS3510-202401-Team31/Android-Kotlin/milestone/3


