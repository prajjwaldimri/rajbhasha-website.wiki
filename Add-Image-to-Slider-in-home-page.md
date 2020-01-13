Add your image to assets folder:

From File Explorer Follow the Path :

Rajbhasha > rajbhasha-website > src > assets

Example: Image name is dummy.jpg

Copy paste dummy.jpg into assets folder

***

Code that must be modified for your image to reflect in the website:

Open the File in code editor by following the path:

Rajbhasha > rajbhasha-website > src > views > Message.vue

Now, Hold Ctrl + F

Then in that find bar write data and hit enter

You'll see data will be highlighted in the code below:

    data: () => ({
    slides: [
      {
        title: "Slide #1",
        content: "Slide content.",
        image: require("@/assets/carriage.jpg")
      },
      {
        title: "Slide #2",
        content: "Slide content.",
        image: require("@/assets/clouds.jpg")
      }//Add a comma here before adding another image to slider
    ],
    breadcrumbs: [
      {
        text: "होम",
        disabled: true,
        href: "/"
      }
    ]
    })
***
Follow the comment written after // and Add a comma immediately after closing curly braces: Ex: Before } -> After }, 
***
Paste the below code in the next line

     {
        title: "Slide #3",
        content: "Slide content.",
        image: require("@/assets/image_name.jpg")
      }//Add a comma here before adding another slide
***
Note: 
--
    1. title: "Slide #3" : Slide Number must be given based on [ (previous_slide_number) + 1 ]
    2. image: require("@/assets/image_name.jpg") : image_name.jpg must be modified according to image name that is added 
    to  assets folder
    Ex: We have added dummy.jpg to assets folder 
    Then above code must be modified as
    {
        title: "Slide #3",
        content: "Slide content.",
        image: require("@/assets/dummy.jpg")
    }//Add a comma here before adding another slide

Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve

 