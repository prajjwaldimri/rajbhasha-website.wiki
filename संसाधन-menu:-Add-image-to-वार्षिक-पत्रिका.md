Add your image to assets folder:

From File Explorer Follow the Path : 

Rajbhasha > rajbhasha-website > src > assets
  
Example: Image name is dummy.jpg

Copy paste dummy.jpg into assets folder

***

Code that must be modified for your image to reflect in the website:

Open the File in code editor by following the path:

Rajbhasha > rajbhasha-website > src > components > FloatingNav.vue  

Now, Hold Ctrl + F 

Then in that find bar write वार्षिक पत्रिका and hit enter

You'll see वार्षिक पत्रिका will be highlighted in the code below:

***
          .yearly-magazine.floatingNavFlex
            v-img(src="@/assets/magazine.jpg" height="70" width="140")
            v-btn(text).textDecorations.pl-3 वार्षिक पत्रिका
***

Here, v-img is a tag that helps to change the image

So, change the image name in v-img tag

Example: 
            v-img(src="@/assets/magazine.jpg" height="70" width="140")

-- Change magazine.jpg to dummy.jpg

            v-img(src="@/assets/dummy.jpg" height="70" width="140")


Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve
