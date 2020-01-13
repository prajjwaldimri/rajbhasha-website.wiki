Code that must be modified for adding content :

Open the File in code editor by following the path:

Rajbhasha > rajbhasha-website > src > views > Message.vue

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
        subject: "I saw what you emanate I held my hand to take",
        download: "डाउनलोड"
      },
      {
        date: "29 / 12 / 2019",
        subject: "A piece of it with me Passed through me like Gamma rays",
        download: "डाउनलोड"
      },
      {
        date: "30 / 12 / 2019",
        subject: "It burned my soul to see A thing with such beauty",
        download: "डाउनलोड"
      },
      {
        date: "31 / 12 / 2019",
        subject: "Stratosphere",
        download: "डाउनलोड"
      },
      {
        date: "31 / 12 / 2019",
        subject: "Floating in your stare",
        download: "डाउनलोड"
      },
      {
        date: "32 / 12 / 2019",
        subject: "Take me far from here",
        download: "डाउनलोड"
      },
      {
        date: "33 / 12 / 2019",
        subject: "Are you even there? I miss the way you felt to breathe",
        download: "डाउनलोड"
      } //Add a comma here before adding content
    ],
    breadcrumbs: [
      {
        text: "होम",
        disabled: false,
        href: "/"
      },
      {
        text: "संदेश",
        disabled: true,
        href: "/messages"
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
        download: "डाउनलोड"
    } //Add a comma here before adding content
***
Note: 
--
    1. date: "dd / mm / yyyy" : Date must be added within " ". Example: date: "17 / 01 / 2020"
    2. subject: "Content that must be written " : Subject must be added within " ". Example: subject: "President's Speech"
    Then above code must be modified as
    {
        date: "17 / 01 / 2020",
        subject: "President's Speech",
        download: "डाउनलोड"
    } //Add a comma here before adding content

Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve

 