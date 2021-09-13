# Design
For the design and mockups we used three different tools. We used [Canva](https://www.canva.com/) to create our logos and our landing page hero element. This allowed us to experiment with different styles and colour schemes easily. The results can be downloaded as an image, and then used in the next tool.

The next tool we used is called [Sketch](https://www.sketch.com/), a very useful piece of software for creating page mockups. It's easy to create an element and convert it to a symbol so it can be used on each page, which makes it possible to easily reuse elements. Sketch can be synced [Invision](https://www.invisionapp.com/) through an app called Craft. This allowed us to upload our pages so that we could create full working prototypes of our pages, and inspect the CSS styling we would need to implement them on our actual project.

Although it seems like there are many moving parts here, it actually saved a lot of time as no code needed to be written or adjusted over and over to get the wanted result. It made it easy for the whole team to be on the same page with regards to what we were working towards. It also made it very fast to implement the actual styling code when the time came.

# Styling

We chose to write our page views in a .pug format (see [Pug docs](https://pugjs.org/api/getting-started.html)), which is essentially a quicker way to write HTML. Since we had never worked with pug before it took some time to understand how to create the desired HTML result, but getting used to it does result in a faster process.

For basic styling we implemented Bootstrap by adding the link (found [here](https://getbootstrap.com/docs/4.4/getting-started/introduction/)) in our layout.pug file, which controls basic layout on every page (by extending it in each view) and adding the needed scripts. Although Bootstrap provides a great deal of tools, the style does not match what we wanted our project to look like. This means we also needed to do a fair bit of manual css to get the desired result.

 