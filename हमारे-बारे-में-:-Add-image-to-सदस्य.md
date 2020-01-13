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

Then in that find bar write सदस्य and hit enter

You'll see सदस्य will be highlighted in the code below:

***
          .members.floatingNavFlex
            v-img(src="@/assets/member3.jpg" height="70" width="140")
            v-row.pl-3
              router-link(to="/members")
                v-btn(text).textDecorations.removeUnderline सदस्य

***

Here, v-img is a tag that helps to change the image

So, change the image name in v-img tag

Example: 
            v-img(src="@/assets/member3.jpg" height="70" width="140")

-- Change member3.jpg to dummy.jpg

            v-img(src="@/assets/dummy.jpg" height="70" width="140")


Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve
