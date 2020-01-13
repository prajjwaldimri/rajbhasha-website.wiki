Code that must be modified for adding content :

Open the File in code editor by following the path:

Rajbhasha > rajbhasha-website > src > views > HindiDayProgram.vue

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
        date: "१५/१०/२०१८",
        subject: "निबंध प्रतियोगिता",
        office_order: "Download"
      },
      {
        date: "१०/१०/२०१८",
        subject: "हिंदी टंकण एवं हिंदी हस्त लेखन प्रतियोगिता",
        office_order: "Download"
      },
      {
        date: "१८/०१/२०१७ ",
        subject:
          "हिंदी आदर्श वाक्य लेखन प्रतियोगिता तथा हिंदी सप्ताह समापन समारोह ",
        office_order: "Download"
      },
      {
        date: "१५/०१/२०१७ ",
        subject: "वाद संवाद : वर्तमान तकनिकी में नवाचार एवं लाभान्वित समुदाय ",
        office_order: "Download"
      },
      {
        date: "१४/०१/२०१७ ",
        subject: "हिंदी हस्त लेखन एवं हिंदी टंकण प्रतियोगिता ",
        office_order: "Download"
      },
      {
        date: "१३/०१/२०१७ ",
        subject:
          "स्वरचित हिंदी काव्य पाठ प्रतियोगिता एवं हिंदी हास्य काव्य पाठ प्रतियोगिता",
        office_order: "Download"
      },
      {
        date: "१२/०१/२०१७ ",
        subject:
          "हिंदी सप्ताह का शुभ आरंभ तथा हिंदी साहित्य का परिचय : हिंदी समिति की पेशकश",
        office_order: "Download"
      }
    ],
    breadcrumbs: [
      {
        text: "होम",
        disabled: false,
        href: "/"
      },
      {
        text: "हिंदी दिवस कार्यक्रम",
        disabled: true,
        href: "/hindidayprogram"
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
    1. date: "dd / mm / yyyy" : Date must be added within " ". Example: date: "28 / 01 / 2020"
    2. subject: "Content that must be written " : Subject must be added within " ". Example: subject: "Hindi Day Program"
    Then above code must be modified as
    {
        date: "28 / 01 / 2020",
        subject: "Hindi Day Program",
        office_order: "Download"
    }, 

Save the file with the command Ctrl + S

***
In terminal, run the command

\Rajbhasha\rajbhasha-website> npm run serve

 