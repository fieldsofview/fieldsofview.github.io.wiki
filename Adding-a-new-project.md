In order to create a new website page for a project the following details are necessary. Please provide the same to create the appropriate page. A new project page is created with the following file-name format __"yyyy-mm-dd-project-name.md"__ in the __"\_posts/projects"__ folder. This is a YAML file with some basic entries for the design, project name etc., which is used by __Jekyll__ to generate the relevant HTML files. The following are mandatory entires that the YAML should have. This generates the required page and the entry in the "projects" page automatically.

1. __Title__: This is the title of the project.
2. __Intended Audience__: Intended audience for the project.
3. __Keywords__: Keywords that best describes the project.
4. __Introduction__: A one line introduction about the project. This shows up in italics in the project page.
5. __Description__: Description of the project not 600 – 800 words max.
6. __Collaborations__: Collaborators and acknowledgements if any for the project. This is usually funders or teams that helped in development of the project.
5. __image-thumb__: In the _"img"_ folder, please create a image for the icon image on the “projects” section that will lead to the project page. Notice the name of the file in img folder has to be "project-name"-thumb.jpg. The project name is indicated in the permalink and ide values in the project mark-down file. __File dimensions is 500x500 pixels__. Put a grey overlay with 60% opacity. Text at _54 pt Bebas Neue Bold_.
6. __layout__: __"project-layout"__ is the value to be set. This is as per the design specified in the "_layouts" folder and will remain constant for all project types.
7. __bg-url__: __"/img/background-project10.png"__ is set to the background image to be used for this project. A set is provided in the __"img"__ folder with a file name prefix of "background".
8. __permalink__: "/projects/project-name/" is the format to set this value. Note that this will be used by Jekyll internally and thus set to the project title. 
9. __ide__: "project-title" is the format to set this. Note that this is used for both Jekyll build and to locate URLS as well as the project icon in the __img__ folder. Note the requirement in the previous section. 

## Media content for the project page

1. __img1__: Image on the page
2. __img2__: Image on the page
3. __img3__: Image on the page
4. __video__: URL for the video link in case video for the project is available.
5. __brochure__: location of project brochure pdf

## For internal site purposes

The following is used by _Jekyll_ to generate cross-links and other meta-data.
1. __type__: In case the project is a game, this specifies the type of game. The options are __Table-top, Web - based or Paper-based__.
2. __duration__: Duration of game/workshop. This can be hours, months, days, etc.,
3. __players__: In case the project is a game, teams, no of players etc.,
4. __thread__: Based on our discussion projects fall under one or more of these categories; __Policy Lab, School of Policy, Policy in Play__.
5. __tag__: description of the project type, usually falls under the following; __game, product, wscourses, simulation__

## Including the icon image in the projects page

The icon image with the title is automatically placed by placing an image file with the name "<ide>-thumb.jpg" in the "img" folder of the website. That is, the image file should be a jpg file and should be named with the same name as the __ide__ of the project specified in the previous project page, which is usually the project title. Jekyll automatically picks up the image as a icon for that particular project and create the necessary hyperlink.

The image file should have the following properties. 
- jpeg file with extension "jpg"
- Size of 500x500 px
- Font Bebas Neue, 54Pt, Bold, Center Aligned

In case of a normal image, one can use the preview tool or GIMP to apply a grey layer with 70% transparency to it. The text can then be written on it to produce the necessary image. 

## Misc. purpose:

1. __play__: link to game sessions page under game events.
2. __notitle__: Title in case there is no intended audience, etc., (For example, refer to Unpack Play layout).
