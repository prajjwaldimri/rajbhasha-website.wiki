Code that must be modified for adding content :

Open the File in code editor by following the path:

Rajbhasha > rajbhasha-website > src > views > Writings.vue

Now, Hold Ctrl + F

Then in that find bar write data and hit enter

You'll see data will be highlighted in the code below:

    data: () => ({
    dense: false,
    fixedHeader: false,
    height: 300,
    information: [
      //Add code here
      {
        date: "28 / 12 / 2019",
        subject: "I saw what you emanate I held my hand to ",
        pdf_file: "Download"
      },
      {
        date: "29 / 12 / 2019",
        subject: "A piece of it with me Passed through me like Gamma rays",
        pdf_file: "Download"
      },
      {
        date: "30 / 12 / 2019",
        subject: "It burned my soul to see A thing with such beauty",
        pdf_file: "Download"
      },
      {
        date: "31 / 12 / 2019",
        subject: "Stratosphere",
        pdf_file: "Download"
      },
      {
        date: "31 / 12 / 2019",
        subject: "Floating in your stare",
        pdf_file: "Download"
      },
      {
        date: "32 / 12 / 2019",
        subject: "Take me far from here",
        pdf_file: "Download"
      },
      {
        date: "33 / 12 / 2019",
        subject: "Are you even there? I miss the way you felt to breathe",
        pdf_file: "Download"
      }
    ],
    breadcrumbs: [
      {
        text: "होम",
        disabled: false,
        href: "/"
      },
      {
        text: "हिंदी लेखा",
        disabled: true,
        href: "/writings"
      }
    ]
   })
***
Paste the below code in the next line of the comment //Add code here 

    {
        date: "dd / mm / yyyy",
        subject: "Content that must be written ",
        office_order: "Download"
    }, 
***
Note: 
--
    1. date: "dd / mm / yyyy" : Date must be added within " ". Example: date: "30 / 01 / 2020"
    2. subject: "Content that must be written " : Subject must be added within " ". Example: subject: "Hindi Writings"
    Then above code must be modified as
    {
        date: "30 / 01 / 2020",
        subject: "Hindi Writings",
        office_order: "Download"
    }, 

Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve

 