Code that must be modified for adding content :

Open the File in code editor by following the path:

Rajbhasha > rajbhasha-website > src > views > Workshop.vue

Now, Hold Ctrl + F

Then in that find bar write data and hit enter

You'll see data will be highlighted in the code below:

    data: () => ({
    dense: false,
    fixedHeader: false,
    height: 300,
    information: [
      {
        date: "28 / 12 / 2019",
        subject: "I saw what you emanate I held my hand to ",
        office_order: "Download"
      },
      {
        date: "29 / 12 / 2019",
        subject: "A piece of it with me Passed through me like Gamma rays",
        office_order: "Download"
      },
      {
        date: "30 / 12 / 2019",
        subject: "It burned my soul to see A thing with such beauty",
        office_order: "Download"
      },
      {
        date: "31 / 12 / 2019",
        subject: "Stratosphere",
        office_order: "Download"
      },
      {
        date: "31 / 12 / 2019",
        subject: "Floating in your stare",
        office_order: "Download"
      },
      {
        date: "32 / 12 / 2019",
        subject: "Take me far from here",
        office_order: "Download"
      },
      {
        date: "33 / 12 / 2019",
        subject: "Are you even there? I miss the way you felt to breathe",
        office_order: "Download"
      } //Add a comma here before adding content
    ],
    breadcrumbs: [
      {
        text: "होम",
        disabled: false,
        href: "/"
      },
      {
        text: "हिंदी कार्यशाला",
        disabled: true,
        href: "/workshop"
      }
    ]
    })
***
Follow the comment written after // and Add a comma immediately after closing curly braces: Ex: Before } -> After },
***
Paste the below code in the next line

    {
        date: "dd / mm / yyyy",
        subject: "Content that must be written ",
        office_order: "Download"
    } //Add a comma here before adding content
***
Note: 
--
    1. date: "dd / mm / yyyy" : Date must be added within " ". Example: date: "20 / 01 / 2020"
    2. subject: "Content that must be written " : Subject must be added within " ". Example: subject: "Rajbasha Workshop"
    Then above code must be modified as
    {
        date: "20 / 01 / 2020",
        subject: "Rajbasha Workshop",
        office_order: "Download"
    } //Add a comma here before adding content

Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve

 