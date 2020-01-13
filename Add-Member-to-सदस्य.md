Add your member photo to assets folder:

From File Explorer Follow the Path :

Rajbhasha > rajbhasha-website > src > assets

Example: Image name is person.jpg

Copy paste person.jpg into assets folder
***
Code that must be modified to Add Member :

Open the File in code editor by following the path:

Rajbhasha > rajbhasha-website > src > views > Members.vue

Now, Hold Ctrl + F

Then in that find bar write data and hit enter

You'll see data will be highlighted in the code below:

    data() {
    return {
      items: [
        {
          name: "निदेशक ,रा. प्रो. सं गोवा",
          department: "department",
          url: require("@/assets/headshot.jpg")
        },
        {
          name: "डॉ.शिव नारायण पाटीदार",
          department: "department",
          url: require("@/assets/headshot.jpg")
        },
        {
          name: "डॉ.प्रगति पटेल",
          department: "department",
          url: require("@/assets/pragati.jpg")
        },
        {
          name: "श्री मुनीश कुमार",
          department: "department",
          url: require("@/assets/headshot.jpg")
        },
        {
          name: "श्री अमित कबिराज",
          department: "department",
          url: require("@/assets/amit.jpg")
        },
        {
          name: "श्री एस सुदर्सन",
          department: "department",
          url: require("@/assets/sudhu.jpg")
        },
        {
          name: "श्रीमती सुविधा नाइक",
          department: "department",
          url: require("@/assets/headshot.jpg")
        },
        {
          name: "श्री श्रीराम कुमावत",
          department: "department",
          url: require("@/assets/ram.jpg")
        },
        {
          name: "श्री राजकुमार",
          department: "department",
          url: require("@/assets/headshot.jpg")
        },
        {
          name: "श्री संदीप जैसवार",
          department: "department",
          url: require("@/assets/headshot.jpg")
        } //Add a comma here before adding another member
      ],
      breadcrumbs: [
        {
          text: "होम",
          disabled: false,
          href: "/"
        },
        {
          text: "सदस्य",
          disabled: true,
          href: "/members"
        }
      ]
    };
    }
***
Follow the comment written after // and Add a comma immediately after closing curly braces: Ex: Before } -> After }, 
***
Paste the below code in the next line

     {
          name: "Member Name",
          department: "department name",
          url: require("@/assets/image_name.jpg")
     }//Add a comma here before adding another member
***
Note: 
--
    1. name: "Member Name" : Name of the Member must be added within " ". Example: name: "Sivaji Rao"
    2. department: "Finance" : Department Name must be added within " ". Example: department: "Finance"
    3. url: require("@/assets/image_name.jpg") : image_name.jpg must be modified according to image name that is added 
    to  assets folder
    Ex: We have added person.jpg to assets folder 
    Then above code must be modified as
    {
        name: "Sivaji Rao",
        department: "Finance",
        url: require("@/assets/person.jpg")
    }//Add a comma here before adding another slide

Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve

 