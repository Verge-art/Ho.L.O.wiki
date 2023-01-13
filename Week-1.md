# Week 1: Research and testing

## Meeting with my coach
I showed what my concept was and what I had done. We then talked about what was most important to do first. I had to test and check if things would work as I had in mind. I also had to make a planning in which I said what I thought would be done by a certain date. 

## Research holograms
I went online to see what more I could find about holograms. I already knew about 3 types, but now I knew how they were made and what their benefits were and disadvantages. The first type is a hologram on a plane of glass. This looked cool but you could only see it from in front. This took away the advantage of a hologram. So this one was out. Next up was a hologram projected in smoke. But to make this work the room had to be dark and they needed to have a smoke machine, a projector aimed down, and a mirror. Again not the best solution since students could not walk in front of the projector or mirror. Then the third option was a hologram prism. The benefits are that it can be viewed from every angle and if installed correctly can look like the hologram is coming out of nothing. It does need a screen to show the hologram. Lastly is a type I didn't know existed and is also not usable. What you do is you "bake" a holographic image into a jelly-coated glass pane. This process takes hours/days and can't just be changed or added by a teacher.

From all of these types, the third one came out the best so I decided to go ahead and look further into this one.

## Research hologram prism
Before I started just making and ordering the installation I did some research on what materials could be used. I finally decided to go with plexiglass. It is cheaper, lighter, and easier to use than glass. I found a place where I could order the plexiglass in the exact shape and measurement I wanted.

## Backend testing
I started testing if the backend would work. So I started by adding a strapi backend to my socket server testing demo. I set up the basics and added a new collection type. This collection type contained a name, description, content, and image. The content and image were both for the beamer page. Once it was installed I continued to set up the socket connections between the pages. 

## API testing
To make sure I could use the API I found earlier I opened the documentation and tried to get it to work. If I wanted to have access to downloading the 3D models I needed to request an 0AUTH token. In this documentation, I also found a way to convert the response I got from Sketchfab into 3D models in ThreeJS. This would come in handy later on in this project.

## APP authorization
In order to use the API credentials I got from sketchfab I needed to make it so that a user could log in to their sketchfab account and authorize my application. Once authorized I would get a 0Auth token which I could use to download and access the models.
