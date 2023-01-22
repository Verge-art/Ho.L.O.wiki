## Page content
I was stuck with the authorization so I decided to start working on the content of the pages. I added information to the home screen that explained what a hologram is and what the benefits and disadvantages are of a hologram. Then I created a universal Menu to navigate the site to other pages easily. 

## Measurements hologram
I did some more research on what measurements were the best for a hologram prism. The measurements were not the ones I was looking for but the ratio was always approximately the same so I converted the hologram to a size I thought would fit better. With a ratio of 1 to 6, I made the bottom base of one panel 30cm and the top base 5cm. To make the shape the correct size I calculated a height of 17,5cm to match the ratio of the previously found measurement.

## Sketchfab login authorization
I had some trouble getting the authorization to allow me to access the models. In the documentation, there were three different methods of authorizing a user. The first one was called authorization code, it was mainly for systems with little to no access to a browser. The second one was for browsers where the security of the client's secret could not be confirmed. This was the one I should have picked immediately but since I did not do enough research into what the difference between each grant type was, I picked the last one. The last type was password and email. This one was not secured at all and was also not made for browser-based applications.

## Styling pages
I was getting tired of working on the authorisation so I decided to start designing the homepage and setting up a small design system so that I would be able to design element faster. What did this mean? I made general classes, such as "double","full","half" and "bold". "double" was for elements with two columns, "full" is a section that has a background width of the full screen while "half" has a background width that is 65% of the page. In both elements the content is placed at 60% of the visual width. Lastly "bold" was for all the text elements that needed to be bold.

## Meeting with my coach
I started the meeting with my question on how I could fix the authorisation. That was the moment I realised the mistake I made before. I submitted a new request for the right grant type and the right redirect urI. After that we talked a bit about the materials for the hologram and how I would assemble the installation and what I could add to make it more user-friendly for other users.

## Logged in and reading zipfile
About an hour after my request I got a new confirmation that my grant-type had changed. I tried and could finally authorise my app. But I got redirected to the wrong URI, so I followed up on my request with the remark that the URI was wrong and half an hour later that was fixed too. So now I could get a zip of a free sketchfab model but I needed it to be a gltf or glb file in order to give it to threeJS. So with the help of the sketchfab documentation I found a library that can read and load zip files into the memory of a browser/page. The benefit of this is that the user does not need to manually download or install the 3D model.

## Reading Zip file and converting code
I had a look at all the possible ways on how I could read zip files online without downloading the file. Sketchfab suggested, as I said before, to use zip.js but I had quite the trouble with finding on how I could convert this code into some code I could use. This was written in an older version of javascript and used a lot of custom functions that were renamed and changed. Overall I had it very difficult to figure out where to start. After a little while I started to look for other solutions on how I could solve the problem. I watched some youtube videos but none where what I wanted to do. Until I found a video where he used a package to make an online zipreader. I researched the package a bit and found their documentation on how to unzip an extern file with their package. But again it was written in old javascript. New technology has brought us some tools and it would be a shame to not use it, so I gave the code to open ai and asked it to convert it to latest version of javascript and change the http.get (old version of fetch) to fetch. I copied the code from the ai and pasted it and it worked.

Before:

<img width="672" alt="Screenshot 2023-01-18 at 23 15 30" src="https://user-images.githubusercontent.com/91010943/213312202-9bb20938-4232-4d21-a7bd-e68cc133f564.png">

After:

<img width="413" alt="Screenshot 2023-01-18 at 23 15 38" src="https://user-images.githubusercontent.com/91010943/213312209-45679fb3-a676-4cdf-9536-8a42483c9cca.png">

## Displaying model
Now that I got the unzipped file from sketchfab all I had to do was give it to three.js, but as you would think this was not this easy. I went online and found a site that helped me with converting the file to a readable format for three.js. I lost a lot of time trying to convert and show this object on the screen. Once I was able to show the object on the screen I noticed a few things. One, there were no controls and second, it was dark. So to solve this I remembered we used orbit controls before and implemented that and added a hemisphere light to give it light.

## Account
Now that a hologram could be shown I went ahead and started working on the backend. To start off I made an account page where a user could find their sketchfab account details. Their username, email, and connected socials were all imported from the sketchfab account.

## Model sets
I wanted to add it so that a teacher can select and create his own sets with a library for the models. I started to work on the content type, that I prepared in the first week. I made sure that a user could give the set a name, a description, and content for the beamer and that they could select an object. If they saved the set their uid was added to the set so I could know who created what set. To make the flow of all the pages a bit more logical I shifted and moved some functions and added a few dynamic pages. The first thing I did was move the model library from the "iPad" page to the "add" page. Then I made it so that a user would see their sets on their account page. After that, I changed the "iPad" page so that a user could see (and filter) all the sets on that page. 

## editing, detail, and error handling
Now that you could make sets it was only logical to make your own sets editable. An edit page was made where all the previous set content was shown and could be changed or removed. When I made the add page I had to do some error handling to make sure no empty or incomplete sets would be added. The same error handling was reused on the edit page. Before making the add and edit page I also made a detail page. This is a dynamic page where a user could see the details of the selected set. On this detail page, if they are the owner of the set, the edit button would appear so that they can edit it whenever they want.

## Slides beamer
Since the installation consists of 3 parts and one of these parts is a beamer, I had to make sure that there was something to display on this beamer. So I added the possibility for a user to make slides and edit them. I did some research on things I could use to make or display the slides easier, but they did not help as I hoped they would. I created a variant of the slides myself. To give the user some editing possibilities I made it so that the slide content was shown in a text area.

## Presenting
In order to give the user the complete experience I made a presenting page. Once this page is opened the connected model is automatically loaded as a hologram and the slides are shown on the presenting page. If a user clicks on a button underneath the slide they want to present, the slide content is sent to the beamer via a socket server. I noticed that when loaded some of the sketchfab models were bigger or smaller or in different places. Instead of fixing the position of each of the models I made it so that a teacher can move the camera around. This was accomplished by linking 3 range inputs with a socket connection to the location of the three.js camera.

## public or private
As an extra bonus, I thought it would be nice for teachers to be able to save the models as private or public. Even though I didn't do anything with it immediately, I envisioned it would be used later.

## Adding content
Because I want a user to learn and know how everything works without needing my help, I placed content on the how it works page. I also wrote down a setup step-by-step plan on the setup page so that they know what to do. 

## meeting with coach
I showed all the work I had done the last few days and evaluated what next up to do's were more important than the others. He also told me it would be a smart idea to add services to the platform. So when a user switches provider the application would still run, even if one of the providers stopped.

## Components
First step to accomplishing the setup of services within the platform would be by changing some of the functions to components. The first function I converted to a component was the loading of the user from the connected platform.
