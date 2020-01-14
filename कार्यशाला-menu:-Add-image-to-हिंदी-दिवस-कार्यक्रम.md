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

Then in that find bar write हिंदी दिवस कार्यक्रम and hit enter

You'll see हिंदी दिवस कार्यक्रम will be highlighted in the code below:

***
          .hindi-day-programme.floatingNavFlex
            v-img(src="@/assets/hindidivas.jpg" height="70" width="140")
            v-row.pl-3
              router-link(to="/hindiDayProgram")
                v-btn(text).textDecorations हिंदी दिवस कार्यक्रम
***

Here, v-img is a tag that helps to change the image

So, change the image name in v-img tag

Example: 
            v-img(src="@/assets/hindidivas.jpg" height="70" width="140")

-- Change hindidivas.jpg to dummy.jpg

            v-img(src="@/assets/dummy.jpg" height="70" width="140")


Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve
